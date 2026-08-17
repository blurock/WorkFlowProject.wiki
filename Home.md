# Overview

Project | Deployment Platform | Production URL
-- | -- | --
Main Chatbot (Frontend) | Firebase Hosting | https://blurock-database.web.app
Admin UI (Manager Frontend) | Firebase Hosting | https://blurock-admin.web.app
Data Logic (Backend Manager) | Google Cloud Run | https://backend-data-manager-315685320181.europe-west1.run.app
Chat Logic (Backend Orchestration) | Google Cloud Run | https://my-java-backend-315685320181.europe-west1.run.app




# Workflow Project Notes

* [Deployment of the System](deployment) These are brief notes on deploying the chat and the admin (frontend and backend).
* [Notes on Authentication](authenticationnotes) These list a series of possibilities for authentication. For future reference
* [Ketcher Notes](KetcherImplementationNotes) These are notes on the ketcher molecular drawing implementation
* [@Autowired (Dependency Injection)](Autowired) Tells Spring to automatically provide the required dependency (like a database connection).
* [@PostConstruct (Lifecycle Initialization)](PostConstruct) Runs a method once the object is fully built and all its "plugs" (@Autowired) are connected.
* [SnapshotListener](SnapshotListener) Listening for changes in the Firestore collections and documents
* [@Autowired versus public static](AutowiredVsPublicStatic) Advantages and disadvantages to both
* [REACTCLOUD](REACTCLOUD)


# Notes
* [Workflow: Run a single Transaction](WorkFlowRunTransaction) Designing the workflow to run a transaction
* [SessionId](SessionId) How the session ID is instatiated
* [Environment Variables for Cloud Deployment](EnvironmentVariables) Where are environment variables (passwords, configurations, etc.) stored for a JAVA cloud deployment
* [K_SERVICE](K_SERVICE) 

# References

* [Developer’s Guide to AI Agent Protocols](https://developers.googleblog.com/developers-guide-to-ai-agent-protocols/)

