## **Infra pipeline - Multistage**
> **Stage1 -** Init,
> **Stage2 -** Plan,
> **Stage3 -** Apply with manual validation
* **Deploy Infrastructure:** Uses Terraform to provision Azure infrastructure.
* **Monitor and Manage Deployed Resources:** Use Azure Monitor, Log Analytics, and RBAC to monitor and manage deployed resources.


## **Backend and Frontend multistage pipeline** (there is separate pipeline for it)

* **Build Stage:** Compiles the code and builds Docker images for both backend and frontend.
* **Deploy Application stage:** Deploys the Docker images to AKS using Kubernetes manifests.
* **Approval Step:** Requires manual approval for production deployments.

## **# Running destroy(cleanup) pipeline**

Trigger the Pipeline Manually:

* In Azure DevOps, go to Pipelines > Your Cleanup Pipeline > Run Pipeline.
Select the environment (dev, staging, prod) from the environment parameter dropdown.
* Review the Destroy Plan:
After the Preview stage completes, review the tfplan artifact to see which resources are set for deletion.
Confirm that the resources marked for deletion match expectations for the cleanup.
* Manual Approval:
If the plan is correct, approve the manual validation step to proceed with the destroy operation in the Destroy stage.
Once approved, the pipeline will apply the destroy plan, deleting the specified resources.