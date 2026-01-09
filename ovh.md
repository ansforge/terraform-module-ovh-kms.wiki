# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "ovh" {
  source = "git::https://github.com/ansforge/terraform-module-ovh-kms.git?ref=ovh/v1.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0.0 |
| <a name="requirement_ovh"></a> [ovh](#requirement\_ovh) | ~> 2.8.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_ovh"></a> [ovh](#provider\_ovh) | ~> 2.8.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [ovh_okms.kms](https://registry.terraform.io/providers/ovh/ovh/latest/docs/resources/okms) | resource |
| [ovh_okms_credential.kms_credential](https://registry.terraform.io/providers/ovh/ovh/latest/docs/resources/okms_credential) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_certificate_type"></a> [certificate\_type](#input\_certificate\_type) | Type of certificate for the KMS credential. | `string` | `"ECDSA"` | no |
| <a name="input_create_credential"></a> [create\_credential](#input\_create\_credential) | Whether to create a KMS credential for access. | `bool` | `true` | no |
| <a name="input_credential_description"></a> [credential\_description](#input\_credential\_description) | Description of the KMS credential. | `string` | `"KMS access credential"` | no |
| <a name="input_credential_name"></a> [credential\_name](#input\_credential\_name) | Name of the KMS credential. | `string` | `"kms-credential"` | no |
| <a name="input_identity_urns"></a> [identity\_urns](#input\_identity\_urns) | List of identity URNs allowed to use this credential. | `list(string)` | `[]` | no |
| <a name="input_kms_key_name"></a> [kms\_key\_name](#input\_kms\_key\_name) | Name of the KMS key to create (informational). | `string` | `"ovh-kms-key"` | no |
| <a name="input_kms_subsidiary"></a> [kms\_subsidiary](#input\_kms\_subsidiary) | OVH subsidiary for the KMS resource. | `string` | `"FR"` | no |
| <a name="input_region"></a> [region](#input\_region) | OVH region for the KMS resource ('eu-west-rbx'). | `string` | `"eu-west-rbx"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_credential_certificate_pem"></a> [credential\_certificate\_pem](#output\_credential\_certificate\_pem) | PEM content of the credential certificate. |
| <a name="output_credential_id"></a> [credential\_id](#output\_credential\_id) | ID of the created KMS credential. |
| <a name="output_credential_name"></a> [credential\_name](#output\_credential\_name) | Name of the KMS credential. |
| <a name="output_credential_private_key_pem"></a> [credential\_private\_key\_pem](#output\_credential\_private\_key\_pem) | PEM content of the credential private key. |
| <a name="output_kms_id"></a> [kms\_id](#output\_kms\_id) | KMS ID. |
| <a name="output_kms_kmip_endpoint"></a> [kms\_kmip\_endpoint](#output\_kms\_kmip\_endpoint) | KMIP endpoint for the KMS. |
| <a name="output_kms_region"></a> [kms\_region](#output\_kms\_region) | Region of the KMS resource. |
| <a name="output_kms_rest_endpoint"></a> [kms\_rest\_endpoint](#output\_kms\_rest\_endpoint) | REST endpoint for the KMS. |
| <a name="output_kms_swagger_endpoint"></a> [kms\_swagger\_endpoint](#output\_kms\_swagger\_endpoint) | Swagger endpoint for the KMS. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.1` (2026-01-09)

- :twisted_rightwards_arrows:**[PR #4](https://github.com/ansforge/terraform-module-ovh-kms/pull/4)** - refactor: parameterize OVH subsidiary and clean up unused variables

## `v1.0.0` (2026-01-06)

- :twisted_rightwards_arrows:**[PR #3](https://github.com/ansforge/terraform-module-ovh-kms/pull/3)** - feat: CI/CD integration
- feat: move files for CD