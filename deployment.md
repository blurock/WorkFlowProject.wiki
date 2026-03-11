# Project Architecture Summary
We've established a robust, professional-grade infrastructure for your project:

## Backend Services (Google Cloud Run)

[backend-data-manager](https://backend-data-manager-315685320181.europe-west1.run.app/): Handles administrative, ontology, and search tasks. We used the "Big JAR" strategy with Jib to ensure all local dependencies are correctly bundled.

[backend-orchestrator](https://my-java-backend-315685320181.europe-west1.run.app/): Manages chat and workflow execution logic.
Frontend Applications (Firebase Hosting Multisites)

[Main Chatbot (blurock-database.web.app)](https://blurock-database.web.app/): Dedicated home for your user-facing AI chat.

[Admin Manager (blurock-admin.web.app)](https://blurock-admin.web.app/): Your dedicated administrative dashboard for managing ontology terms and extractions.

## Cross-Platform Integration

Local & Cloud Ready: The Angular environments are configured so you can switch between local development (localhost:8085) and production cloud environments with a single build command.

CORS Security: Both backends are correctly configured to allow secure communication from your new domains.

Quick Tips for Future Work:
* To Deploy Admin: Run npm run deploy inside the manager-frontend folder.
* To Deploy Chatbot: Run npm run deploy (which I added to the package.json) inside the frontend folder.

To Deploy Backend Manager: Run mvn clean deploy -Pdeploy -DskipTests inside the backend-data-manager folder.