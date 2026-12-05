---
layout: default
title: "When the AWS Provider Doesn't Have Your Resource Yet: AWSCC and Cloud Control"
date: 2026-10-19
categories: [aws, terraform, awscc, cloudformation, lambda]
description: "The awscc Terraform provider supports every CloudFormation resource, so you can use brand-new AWS features before the normal aws provider catches up. The catch is that awscc resources are often buggy, so test them hard - and when one is broken, aws_cloudcontrolapi_resource is a solid fallback. With a worked example on the brand-new AWS::Lambda::WebFunction."
excerpt: "AWS shipped Lambda Web Functions and I wanted it in Terraform. The aws provider didn't have it. It never has the new stuff on day one. So here's how I reach for the awscc provider instead, where the bodies are buried, and what to do when the awscc resource turns out to be broken."
slug: using-the-awscc-provider-when-the-aws-provider-is-missing-a-resource
---

AWS announced [Lambda Web Functions](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/) a couple of weeks ago - a new serverless primitive where your code handles HTTP requests directly, so you can take an Express or Hono app and run it on Lambda with no changes. I wanted it in Terraform that afternoon. And of course the `aws` provider didn't have it. It almost never has the new stuff on launch day; a resource has to be hand-written, reviewed, and released, and that takes weeks to months.

That gap is the whole reason this post exists. There's a second AWS provider that *does* have the new resource on day one, and most people either don't know about it or have been burned by it. So let me make the case for it, and then be honest about why it bites.

## The `awscc` provider supports everything, because it's generated

