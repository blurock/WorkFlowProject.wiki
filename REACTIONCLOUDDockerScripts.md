# Run once (if not already set up)
./setup_cloud_deploy.sh

# Run anytime after making changes
./deploy_reactcloud.sh

Created both executable scripts in /Users/edwardblurock/git/WorkFlowProject/ and verified their syntax with bash -n:

setup_cloud_deploy.sh — One-time Google Cloud setup (idempotent):

Checks gcloud login and sets the active project (blurock-database).
Enables run, cloudbuild, artifactregistry, firestore, and storage APIs.
Creates the react-images Artifact Registry Docker repository in europe-west1 if it doesn't already exist.
Grants roles/datastore.user, roles/storage.objectAdmin, and roles/iam.serviceAccountTokenCreator to the default Cloud Run compute service account.

deploy_reactcloud.sh — Rebuild & redeploy after code/Dockerfile changes:

Automatically cds to the workspace root and verifies cloudbuild.yaml, REACTCLOUD/Dockerfile, and the Ketcher Standalone bundle exist.
Runs gcloud beta builds submit --config=cloudbuild.yaml . to build the unified image in Cloud Build (no local Docker required).
Deploys the updated image to Cloud Run (reactcloud in europe-west1), prints the Service URL, and checks /api/health.