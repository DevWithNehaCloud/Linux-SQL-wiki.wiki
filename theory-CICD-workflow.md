**CI/CD stands for Continuous Integration and Continuous Delivery or Deployment.** It is a process that automatically validates code and helps deploy changes through a common pipeline.

In my project, I used GitHub Actions with Terraform. The process was as follows:

**Step 1: Pull the Code**  
First, I pulled the existing code from the central GitHub repository and created my own branch.

**Step 2: Make Infrastructure Changes**  
I made the required infrastructure changes using Terraform and saved the code.

**Step 3: Push the Code and Raise a Pull Request**  
I pushed my changes to GitHub and raised a pull request for review.

**Step 4: Manager Approval**  
After my manager approved the pull request, the code was merged into the master branch, generating a new commit ID.

**Step 5: Pipeline Execution**  
Our DevOps team configured the GitHub Actions pipeline. When triggered, it identified the target environment, such as Dev, Test, UAT, or Prod, and ran the following Terraform commands:
- `terraform fmt` – formats the Terraform code.
- `terraform init` – initializes the Terraform working directory.
- `terraform validate` – validates the Terraform configuration.
- `terraform plan` – shows the proposed infrastructure changes.

**Step 6: Review the Plan**  
After the plan was generated, our team reviewed it to verify that the proposed changes were as expected.

**Step 7: Apply the Changes**  
If everything was correct, an authorized user from the respective environment approved and executed the deployment using `terraform apply`.

**Step 8: Store Credentials Securely**  
We stored sensitive information, such as private keys, in GitHub Secrets. Non-sensitive configuration values, such as the OCI region and tenancy details, were stored in GitHub Variables.

This process helped us validate infrastructure changes through a common pipeline, control deployments, and reduce manual errors.