HashiCorp maintains a second provider called [`awscc`](https://github.com/hashicorp/terraform-provider-awscc) - AWS Cloud Control. It went GA back in 2024. The important thing about it is *how* it's built: it isn't hand-written resource by resource like the classic `aws` provider. It's generated directly from the CloudFormation resource schemas, driven by the [Cloud Control API](https://www.hashicorp.com/en/blog/terraform-aws-cloud-control-api-provider-now-generally-available).

The practical consequence is the headline: **if a resource exists in CloudFormation, it exists in `awscc`.** When AWS registers a new resource type in the CloudFormation registry, it shows up in `awscc` on a short, mechanical release cadence rather than waiting for someone to write a bespoke resource for the `aws` provider. The naming is predictable too - `AWS::Lambda::WebFunction` becomes `awscc_lambda_web_function`, `AWS::Foo::Bar` becomes `awscc_foo_bar`. No guesswork.

So the two providers live side by side. You keep using `aws` for everything it already covers - it's more ergonomic, better documented, and has all the data sources and helpers you're used to - and you reach for `awscc` only for the resources `aws` hasn't caught up to yet.

```terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    awscc = {
      source  = "hashicorp/awscc"
      version = "~> 1.0"
    }
  }
}

provider "aws" {
  region = "eu-west-2"
}

# awscc needs its own provider block. It reads the same credentials and
# region from the environment, but it is configured separately.
provider "awscc" {
  region = "eu-west-2"
}
```

That second provider block is the first bit of friction. `awscc` is a wholly separate provider, so it gets its own configuration, its own authentication, and its own place in your `required_providers`. For a resource you only need once, that can feel like a lot of ceremony - hold that thought, because there's a way around it further down.

## The big caveat: awscc resources are generated, not loved

Here's the part you have to internalise before you lean on this provider: **because the resources are generated from a schema, nobody has necessarily used the one you're about to use.** The `aws` provider's resources are hand-written, exercised by thousands of people, and covered by acceptance tests that actually create and destroy real infrastructure. An `awscc` resource is only as good as the CloudFormation schema it was generated from, plus whatever the Cloud Control API does behind it - and both can be rough on a brand-new resource type.

In practice that means you hit things like:

- **Attributes that are typed wrong** or marked optional when the API actually requires them, so a plan looks fine and the apply fails.
- **Drift that never settles** - you apply, and the next plan wants to change something back, because the schema's view of the resource and the API's actual response disagree.
- **Confusing errors straight from the Cloud Control API**, which surface as opaque handler failures rather than the friendly validation the `aws` provider gives you.
- **Create/update operations that half-succeed**, leaving a resource in a state Terraform can't reconcile.

None of this means `awscc` is bad. It means the maturity bar is per-resource, and a resource that landed last week has had far less real-world mileage than one that's been around for a year. So the rule is simple:

> Treat every `awscc` resource as untested until *you* have tested it. Apply it in a throwaway environment, destroy it, apply it again, run a second plan to check for phantom drift, and only then trust it with anything that matters.

This isn't paranoia, it's just matching your caution to the fact that you might be one of the first people to use this particular resource in anger.

## When the awscc resource is broken: `aws_cloudcontrolapi_resource`

Sometimes you test the `awscc` resource and it's simply broken - the schema is wrong, or an attribute won't accept a value the API clearly wants, and no amount of fiddling makes the apply succeed. You're not stuck.

The classic `aws` provider has a generic escape hatch called [`aws_cloudcontrolapi_resource`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudcontrolapi_resource). It talks to the exact same Cloud Control API that `awscc` is built on, but it does it from *inside the `aws` provider*, and it takes the resource's desired state as a raw JSON string instead of as typed Terraform attributes.

That gives you two concrete advantages when `awscc` is misbehaving:

1. **No second provider.** It's part of the `aws` provider you already have configured, so no extra `required_providers` entry, no extra provider block, no extra auth to think about. For a one-off new resource, that alone can be worth it.
2. **You control the payload byte for byte.** Because you hand it raw JSON, you sidestep whatever the `awscc` schema got wrong. If `awscc` insists an attribute is a number when the API wants a string, or drops a field the API needs, you just write the correct JSON yourself. You're working directly against the API contract, not against a generated wrapper around it.

The tradeoffs are real, though, so this is a fallback and not a default:

- **It's more complex and far less ergonomic.** You're hand-writing JSON with `jsonencode`, there's no schema validation or autocompletion, and a typo in a property name is something you find out at apply time.
- **There's no import.** The `aws_cloudcontrolapi_resource` doesn't support `terraform import`, so you can't bring an existing resource under management with it the way you can with most resources. If import matters to you, that's a hard limitation.
- **You own the payload.** There's no typed schema validating your JSON for you, so a wrong property name or shape is something you find out at apply time. The good news is you don't have to guess the schema - more on that next.

So the decision tree I use is: **try `awscc` first** (typed, importable, nicer to live with); **if the `awscc` resource is broken, drop to `aws_cloudcontrolapi_resource`** (uglier, no import, but you control the payload and dodge the schema bug); and **move back to the `aws` provider's native resource** the moment it ships one.

### Don't guess the schema - fetch it, then patch it

When I said you "own the payload," I didn't mean you have to reverse-engineer the property names from the docs by hand. The `aws` provider ships a data source, [`aws_cloudformation_type`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/cloudformation_type), whose whole job is to hand you the registered CloudFormation schema for a type. This is the recommended way to work out what `desired_state` should look like, because it's the exact schema Cloud Control validates against - no second-guessing, no stale copy of the docs.

```terraform
data "aws_cloudformation_type" "web_function" {
  type      = "RESOURCE"
  type_name = "AWS::Lambda::WebFunction"
}

# The full JSON schema - property names, types, required fields, the lot.
output "web_function_schema" {
  value = jsondecode(data.aws_cloudformation_type.web_function.schema)
}
```

Run that, read the `schema` attribute, and you've got the authoritative shape of every property straight from the registry. It's the fastest way to find out, for a brand-new type, exactly what the API expects.

**But - and this is the important part - the schema is not always honest.** This is the same rough-edges problem that bites `awscc`, just one layer down: the schema is what *should* be true, and the Cloud Control API sometimes disagrees. The one that catches people out most often is on **updates**: a property the schema marks as optional, which the API nonetheless insists on seeing. A classic shape is a nested object that's documented as optional but, on an update call, has to be present as at least an empty object `{}` or the update fails with a validation error. The schema says "omit me if you like," the API says "where is it," and you're left patching the gap.

So the real workflow with `aws_cloudcontrolapi_resource` is: **fetch the schema with the data source, build your `desired_state` from it, then patch the payload where the API's behaviour and the schema diverge** - usually by adding back an "optional" field the update path actually requires. You get there with a plain apply-watch-it-fail-read-the-error loop, and the fix is often as small as slipping an empty `{}` into the JSON where the schema swore you didn't need one.

## A worked example: `AWS::Lambda::WebFunction`

Let's make this concrete with the resource that started it all. Lambda Web Functions are brand new, so the `aws` provider has no native resource for them yet. This is exactly the situation the two approaches above are for.

A web function isn't a single resource, by the way. In CloudFormation it's three resources working together:

- [`AWS::Lambda::WebFunction`](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-webfunction.html) - the container. It holds revisions and endpoints but serves no traffic on its own.
- [`AWS::Lambda::WebFunctionRevision`](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-webfunctionrevision.html) - an immutable version of your code and config.
- [`AWS::Lambda::WebFunctionEndpoint`](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-webfunctionendpoint.html) - the HTTPS endpoint that routes traffic to one or more revisions.

### Attempt 1: the `awscc` provider

The generated resource names follow straight from the CloudFormation types: `awscc_lambda_web_function`, `awscc_lambda_web_function_revision`, and `awscc_lambda_web_function_endpoint`. CloudFormation's PascalCase properties become snake_case in Terraform (`FunctionName` → `function_name`, `BuildConfig` → `build_config`, and so on).

```terraform
# The web function container itself.
resource "awscc_lambda_web_function" "app" {
  function_name = "my-web-app"
}

# An immutable revision - your code plus its runtime and service config.
resource "awscc_lambda_web_function_revision" "v1" {
  function_name = awscc_lambda_web_function.app.function_name
  description   = "First revision"

  build_config = {
    code_config = {
      s3_object = {
        bucket = aws_s3_object.app_zip.bucket
        key    = aws_s3_object.app_zip.key
      }
    }
    runtime_config = {
      runtime = "nodejs24.x"
    }
  }

  service_config = {
    execution_role_arn = aws_iam_role.web_function.arn
    timeout_seconds    = 30
  }
}

# The endpoint that actually serves HTTPS traffic, routing 100% to v1.
resource "awscc_lambda_web_function_endpoint" "public" {
  function_name = awscc_lambda_web_function.app.function_name
  endpoint_name = "public"
  endpoint_type = "HomeRegion"
  auth_type     = "ApplicationManaged"

  revision_weights = [
    {
      revision_id = awscc_lambda_web_function_revision.v1.revision_id
      weight      = 100
    }
  ]
}
```

If that applies cleanly, destroys cleanly, and gives you an empty second plan - great, you're done, and you got a day-one resource with proper typing and import support. **Test it exactly that hard before you believe it**, because this resource type is only a couple of weeks old and you may be among the first to drive it through Terraform.

### Attempt 2: the Cloud Control fallback, if awscc misbehaves

Say the `awscc` resource fights you - maybe `build_config` won't accept a shape the API clearly wants, or you get phantom drift on `revision_weights` that never settles. Rather than wait for a provider fix, express the same three resources with `aws_cloudcontrolapi_resource`, straight from the `aws` provider, with the payload written as raw JSON exactly how the CloudFormation docs describe it.

```terraform
resource "aws_cloudcontrolapi_resource" "web_function" {
  type_name = "AWS::Lambda::WebFunction"

  desired_state = jsonencode({
    FunctionName = "my-web-app"
  })
}

resource "aws_cloudcontrolapi_resource" "revision" {
  type_name = "AWS::Lambda::WebFunctionRevision"

  desired_state = jsonencode({
    FunctionName = "my-web-app"
    Description  = "First revision"
    BuildConfig = {
      CodeConfig = {
        S3Object = {
          Bucket = aws_s3_object.app_zip.bucket
          Key    = aws_s3_object.app_zip.key
        }
      }
      RuntimeConfig = {
        Runtime = "nodejs24.x"
      }
    }
    ServiceConfig = {
      ExecutionRoleArn = aws_iam_role.web_function.arn
      TimeoutSeconds   = 30
    }
  })

  depends_on = [aws_cloudcontrolapi_resource.web_function]
}

resource "aws_cloudcontrolapi_resource" "endpoint" {
  type_name = "AWS::Lambda::WebFunctionEndpoint"

  desired_state = jsonencode({
    FunctionName = "my-web-app"
    EndpointName = "public"
    EndpointType = "HomeRegion"
    AuthType     = "ApplicationManaged"
    RevisionWeights = [
      {
        # Cloud Control returns the created resource's properties as a JSON
        # string in `properties`; pull the RevisionId back out of it.
        RevisionId = jsondecode(aws_cloudcontrolapi_resource.revision.properties).RevisionId
        Weight     = 100
      }
    ]
  })

  depends_on = [aws_cloudcontrolapi_resource.revision]
}
```

A few things worth pointing out in that second version:

- **The property names are PascalCase** (`FunctionName`, `BuildConfig`), because you're writing the CloudFormation payload directly rather than the snake_case the `awscc` provider exposes.
- **You wire resources together through `properties`.** `aws_cloudcontrolapi_resource` returns the created resource's attributes as a JSON string in its `properties` attribute, so you `jsondecode` it to pull out values like `RevisionId`. It's clunky compared to `awscc`'s typed `revision_id`, but it works, and it's completely under your control.
- **You lean on `depends_on`** to order creation, since the generic resource doesn't model the relationships between these three the way typed resources do.
- **Remember: no import.** If you ever need to adopt an existing web function, `aws_cloudcontrolapi_resource` won't help you there.
- **I didn't invent those property names.** They came straight out of the `aws_cloudformation_type` schema for each type. If one of these applies fails on an update complaining about a missing optional field, that's the schema-versus-API gap from earlier - patch the JSON with the field it wants (often just an empty `{}`) and move on.

Both approaches end up calling the same Cloud Control API and creating the same three AWS resources. The difference is purely in how much the tooling does for you versus how much you do by hand - and when the tooling is buggy, doing it by hand is sometimes the faster path to a working apply.

## The pragmatic workflow

Putting it all together, here's how I actually handle "AWS shipped a thing and the `aws` provider doesn't have it yet":

1. **Check the `aws` provider first.** If it has a native resource, use it. Nothing here beats a mature, hand-written, well-documented resource.
2. **Reach for `awscc` if `aws` is missing it.** You get the resource on day one, with typing and import support. Add the second provider block and go.
3. **Test the `awscc` resource like you don't trust it, because you shouldn't yet.** Apply, destroy, re-apply, and run a clean second plan in a throwaway environment before it touches anything real.
4. **Fall back to `aws_cloudcontrolapi_resource` if the `awscc` resource is broken.** Fetch the schema with the `aws_cloudformation_type` data source so you're not guessing, build your `desired_state` from it, then patch the payload wherever the API disagrees with the schema - the usual culprit being an "optional" field that updates actually demand. You lose import and ergonomics, but you gain byte-level control and you skip the second provider entirely.
5. **Migrate to the native `aws` resource once it ships.** When the `aws` provider finally gets a first-class resource, move to it - it'll be the nicest to live with long term.

That ladder has gotten me onto brand-new AWS features - Lambda Web Functions being the latest - the same day they launch, instead of waiting weeks for provider support. The trick is just knowing that the generated resource might be rough, testing accordingly, and keeping the Cloud Control escape hatch in your back pocket for when it isn't ready.

---

*Fighting Terraform to adopt a shiny new AWS feature before the provider's caught up? That's the kind of thing I enjoy untangling. Take a look at my [AWS consulting services](/services) or [get in touch](/contact) for a free consultation.*
