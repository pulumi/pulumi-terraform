---
title: Terraform State
meta_desc: Read outputs from Terraform or OpenTofu state in your Pulumi programs.
layout: package
---

The Terraform State provider reads outputs from existing Terraform or OpenTofu state so your Pulumi programs can use them.
It supports state stored in a local file, Amazon S3, Azure Blob Storage, or a remote backend such as HCP Terraform.
It reads state only; it doesn't run Terraform or OpenTofu or manage the resources in that state.
It can't read state protected with OpenTofu's client-side state encryption.

{{% notes type="info" %}}
Pulumi has other ways to work with Terraform and OpenTofu, such as reading state with Pulumi ESC, storing Terraform state in Pulumi Cloud, and using any Terraform provider or module from Pulumi.
See [Terraform & OpenTofu](/docs/integrations/terraform/).
{{% /notes %}}

## Example

{{< chooser language "typescript,python,go,csharp,java,yaml,hcl" >}}

{{% choosable language typescript %}}

```typescript
import { state as tf_state } from "@pulumi/terraform";

let outputs = tf_state.getLocalReferenceOutput({
  path: "./terraform.0-12-24.tfstate",
});

export const state = outputs.outputs;
```

{{% /choosable %}}

{{% choosable language python %}}

```python
import pulumi
import pulumi_terraform as terraform

outputs = terraform.state.get_local_reference(path="./terraform.0-12-24.tfstate")

pulumi.export("state", outputs.outputs)
```

{{% /choosable %}}

{{% choosable language go %}}

```go
package main

import (
	"github.com/pulumi/pulumi-terraform/sdk/v6/go/terraform/state"
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
)

func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		state := state.GetLocalReferenceOutput(ctx, state.GetLocalReferenceOutputArgs{
			Path: pulumi.String("./terraform.0-12-24.tfstate"),
		})
		ctx.Export("state", state.Outputs())
		return nil
	})
}
```

{{% /choosable %}}

{{% choosable language csharp %}}

```csharp
using System.Collections.Generic;
using Pulumi;
using Pulumi.Terraform.State;

return await Deployment.RunAsync(() =>
{
    var outputs = GetLocalReference.Invoke(new GetLocalReferenceInvokeArgs
    {
        Path = "./terraform.0-12-24.tfstate",
    });

    return new Dictionary<string, object?>
    {
        ["state"] = outputs.Apply(x => x.Outputs),
    };
});
```

{{% /choosable %}}

{{% choosable language java %}}

```java
package myproject;

import com.pulumi.Pulumi;
import com.pulumi.core.Output;
import com.pulumi.terraform.state.StateFunctions;
import com.pulumi.terraform.state.inputs.GetLocalReferenceArgs;

public class App {
    public static void main(String[] args) {
        Pulumi.run(ctx -> {
            var output = StateFunctions.getLocalReference(GetLocalReferenceArgs.builder().path("./terraform.0-12-24.tfstate").build());
            ctx.export("state", output.applyValue(x -> x.outputs()));
        });
    }
}
```

{{% /choosable %}}

{{% choosable language yaml %}}

```yaml
name: terraform-local-state-with-yaml
runtime: yaml
outputs:
  state:
    fn::invoke:
      function: terraform:state:getLocalReference
      arguments:
        path: ./terraform.0-12-24.tfstate
      return: outputs
```

{{% /choosable %}}

{{% choosable language hcl %}}

```hcl
terraform {
  required_providers {
    terraform = {
      source = "pulumi/terraform"
    }
  }
}

data "terraform_state_local_reference" "state" {
  path = "./terraform.0-12-24.tfstate"
}

output "state" {
  value = data.terraform_state_local_reference.state.outputs
}
```

{{% /choosable %}}

{{< /chooser >}}
