## Stacks 📪

Every Pulumi program is deployed to a stack. A stack is an isolated, independently [configurable](https://www.pulumi.com/docs/concepts/config/) instance of a Pulumi program. Stacks are commonly used to denote different phases of development (such as development, staging, and production) or feature branches (such as feature-x-dev). [Read more here.](https://www.pulumi.com/docs/iac/concepts/stacks/)

## Resource providers 📦

A [resource provider](https://www.pulumi.com/docs/iac/concepts/resources/providers/?utm_campaign=NA-Performance-Max_Oct15-test&utm_term=&utm_medium=cpc&utm_source=google&hsa_grp=&hsa_cam=21806975928&hsa_mt=&hsa_net=adwords&hsa_ver=3&hsa_acc=1926559913&hsa_ad=&hsa_src=x&hsa_tgt=&hsa_kw=&gad_source=1&gclid=EAIaIQobChMI4Y6AiJm6iQMV5LZaBR2pUgl9EAAYASAAEgIzYfD_BwE#resource-providers) handles communications with a cloud service to create, read, update, and delete the resources you define in your Pulumi programs. Pulumi passes your code to a language host such as Node.js, waits to be notified of resource registrations, assembles a model of your desired state, and calls on the resource provider to produce that state. The resource provider translates those requests into API calls to the cloud service.

- All resources in Pulumi accept values that describe the way the resource behaves. We call these values [inputs](https://www.pulumi.com/docs/iac/concepts/inputs-outputs/).
- All resource constructors accept an options argument that provide the following [resource options](https://www.pulumi.com/docs/iac/concepts/options/#resource-options).

## State & Backend ⚙️

Pulumi stores metadata about your infrastructure so that it can manage your cloud resources. This metadata is called state. Each [stack](https://www.pulumi.com/docs/concepts/stack/) has its own state, and state is how Pulumi knows when and how to create, read, delete, or update cloud resources.

Pulumi stores state in a backend of your choosing. [Read more here](https://www.pulumi.com/docs/iac/concepts/state-and-backends/)

![](https://www.pulumi.com/blog/project-scoped-stacks-in-self-managed-backend/whats-a-backend.png)

## Configs & Secrets 👁️

Pulumi offers a configuration system for managing such differences. Instead of hard-coding the differences, you can store and retrieve configuration values using a combination of the [CLI](https://www.pulumi.com/docs/cli/) and the programming model. 
[Read more here.](https://www.pulumi.com/docs/iac/concepts/config/)

```bash
pulumi config set aws:region us-west-2
```

To encrypt a configuration setting before runtime, use the [pulumi config set](https://www.pulumi.com/docs/concepts/config#configuration) CLI command with a [--secret](https://www.pulumi.com/docs/iac/concepts/secrets/#secrets) flag. [Read more here.](https://www.pulumi.com/docs/iac/concepts/secrets/)


```bash
pulumi config set --secret dbPassword S3cr37
```
