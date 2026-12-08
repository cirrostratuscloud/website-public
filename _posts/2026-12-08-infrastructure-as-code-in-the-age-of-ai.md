---
layout: default
title: "Infrastructure as Code in the age of AI"
date: 2026-12-08
categories: [aws, ai, iac, terraform]
description: "Existing Infrastructure as Code tools are made as a proxy between humans and the SDK. What would IaC for AI look like?"
excerpt: "While writing a blog post about how to use the AWS Cloud Control provider when the AWS provider for terraform does not yet support a resource, I thought that it would be way nicer to just use the AWS SDK directly, as these support all resources from day one. Traditionally using the SDK as IaC is just too cumbersome, but with AI, we no longer need to write the code ourselves. However, we do still need the tool to be deterministic and safe, something AI is not. As an experiment, I created ICAI: Infrastructure Code AI"
slug: infrastructure-as-code-in-the-age-of-ai
---

While writing a blog post about how to use the AWS Cloud Control provider when the AWS provider for terraform does not yet support a resource, I thought that it would be way nicer to just use the AWS SDK directly, as these support all resources from day one. Traditionally using the SDK as IaC is just too cumbersome, but with AI, we no longer need to write the code ourselves. However, we do still need the tool to be deterministic and safe, something AI is not. As an experiment, I created ICAI: Infrastructure Code AI.

```
on aws, locally but account 123456789012, in eu-west-1
a 3-tiered vpc with a single nat gateway
an ecs cluster
an alb
a aurora serverless postgres database
an ecs service that uses the above
no dns at this time
```

The tool is available on GitHub: <a href="https://github.com/cirrostratuscloud/icai" target="_blank">ICAI</a>.

## How current tools work

Tools like Terraform/OpenTofu, Pulumi and even CloudFormation are a layer on top of the SDK created by the vendor, like AWS. Each in their own way offer a simpler method to create, update, read and destroy resources. Where necessary, these tools handle odd behaviour like resource creation calls finishing before the resource is actually active. Most importantly, these tools keep a log of the state since the last update, so updates to resources are easily verified and can be safely handled.

Unfortunately, all tools have the same issue; where traditionally CloudFormation has gotten support for new resources months or sometimes years after a new resource type was introduced, Terraform (and Pulumi, which bridges many of its providers from the Terraform ones) was usually very fast with addition of support. However lately this seems to have changed, at least from where I'm standing; CF often has day 1 support, and Terraform lags behind.

## Hey Kiro, create me an instance please.

Whatever agent you use, it will happily create infrastructure for you if you give it enough permissions. However, the example phrase of `create me an instance please` will result in totally different resources being created every time. Also, other agents or sessions will not know about the instance and will have to find the resource in your account before it can do any updates. It can however do anything your cloud provider supports.

## ICAI: reviewable, repeatable, AI generated Infrastructure as Code, based on the SDK.

The idea is simple: write a prompt and have a tool run through a process that generates a plan that can be reviewed. The AI is only involved when generating; the plan is stored in a file next to your prompt, and `deploy` runs exactly that plan. So the result is the same every time you deploy it, and if the prompt did not change, `generate` will not even call the AI again.

The plan is not code, but a list of SDK calls, in the order they need to run, with the output of one call (like a VPC id) used as input for the next.

ICAI runs through a few phases to generate it:

- Phase 1: read the prompt and pick the services and API operations that are needed
- Phase 2: get the SDK docs for these operations
- Phase 3: generate the plan based on the spec of the operations
- Phase 4: validate the plan against the SDK

The main reason for having the tool read the SDK docs, is to prevent hallucination. We can assume that whatever is written in the docs is actually serviceable. The docs are not downloaded; they are the API definitions that ship with boto3, so ICAI is as current as the boto3 version you have installed (`uv lock --upgrade` gets you the latest). Reading the docs is not enough on its own though, so in phase 4 every operation, waiter and parameter name (including the required ones) is checked against the SDK, and mistakes are handed back to the AI to fix. That way we won't get stuck on improper case or non-existent parameters. In the few tests I've done, this seems to hold up as true.

## Local vs Remote

By default ICAI runs on a local LLM. However; running local LLMs that do well requires expensive hardware (the default model is a download of about 14 GB and wants around 24 GB of memory), so ICAI supports use of external services as well. I have only tested Amazon Bedrock so far, which works very well. Generation of a new stack is done in minutes, updates are faster.

## Using ICAI

Clone the <a href="https://github.com/cirrostratuscloud/icai" target="_blank">repo</a>, ensure `uv` is installed. Then create your prompt as a `.icai` file, for example `example.icai`. There's an example prompt in the examples folder. ICAI currently only supports AWS.

Once your prompt is ready, run `uv run icai generate my.icai` to generate the stack. If required the local LLM is configured automatically here, but you can configure use of Bedrock using a .toml file. Again; example in the repo.

The generate command will show the plan that's created. Let's try the following prompt:

