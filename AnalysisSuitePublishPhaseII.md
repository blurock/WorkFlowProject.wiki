Phase 2 is implemented and verified! Both REACTCLOUD and ANALYSISCLOUD now have full job lifecycle control, runaway protection, /tmp RAM hygiene, and long-TTL System catalog caching.

What Was Implemented

Job Lifecycle Control, Runaway Watchdog & Cancel/Extend APIs

Created REACTCLOUD/orchestrator/job-control.js and ANALYSISCLOUD/orchestrator/job-control.js:
Tracks every active chemdb and Reaction.exe process group (detached: true so canceling kills the entire process tree cleanly via SIGTERM → SIGKILL).
Runaway Watchdog: auto-terminates jobs on 90s output stall, 50 MB log flood, >1600 MB Linux RSS memory spike (/proc/<pid>/status), or hard timeout (5 min default / 30 min Admin).
Interactive "Continue?" Soft Checkpoint: triggers at 2 min (JOB_SOFT_CHECKPOINT_MS) with a 35-second confirmation window; auto-stops if unconfirmed or if the browser disconnects (5s grace period).
Mounted GET /api/jobs/active, GET /api/jobs/:jobId/status, POST /api/jobs/:jobId/extend, and POST /api/jobs/:jobId/cancel in REACTCLOUD/orchestrator/server.js and matching /api/analysis/jobs/* routes in ANALYSISCLOUD/orchestrator/analysis-routes.js, wired into ANALYSISCLOUD/orchestrator/analysis-runner.js and all heavy chemdb / Reaction.exe endpoints.

/tmp Hygiene & Orphan Sweeper (Cloud Run tmpfs Protection)

Started a 5-minute background /tmp orphan sweeper (plus immediate startup sweep) in both REACTCLOUD/orchestrator/server.js and ANALYSISCLOUD/orchestrator/server.js that purges abandoned workspaces while protecting actively running jobs.
Disabled persistent /tmp/reactcloud/users/<uid>/cache/ disk caching by default on Cloud Run (ENABLE_TMP_DISK_CACHE=false when K_SERVICE is set) so /tmp cannot exhaust container RAM.

Long-TTL System Catalog Cache + Smart Auto-Invalidation

Added a 4-hour in-memory cache for read-only System baseline summaries in scoped-db-resolver.js (listSummary) and REACTCLOUD/orchestrator/server.js (/api/mechanisms/list).
Automatically invalidates the affected collection cache on System-scope storeRecord, promoteToSystem, registerStoredMechanism, DELETE /api/mechanisms, and DELETE /api/db/record, and honors forceRefresh: true from the UI's Refresh button (react-cloud-api.service.ts, task-list-view.component.ts).

Global Frontend Active Job Bar + "Continue?" Checkpoint Popup

Created job-monitor.service.ts, job-tracking.interceptor.ts, and active-job-monitor.component.ts (mounted globally in app.config.ts and app.component.html).
Every compute run across REACT and AnalysisSuite automatically shows a floating bottom-right progress dock with live elapsed time, peak RAM (on Linux/Cloud Run), an instant Stop button, and an interactive "Long-Running Job — Continue?" modal with countdown when a job crosses its soft checkpoint.
Verification
node --check passed on all 7 modified/added JS orchestrator files.
23/23 unit tests passed (ANALYSISCLOUD/orchestrator/*.test.js), including 4 new tests in job-control.test.js covering checkpoint trigger, extend, tenant-checked cancel, runaway flood/stall auto-kill, and /tmp orphan sweeping.
Verified System catalog cache hit, forceRefresh, and automatic System-write invalidation.
ngc --noEmit -p tsconfig.app.json passed cleanly.
Deploy Phase 2 (or Test Locally First)
Local: restart with ./start_react_stack.sh --restart (and ./start_analysis_stack.sh if testing AnalysisSuite locally).
Cloud:
bash
./deploy_reactcloud.sh
./deploy_analysiscloud.sh
./deploy_hosting.sh

Let me know once you've tried Phase 2 or whenever you're ready to start Phase 3 (Per-User Compute/RAM Metering, Tier Quotas, Research Request & User Administration Page)!