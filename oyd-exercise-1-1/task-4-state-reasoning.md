# Task 4 — State Reasoning

## State File Check

No `.tfstate` file exists in this directory, as shown by the directory listing. This means that `terraform apply` has not been run yet.

## Question & Answer

**1. What does the absence (or presence) of the state file tell you about the relationship between plan and state?**

The absence of the state file indicates that Terraform has not yet applied any changes to the infrastructure. The state file (`.tfstate`) is only created after running `terraform apply`, because it records the actual state of the managed resources after changes are made. 

This shows that the `terraform plan` command only simulates and previews the changes that would be made, but does not alter the real infrastructure or create a state file. The boundary between `plan` and `apply` is important: `plan` is for previewing, while `apply` actually makes changes and updates the state. The state file is essential for tracking what resources exist and their current configuration, enabling Terraform to manage updates and detect drift in future operations.