```
on aws, locally but account 123456789010, in eu-west-1
an s3 bucket using the account id and region, prefixed by icai, as name.
```

This instructs the AI that we want to deploy infrastructure on AWS, use my current session but ensure that the session is for that account id, and deploy to the eu-west-1 region. Instead of `locally but account`, you can also use `with aws profile x` or `on aws with role arn:aws:iam::123456789012:role/x`. The resource description is natural language. The resulting plan looks like this:

```
uv run icai generate test.icai 
LLM config: icai.toml (provider=bedrock)
AWS: arn:aws:sts::123456789010:assumed-role/icai (region eu-west-1)
AWS: arn:aws:sts::123456789010:assumed-role/icai (region eu-west-1)
Services: s3, sts
  s3: 5 operations
  sts: 1 operations
Generating plan (this can take a few minutes)...
Plan written to test.icai.plan.json (1 resources)

+ bucket  S3 bucket named icai-<account id>-<region>; private, bucket-owner-enforced ownership
    s3.CreateBucket({
      "Bucket": "icai-123456789010-eu-west-1",
      "CreateBucketConfiguration": {
        "LocationConstraint": "eu-west-1"
      },
      "ObjectOwnership": "BucketOwnerEnforced"
    })
    then wait: s3.BucketExists

```

Exactly what we asked for! Let's deploy it using the `deploy` command:

```
uv run icai deploy test.icai 
AWS: arn:aws:sts::123456789010:assumed-role/icai (region eu-west-1)
+ bucket  S3 bucket named icai-<account id>-<region>; private, bucket-owner-enforced ownership
    s3.CreateBucket({
      "Bucket": "icai-123456789010-eu-west-1",
      "CreateBucketConfiguration": {
        "LocationConstraint": "eu-west-1"
      },
      "ObjectOwnership": "BucketOwnerEnforced"
    })
    then wait: s3.BucketExists

1 to add, 0 to update in place, 0 to replace, 0 to remove

Deploy? [y/N] y
  + creating bucket
Done.
```

Yay, a bucket! However, we need to have some basic security on the bucket, so lets suffix the prompt with "no public access" and run generate again.

```
uv run icai generate test.icai 
LLM config: icai.toml (provider=bedrock)
AWS: arn:aws:sts::123456789010:assumed-role/icai (region eu-west-1)
AWS: arn:aws:sts::123456789010:assumed-role/icai (region eu-west-1)
Services: s3, sts
  s3: 25 operations
  sts: 1 operations
Generating plan (this can take a few minutes)...
Plan written to test.icai.plan.json (2 resources)

+ bucket-public-access-block  Block all public access to the icai bucket
    s3.PutPublicAccessBlock({
      "Bucket": "icai-123456789010-eu-west-1",
      "ExpectedBucketOwner": "123456789010",
      "PublicAccessBlockConfiguration": {
        "BlockPublicAcls": true,
        "BlockPublicPolicy": true,
        "IgnorePublicAcls": true,
        "RestrictPublicBuckets": true
      }
    })

1 to add, 0 to update in place, 0 to replace, 0 to remove
```

Again, exactly what we expected. The `diff` command will show the same addition of the resource. `deploy` will add the public access block, and `destroy` will destroy the stack.

## State, updates and the catch

Like Terraform, ICAI keeps a state of what it deployed, in `my.icai.state` next to your prompt, or in S3 using `--state s3://bucket/key`. The diff compares your plan with that state and shows what will be added (`+`), updated in place (`~`), replaced (`-/+`) or removed (`-`). When you change the prompt, the AI gets the old prompt, the new prompt and the existing plan, so it knows what changed and leaves the rest alone. For each resource that changed, it then decides if a single modify call can apply the change, or that the resource has to be replaced. Anything that references a replaced resource is replaced as well. I changed the prompt of my ecs stack to run 1 task instead of 2, and the diff looked like this:

```
~ ecs-service  update in place via ecs.UpdateService
    ...
    -    "desiredCount": 2,
    +    "desiredCount": 1,
    ...

0 to add, 1 to update in place, 0 to replace, 0 to remove
```

There is a catch though. The SDK knows about API operations, not about resources, so the AI has to glue the create, wait, modify and delete calls together itself, and an in place update is limited to a single call. Also, the AI is writing API calls that will run with your credentials, so read the diff before you deploy. This is an experiment, so a few things are missing: there is no drift detection (the plan is compared with the state, not with what's actually in your account), no locking of the state, and the state can contain sensitive output of the API calls, so don't share it. And of course the stack from my example costs real money while it runs, so run `destroy` when you're done.


## And now?

This experiment is a look into what a new type of IaC might look like, but certainly not the final product. I am very interested in other takes on this issue in this rapidly changing world, so please do share your feedback!

---

*Don't know yet what to prompt? Take a look at my [AWS consulting services](/services) or [get in touch](/contact) to have a chat.*
