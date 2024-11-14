For a React frontend and Spring Boot backend setup with a PostgreSQL database:

**Azure App Service is a good choice if:**

* Your application has moderate or predictable traffic.
* You’re looking for a straightforward deployment without much DevOps overhead.
* Cost savings are a priority, and you don’t require complex networking configurations.

You can set up:
* One App Service instance for the React frontend (deployed as a static site or container).
* Another App Service instance for the Spring Boot backend.

**AKS might be better if:**

* Your application needs complex container orchestration, high availability, or advanced scaling.
* You have other microservices or need custom network configurations.
* You expect to scale significantly and want granular control over the infrastructure.