# AI Test Prompt: Political Events Timeline System

### Objective

Your task is to write the application from scratch, including the core setup and configuration files, data model, and deployment configurations based on the detailed requirements below. The name of the application will be "The Agora Project"

### System Overview

The system will collect and display time-series data for political events. It must provide a filterable timeline and a tabular view of the data. The UI must be modern, responsive, and include accessibility features like dark mode and support for the OpenDyslexic font.

### Core Requirements & Data Model

1.  **Data Source:** Assume event data will be entered manually via a yet-to-be-built admin panel. Your task is to define the data structure.
2.  **Data Models:** Follow best practices to store event style data in the database.

### Technology Stack

* **Monorepo Manager:** `moon`
* **Frontend:** `htmx` and `Tailwind CSS`.
* **Backend:** Laravel 12 (as of August 2025, this is a future release) running on PHP 8.4 (future release).
* **Database:** `DuckDB`
* **Cache:** `Redis`
* **Search:** `Meilisearch`
* **Local Development:** `Docker Compose`
* **Deployment:** `Kubernetes` via a `Helm` chart.

### Your Tasks:

1.  **Directory Structure:** Output the complete directory and file structure for the monorepo using https://moonrepo.dev/moon `.moon`, including placeholder files (e.g., `README.md`, `.env.example`).
2.  **Laravel Migration:** Write the complete PHP code for the Laravel migration file to create the `events` table as defined in the data model.
3.  **Docker Compose File:** Create a `docker-compose.yml` file for local development. It must define services for:
    * `nginx`
    * `php-fpm` (your Laravel app)
    * `redis`
    * `meilisearch`
    * It should use a volume for the DuckDB file.
4.  **Kubernetes Helm Chart:** Create the basic structure and content for a Helm chart located in a `charts/` directory. Specifically, generate the following files:
    * `charts/app/Chart.yaml`
    * `charts/app/values.yaml` (including configurable replicas, image tags, and service types)
    * `charts/app/templates/deployment.yaml` (for the Laravel application)
    * `charts/app/templates/service.yaml`
5. **Application Code**: Generate the API & frontend code based on the provided specs and information
6. **Tests**: Write tests for the application, including unit tests and integration tests.
7. **Documentation**: Generate documentation for the application, including updating the README.md file to include any commands needed for installation, development or deployment of the application