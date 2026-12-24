# Monium Terraform Provider

Use [Yandex Monium](https://yandex.cloud/en/docs/monium/quickstart) API v4 to manage monitoring resources in Yandex Cloud. Install `monium-platform/monium` from the [Terraform Registry](https://registry.terraform.io/providers/monium-platform/monium/latest). Signed packages are also available on [GitHub Releases](https://github.com/monium-platform/terraform-provider-monium/releases).

## Create a dashboard

Install [Terraform](https://developer.hashicorp.com/terraform/install), configure the [Yandex Cloud CLI](https://yandex.cloud/en/docs/cli/quickstart), and make sure your account has [permission to manage dashboards](https://yandex.cloud/en/docs/monium/security/) in the target project.

### 1. Configure the provider

Create `main.tf` in an empty directory.

```hcl
terraform {
  required_providers {
    monium = {
      source  = "monium-platform/monium"
      version = "~> 4.0"
    }
  }
}

provider "monium" {
  endpoint  = "api.monium.yandex.cloud:443"
  auth_type = "iam"
}

variable "project_id" {
  type = string
}

resource "monium_dashboard" "overview" {
  project_id = var.project_id
  name       = "Service overview"
  widgets = [{
    position = { x = 0, y = 0, w = 36, h = 4 }
    text     = { text = "Service status" }
  }]
}

output "dashboard_id" {
  value = monium_dashboard.overview.id
}
```

Set your Monium project ID in `terraform.tfvars`. For a folder's default project, replace `<folder-id>` with your Yandex Cloud folder ID. Keep both underscores after `folder`.

```hcl
project_id = "folder__<folder-id>"
```

<details>
<summary>If the Terraform Registry is unreachable, use the Yandex Cloud mirror</summary>

Add the following to the [Terraform CLI configuration file](https://developer.hashicorp.com/terraform/cli/config/config-file) (`~/.terraformrc` on Linux and macOS or `%APPDATA%\terraform.rc` on Windows). If you already have a `provider_installation` block, merge the rules into it. Keep the same `source` in `main.tf`.

```hcl
provider_installation {
  network_mirror {
    url     = "https://terraform-mirror.yandexcloud.net/"
    include = ["registry.terraform.io/monium-platform/monium"]
  }
  direct {
    exclude = ["registry.terraform.io/monium-platform/monium"]
  }
}
```

</details>

### 2. Authenticate and review the plan

The example uses the Russia region. In the same shell, get an [IAM token](https://yandex.cloud/en/docs/iam/operations/iam-token/create) and run Terraform.

```bash
export MONIUM_TOKEN="$(yc iam create-token)"
terraform init
terraform validate
terraform plan
```

The plan should show one dashboard to create. Run `terraform apply` and confirm the changes. Terraform prints the new dashboard ID.

Pass the raw token without a `Bearer` prefix. Refresh it when it expires. To read a token from a file instead, unset `MONIUM_TOKEN` and set `MONIUM_TOKEN_FILE` to the file path. Keep tokens out of Terraform files and version control.

You can also set `MONIUM_ENDPOINT` and `MONIUM_AUTH_TYPE` in the environment and leave the provider block empty. Explicit provider settings take precedence.

## Resources and data sources

Each type works in both a `resource` block and a `data` block. Use `resource` to manage an object and `data` to read an existing one. The links below open the public API definitions.

| Terraform type | Purpose |
| --- | --- |
| [`monium_dashboard`](https://github.com/monium-platform/monium-api/blob/main/v4/dashboard/resources/dashboard.proto) | Arrange charts, text, and other widgets. |
| [`monium_notebook`](https://github.com/monium-platform/monium-api/blob/main/v4/notebook/resources/notebook.proto) | Manage a notebook and its time range. |
| [`monium_alert`](https://github.com/monium-platform/monium-api/blob/main/v4/alerting/alert/resources/alert.proto) | Define alert conditions. |
| [`monium_mute`](https://github.com/monium-platform/monium-api/blob/main/v4/alerting/mute/resources/mute.proto) | Silence notifications while alerts continue to run. |
| [`monium_slo`](https://github.com/monium-platform/monium-api/blob/main/v4/alerting/slo/resources/slo.proto) | Define an event-based or composite service level objective. |

To read an existing dashboard, use its ID, which can differ from its display name. Replace `existing-dashboard-id` with the actual ID.

```hcl
data "monium_dashboard" "existing" {
  project_id = var.project_id
  id         = "existing-dashboard-id"
}

output "dashboard_name" {
  value = data.monium_dashboard.existing.name
}
```

The other data sources also take `project_id` and `id`. For a child SLO, also set `parent_id`.

<details>
<summary>Notebook</summary>

```hcl
resource "monium_notebook" "report" {
  project_id = var.project_id
  name       = "Daily report"
  markup     = "# Service status"
  timeline = {
    from             = "now-1d"
    to               = "now"
    refresh_interval = 10000
  }
}
```

</details>

<details>
<summary>Alert</summary>

This example never fires. Replace `alarm_if(false);` with your alert condition.

```hcl
resource "monium_alert" "load" {
  project_id = var.project_id
  name       = "Service load"
  expression = {
    program  = "alarm_if(false);"
    settings = { window = "300s", delay = "0s" }
  }
}
```

</details>

<details>
<summary>Maintenance mute</summary>

Replace `api-latency` with an existing alert ID and adjust the UTC time range.

```hcl
resource "monium_mute" "maintenance" {
  project_id = var.project_id
  name       = "Scheduled maintenance"
  labels     = { "monium.managed_by" = "terraform" }
  selector = {
    selectors  = ["{alert.id='api-latency'}"]
    start_time = "2030-01-15T10:00:00Z"
    end_time   = "2030-01-15T11:00:00Z"
  }
}
```

</details>

<details>
<summary>Composite SLO</summary>

Change the selector to match existing SLOs in your project.

```hcl
resource "monium_slo" "availability" {
  project_id = var.project_id
  name       = "Service availability"
  period     = "86400s"
  delay      = "0s"
  composite = {
    evaluation_type = "SLO_EVALUATION_TYPE_AVG"
    target          = 0.99
    elements        = [{ selector = "name = \"api\"" }]
  }
}
```

</details>

## Import an existing resource

Define a matching `resource` block and run `terraform init`. Import the object before the first `apply`. Replace the example IDs with your own.

Dashboards, notebooks, alerts, and mutes use `project_id/id`.

```bash
terraform import monium_dashboard.overview 'folder__<folder-id>/existing-dashboard-id'
```

SLOs use a JSON object.

```bash
terraform import monium_slo.availability '{"project_id":"folder__<folder-id>","id":"existing-slo-id"}'
```

Run `terraform plan` after import. Adjust the configuration to avoid unintended changes before applying it.

## Store Terraform state

Terraform stores state locally by default. Keep state files out of version control. For shared environments, [configure the S3 backend with a private Yandex Object Storage bucket](https://yandex.cloud/en/docs/terraform/tutorials/terraform-state-storage). The backend needs its own storage credentials. The Monium IAM token only authenticates the provider.
