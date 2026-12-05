Phase 1 is implemented and verified locally. Static UI assets (REACTInterface + ketcher) are now separated onto Firebase Hosting (https://blurock-database.web.app), while reactcloud and analysiscloud run as slim API-only services on Cloud Run (europe-west1) locked down to Hosting traffic with cost guardrails.

What Was Implemented

Hosting-Only Permissions, Strict CORS & Billing Pause (Backend)

REACTCLOUD/orchestrator/server.js and ANALYSISCLOUD/orchestrator/server.js:
Enforced strict CORS on Cloud Run (rejects unknown origins instead of allowing all; restricts to https://blurock-database.web.app and https://blurock-database.firebaseapp.com).
Added Hosting Origin / X-Forwarded-Host guard (RESTRICT_TO_HOSTING=true on Cloud Run) so direct non-Hosting calls to *.run.app are rejected with HTTP 403 (HOSTING_ORIGIN_REQUIRED), while /api/health, /api/analysis/health, and loopback C/C++ IPC continue working.
Added optional Firebase App Check verification (ENFORCE_APP_CHECK=true) ready for one-flag activation.
Added cached system_config/billing.readOnlyMode graceful billing safety pause on compute endpoints (plus GET /api/billing/status & POST /api/admin/billing/mode in REACTCLOUD/orchestrator/server.js).
Added GET /api/analysis/health in ANALYSISCLOUD/orchestrator/server.js so health checks route cleanly through Firebase Hosting.

Firebase Hosting Rewrites, Security Headers & Ketcher Bundle (Frontend)

REACTInterface/firebase.json: routes /api/analysis/** and /api/analysis-db/** → analysiscloud (europe-west1), /api/** → reactcloud (europe-west1), and ** → /index.html, with security headers (SAMEORIGIN for Ketcher iframe) and CDN caching.
REACTInterface/package.json: added build:hosting script that builds Angular production output and copies ketcher/example/dist/standalone into dist/reactinterface/browser/ketcher/.
analysis-suite.service.ts & auth.interceptor.ts: switched health check to /api/analysis/health and exempted it from AUTH_REQUIRED.

Slim API Docker Image & Free-Tier Cloud Build

REACTCLOUD/Dockerfile: removed Angular build stage & Ketcher copy (now API-only) and installed GNU time in both REACTCLOUD/Dockerfile and ANALYSISCLOUD/Dockerfile (ready for Phase 3 CPU/RSS metering).
cloudbuild.yaml & cloudbuild.analysis.yaml: removed paid E2_HIGHCPU_8 so builds use the free-tier default worker (120 min/day).

Deployment & GCP Cost-Guardrail Scripts

deploy_reactcloud.sh & deploy_analysiscloud.sh: deploy both services to europe-west1 with --min-instances 0, --max-instances 2, --timeout 300, RESTRICT_TO_HOSTING=true, and strict ALLOWED_ORIGINS.
deploy_hosting.sh: builds Angular + Ketcher and deploys to Firebase Hosting (--preview supported for staging first).
setup_gcp_cost_guardrails.sh & budget-pause-function/index.js: configures Artifact Registry keep-last-2 cleanup policy, GCS 30-day lifecycle on timestamped job logs (*_execution.log, *_run.inp, *_read.api.inp, *.out), and a €20 monthly budget with alerts at €5 / €10 / €15 / €20 + optional automatic read-only safety pause Cloud Function.
Verification Run
bash -n passed on all 4 scripts.
node --check passed on REACTCLOUD/orchestrator/server.js, ANALYSISCLOUD/orchestrator/server.js, and scripts/budget-pause-function/index.js.
All 19/19 ANALYSISCLOUD orchestrator unit tests passed.
ngc --noEmit -p tsconfig.app.json and JSON validation passed cleanly.
Exact Order to Deploy & Test Phase 1

Run these from /Users/edwardblurock/git/WorkFlowProject (both Cloud Run services must exist before deploying Hosting rewrites):

bash
# 1. Deploy slim REACTCLOUD API to Cloud Run (europe-west1)
./deploy_reactcloud.sh
# 2. Deploy AnalysisCloud to Cloud Run (europe-west1)
./deploy_analysiscloud.sh
# 3. Build Angular + Ketcher and deploy to Firebase Hosting (test with --preview first if desired)
./deploy_hosting.sh --preview
# Once preview looks good:
./deploy_hosting.sh
# 4. Apply Artifact Registry cleanup, GCS log lifecycle, and €5/€10/€15/€20 budget alerts
./scripts/setup_gcp_cost_guardrails.sh
# (Optional: add DEPLOY_PAUSE_FUNCTION=true to also deploy the €20 auto read-only pause function)

After step 3, verify Hosting → Cloud Run communication:

bash
curl -fsS https://blurock-database.web.app/api/health
curl -fsS https://blurock-database.web.app/api/analysis/health

And verify in Firebase Console → Authentication → Settings → Authorized domains that blurock-database.web.app is listed (it is by default). Once you verify Phase 1 live, we can move straight into Phase 2 (Stop Job + "Continue?" popup + /tmp hygiene + smart System catalog cache)!