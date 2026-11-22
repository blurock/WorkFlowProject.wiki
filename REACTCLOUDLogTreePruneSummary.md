Implemented the hierarchical execution log tree, declarative category subdivision table, same-job deduplication/pruning, single-user Super Admin selector, and the new job-type skill according to your approved selections:

1. Backend (REACTCLOUD)
server.js:
Extended TASK_OUTPUT_CATALOG into a shared declarative taxonomy table (defaultAccessMode, subCategoryField, targetField, signatureFormat, and extractTaxonomy) with submechanism_generation keyed by molecule + rootName (submechanism_generation::<molecule>::<rootName>).
Updated persistUserWorkspace(), /api/run-input, /api/run-commands, and GET /api/logs/list to persist and backfill catalogLabel, subCategory, targetName, and jobSignature on LogJobDocument.
Added GET /api/logs/taxonomy to expose the Category Subdivision Table to the frontend.
Extracted hardDeleteJobRecord() (5-step REACTCloudLoggingStrategy cleanup: GCS + mirrored doc + flat user doc + collectionGroup sweep + session subcollection sweep) and added POST /api/logs/prune-superseded to permanently delete older runs while keeping the latest run per (jobCategory, jobSignature).
2. Frontend (REACTInterface)
logging-admin.models.ts: Added JobCategoryTaxonomyItem, taxonomy fields on LogJobDocument, jobGroup/subCategory tree node types with supersededJobs, and latestOnly on LogFilterQuery.
logging-admin.service.ts:
Added getLogTaxonomy(), deriveJobTaxonomy() (fallback for legacy logs), buildCategorizedJobTree(), countSupersededRuns(), and pruneSupersededLogs().
Scoped getLogJobs() and sessionStorage caching per single userId.
logging-admin.component.ts, logging-admin.component.html, logging-admin.component.scss:
Execution Tree in Job View: Access Mode → Display Label (jobCategory) → Subcategory → Target, starting collapsed by default and auto-expanding matching branches when searching (with Expand / Collapse buttons).
Super Admin User Selector: Top-bar User dropdown defaulting to the admin's own logs so only one user's logs are displayed at a time.
Same-Job Deduplication & User-Controlled Pruning: Latest Only toggle (ON by default), expandable (+N older) pill to inspect earlier runs on demand, per-group Prune button, and toolbar Prune Superseded (N) button with confirmation modal.
Category Rules Modal: Read-only reference table showing how every job category subdivides and forms its same-job signature.
3. New Skill
AddExecutionLogJobType/SKILL.md: Step-by-step instructions for registering a new jobCategory across TASK_OUTPUT_CATALOG, classifyJob(), persistUserWorkspace(), and LoggingAdminService.DEFAULT_TAXONOMY.
Verification
node --check REACTCLOUD/orchestrator/server.js — passed.
./node_modules/.bin/tsc --noEmit -p tsconfig.app.json in REACTInterface — passed with 0 errors.

(Run ./deploy_reactcloud.sh when ready to deploy both backend and frontend updates to Cloud Run.)