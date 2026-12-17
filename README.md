# lint-terraform

A composite action for linting Terraform configuration.

## Usage

```yaml
name: Lint

on: pull_request

permissions:
  contents: read

jobs:
  terraform:
    name: Terraform
    runs-on: ubuntu-24.04
    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Lint Terraform Configuration
        uses: craigsloggett/lint-terraform@v1
```

## Inputs

| Input                     | Required | Default            | Description                                                                |
| ------------------------- | -------- | ------------------ | -------------------------------------------------------------------------- |
| `terraform-version`       | No       | `1.15.4`           | The version of Terraform to use when running `terraform fmt` and `tflint`. |
| `tflint-version`          | No       | `0.62.1`           | The version of TFLint to use when running `tflint`.                        |
| `hcp-terraform-hostname`  | No       | `app.terraform.io` | The hostname of the HCP Terraform organization used to source modules.     |
| `hcp-terraform-api-token` | No       | Empty              | The API token used to lint Terraform modules in a Private Module Registry. |
