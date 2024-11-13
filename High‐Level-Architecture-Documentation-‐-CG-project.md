## **Overview**

The solution is designed to deploy and manage a multi-tier application with a React frontend and a Spring Boot backend. The application uses a PostgreSQL database and is hosted on Azure Kubernetes Service (AKS). The architecture leverages Azure DevOps for CI/CD, Terraform for infrastructure-as-code (IaC), and Azure Monitor for observability.

## **Architecture Components :**
1. **Infrastructure Layer (Provisioned by Terraform)** -
The infrastructure layer is defined using Terraform and includes the following components:
* **Azure Resource Group:** Each environment (e.g., dev, staging, prod) has a dedicated resource group to isolate resources.
* **Azure Kubernetes Service (AKS):** Hosts the application’s frontend and backend as containerized services. AKS is configured with auto-scaling to handle varying loads.
* **Azure Container Registry (ACR):** Stores Docker images for the frontend and backend applications, allowing AKS to pull images directly from ACR.
* **Azure PostgreSQL Database:** Replaces the local in-memory database, providing a managed, scalable database solution for the backend.
* **Azure Log Analytics and Azure Monitor:** Integrated with AKS to collect and monitor logs, metrics, and alerts across the application.

Each environment is configured with RBAC (Role-Based Access Control) using Azure Active Directory (AAD) groups, ensuring secure access to resources and consistent permissions across environments.

2. **Application Layer**
* **Frontend:** A React application served in a Docker container, exposing a UI for users. The frontend communicates with the backend API over a secure, internal network within AKS.
* **Backend:** A Spring Boot application providing REST APIs, deployed in a separate container on AKS. It connects to the PostgreSQL database and serves data to the frontend application.
3. **CI/CD Pipelines (Managed by Azure DevOps)**
Azure DevOps pipelines are configured to handle the deployment process:
* **CI/CD Pipeline:**
* **Build:** Compiles the backend application, builds Docker images for both frontend and backend, and pushes the images to Azure Container Registry.
* **Deploy Infrastructure:** Uses Terraform to provision and manage resources on Azure, including AKS, ACR, PostgreSQL, and network configurations.
* **Deploy Application:** Deploys the Docker images to AKS using Kubernetes manifests.
* **Approval Step:** For production deployments, a manual approval step is required to ensure quality control before applying changes.
* **Cleanup Pipeline:** A separate pipeline to destroy resources in a specified environment. The pipeline includes a preview step that shows resources scheduled for deletion and requires manual approval before executing the terraform destroy command.

4. **Networking and Security**
* **Virtual Network and Subnets:** The AKS cluster and PostgreSQL database are deployed within an Azure Virtual Network to ensure secure communication between services.
* **ClusterIP and Ingress controller:** The frontend and backend services are exposed within AKS using an ClusterIP and ingress is used to expose it publicly.
* **RBAC and AAD Integration:** Access to resources is controlled using Azure AD groups, with different groups and roles assigned to each environment (e.g., AKS_Contributor_Group_Dev, AKS_Reader_Group_Dev).

## **Workflow :**
1. **Infrastructure Provisioning**
Initialize and Apply Terraform: The CI/CD pipeline runs terraform init and terraform apply to create and configure resources on Azure.
Environment-Specific Configurations: Environment-specific .tfvars files ensure unique configurations for each environment (dev, staging, prod).
2. **Application Deployment**
Build and Push Docker Images: The pipeline builds Docker images for frontend and backend applications and pushes them to ACR.
Deploy to AKS: The pipeline applies Kubernetes manifests to deploy the application containers to the AKS cluster.
3. **Monitoring and Observability**
Azure Monitor: Collects and visualizes application logs, metrics, and errors.
Alerts: Alerts are configured in Azure Monitor for key metrics, such as CPU and memory usage, to notify the team of any potential issues.
Log Analytics: Aggregates logs across AKS, PostgreSQL, and other Azure resources, enabling deep analysis and troubleshooting.
4. **Environment-Specific Cleanup**
The cleanup pipeline runs terraform plan -destroy to preview deletions and requires manual approval before executing terraform destroy to ensure accidental deletions are avoided in each environment.

## **Key Features and Benefits:**
* **Environment Isolation:** Each environment (dev, staging, prod) has dedicated resources and configurations, enabling independent deployment and testing.
* **Scalability:** AKS is configured with auto-scaling, allowing the application to handle increased loads without manual intervention.
* **Security and Compliance:** Role-based access control, Azure AD integration, and managed database services ensure a secure and compliant infrastructure.
* **Observability:** Azure Monitor and Log Analytics provide full visibility into application performance, logs, and health.
* **Controlled Cleanup:** The cleanup pipeline enables safe teardown of resources with a preview and approval step, reducing the risk of accidental data loss.

## **Diagram :**
The architecture can be summarized with the following components:



                          ┌────────────────────────┐
                          │     GitHub Repos       │
                          └────────────────────────┘
                                   │
                                   ▼
                          ┌────────────────────────┐
                          │   Azure DevOps CI/CD   │
                          └────────────────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
                    ▼                             ▼
         ┌─────────────────────┐       ┌─────────────────────┐
         │    Terraform IaC    │       │   App Deployment    │
         └─────────────────────┘       └─────────────────────┘
                    │                             │
                    ▼                             ▼
     ┌─────────────────────────┐       ┌─────────────────────────┐
     │       AKS Cluster       │       │    Azure PostgreSQL     │
     │ (Frontend & Backend)    │       │       Database          │
     └─────────────────────────┘       └─────────────────────────┘
                    │
                    ▼
      ┌──────────────────────────────┐
      │      Azure Monitor &         │
      │     Log Analytics Setup      │
      └──────────────────────────────┘






