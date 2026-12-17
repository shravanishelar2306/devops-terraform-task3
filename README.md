\# DevOps Task 3: Infrastructure as Code (IaC) with Terraform



Provisioned and destroyed a local Nginx Docker container using Terraform and the Docker provider inside WSL2 (Ubuntu).



\## Steps Performed

1\. `terraform init` – Initialized the project and downloaded the Docker provider.

2\. `terraform plan` – Previewed resources to be created.

3\. `terraform apply` – Created the `terraform-nginx` container exposed on port `8080`.

4\. `terraform state list` – Verified tracked resources in Terraform state.

5\. `terraform destroy` – Destroyed the container and image cleanly.



\## Files Included

\- `main.tf` – Terraform configuration

\- `init.log`, `plan.log`, `apply.log`, `state.log`, `destroy.log` – Execution logs

