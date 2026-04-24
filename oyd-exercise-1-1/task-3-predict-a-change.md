# Task 3 — Predict a Change

## Terraform Plan Diff Section

```
Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_s3_bucket.exercise will be created
  + resource "aws_s3_bucket" "exercise" {
      + acceleration_status         = (known after apply)
      + acl                         = (known after apply)
      + arn                         = (known after apply)
      + bucket                      = "oyd-exercise-bucket-2026"
      + bucket_domain_name          = (known after apply)
      + bucket_prefix               = (known after apply)
      + bucket_regional_domain_name = (known after apply)
      + force_destroy               = false
      + hosted_zone_id              = (known after apply)
      + id                          = (known after apply)
      + object_lock_enabled         = (known after apply)
      + policy                      = (known after apply)
      + region                      = (known after apply)
      + request_payer               = (known after apply)
      + tags                        = {
          + "Environment" = "dev"
          + "ManagedBy"   = "terraform"
          + "Owner"       = "Daniel"
        }
      + tags_all                    = {
          + "Environment" = "dev"
          + "ManagedBy"   = "terraform"
          + "Owner"       = "Daniel"
        }
      + website_domain              = (known after apply)
      + website_endpoint            = (known after apply)

      + cors_rule (known after apply)
      + grant (known after apply)
      + lifecycle_rule (known after apply)
      + logging (known after apply)
      + object_lock_configuration (known after apply)
      + replication_configuration (known after apply)
      + server_side_encryption_configuration (known after apply)
      + versioning (known after apply)
      + website (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

## Questions & Answers

**1. Did Terraform propose to destroy and recreate the bucket, or update it in place?**

Terraform proposed to create the bucket (since it does not exist yet). If the bucket already existed and you only added a tag, Terraform would update it in place, not destroy and recreate it.

**2. Why does that distinction matter?**

This distinction matters because destroying and recreating a resource can lead to data loss, downtime, or changes in resource identifiers (like ARNs or URLs). Updating in place is safer and preserves the existing resource and its data, minimizing risk and disruption.
