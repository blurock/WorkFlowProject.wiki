# Security Audit & Implementation Plan: Authentication, Role-Based Access Control, and Endpoint Hardening

## 1. Executive Summary: Current State vs. Target Architecture

Below is a summary of what is **currently implemented** across `REACTInterface`, `REACTCLOUD`, and Firebase configuration compared against your security requirements:

| Security Area | Currently Implemented | Security Gaps Identified | Target Implementation |
| :--- | :--- | :--- | :--- |
| **Account Authorization** | [`AuthService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/auth.service.ts#L42-L86) supports Google Sign-In (`GoogleAuthProvider`) plus unauthenticated local/dev preset logins (`reactcloud-bearer-token-*`). | 1. Landing page ([`landing-page.component.html`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/landing-page/landing-page.component.html#L56-L91)) exposes dev preset buttons in production, including an **"Edward (Google UID)"** button that mints a fake token for `UOqk0KtFtaXma5TGsi8Seh9RMbx1`.<br>2. [`authenticateUser`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L46-L87) accepts `reactcloud-bearer-token-*` and falls back to `user_anonymous` when no token is provided.<br>3. No user approval/authorization status (`authorized: true`) check exists—any Google account can log in and run jobs.<br>4. Expired Firebase ID tokens (>1 hr) are not automatically refreshed in `localStorage`. | 1. Require real Firebase Auth ID tokens for all logins; gate dev tokens behind `NODE_ENV === 'development'` (localhost only).<br>2. Maintain a `users/{uid}` profile & authorization registry in Firestore + Firebase Custom Claims (`role`, `authorized`).<br>3. Add `onIdTokenChanged` listener in `AuthService` to keep tokens fresh. |
| **Administrator Designation (No Hardcoding)** | Hardcoded checks for `UOqk0KtFtaXma5TGsi8Seh9RMbx1` and `edward.blurock@gmail.com` (plus loose `email.includes('edward')`) in [`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L675-L679), [`logging-admin.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/logging-admin.service.ts#L39-L68), and [`LoginController.java`](file:///Users/edwardblurock/git/WorkFlowProject/DatasetBackgroundServices/src/main/java/info/esblurock/background/services/controllers/LoginController.java#L147). | 1. Hardcoded UIDs/emails scattered across frontend and backend.<br>2. In [`logging-admin.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/logging-admin.service.ts#L56), `if (!user) return true;` grants Super-Admin UI status when unauthenticated.<br>3. No role-based distinction for **System Data** vs. **Personal Data** writes. | Use **Firebase Custom Claims** (`{ role: 'admin', authorized: true }`) backed by a Firestore `users/{uid}` document and an environment/secret bootstrap variable (`INITIAL_ADMIN_UID` / CLI script). Zero hardcoded UIDs or emails in source code. |
| **Firebase Auth Providers** | Only `GoogleAuthProvider` is wired in [`REACTInterface/src/app/services/auth.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/auth.service.ts#L42-L66). (`manager-frontend` and `frontend` also wire `GithubAuthProvider`). | Missing Email/Password (sign-in, registration, password reset, email verification), GitHub, Microsoft, Apple/OIDC providers in `REACTInterface`. | Enable and expose all supported Firebase Auth providers in `REACTInterface`: **Google**, **GitHub**, **Microsoft**, and **Email/Password** (with email verification & password reset), plus account linking (`linkWithCredential`). |
| **Endpoint Security (`/api/*`)** | [`authenticateUser`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L46-L87) is attached to `/api/run-*`, `/api/logs/*`, and `/api/upload*`. | 1. **13 database endpoints** (`/api/db/store`, `/api/db/fetch`, `/api/db/delete`, `/api/db/purgeCollection`, `/api/db/listSummary`, `/api/db/searchRxnPatternsByCenter`, `/api/db/generateNextID`, `/api/db/storeSearchKeys`, `/api/db/fetchSearchKeys`, `/api/db/findOrCreateObjectIDClass`, `/api/db/storeObjectIDClass`, `/api/db/keys`) and `GET /api/submechanisms` ([`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1618)) have **no auth middleware** and trust `req.body.uid` from the caller.<br>2. Note: The C binary `chemdb` ([`datum.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/dbase/datum.c#L27-L102)) calls `/api/db/*` over `127.0.0.1:8085` without an `Authorization` header.<br>3. Cross-tenant vulnerabilities in `GET /api/logs/content` and `DELETE /api/logs/job` allow reading/deleting arbitrary GCS/Firestore paths. | 1. Enforce strict `authenticateUser` + `requireAuthorizedUser` on **all** `/api/*` endpoints (except `/api/health`).<br>2. Secure C-binary IPC (`datum.c` -> `127.0.0.1:8085/api/db/*`) using a per-process cryptographic `REACT_IPC_SECRET` header + loopback (`127.0.0.1`) check.<br>3. Never trust client-supplied `req.body.uid` unless the user has `role === 'admin'` or is reading shared `'system'` data. |
| **System vs. Personal Data** | Currently uses `'user_default_local'` as a makeshift shared namespace in [`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L2414-L2416) and [`existence-check.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/existence-check.service.ts). | Any unauthenticated caller can overwrite or purge `'user_default_local'` via `/api/db/purgeCollection` or `/api/db/store`. | Formalize two data scopes:<br>- **System Data** (`users/system/...` or `users/user_default_local/...`): Readable by all authorized users; **writable/deletable only by Admins**.<br>- **Personal Data** (`users/{uid}/...`): Readable and writable only by the owning `{uid}` (and Admins). |
| **Firestore & Storage Rules** | [`DatasetBackgroundServices/firestore.rules`](file:///Users/edwardblurock/git/WorkFlowProject/DatasetBackgroundServices/firestore.rules) and [`storage.rules`](file:///Users/edwardblurock/git/WorkFlowProject/DatasetBackgroundServices/storage.rules) allow any signed-in user to read/write everything (`if request.auth != null`). [`frontend/firestore.rules`](file:///Users/edwardblurock/git/WorkFlowProject/frontend/firestore.rules) omits `/users/{uid}` completely. | Any authenticated user using the Firebase client SDK can read, modify, or delete another user's Firestore records or GCS files. | Unify and deploy strict multi-tenant `firestore.rules` and `storage.rules` enforcing `request.auth.token.authorized == true`, per-user ownership (`request.auth.uid == uid`), and `request.auth.token.role == 'admin'` for system writes. |

---

## 2. Eliminating Hardcoded Administrator Identity

Instead of hardcoding `edward.blurock@gmail.com` or `UOqk0KtFtaXma5TGsi8Seh9RMbx1` in TypeScript, JavaScript, or Java code, we will use **Firebase Auth Custom Claims** synchronized with a protected Firestore `users/{uid}` collection:

```mermaid
sequenceDiagram
    participant AdminCLI as Bootstrap Script / Env Var
    participant FBAuth as Firebase Auth (Custom Claims)
    participant Firestore as Firestore (users/{uid})
    participant Client as REACTInterface (Angular)
    participant Server as REACTCLOUD Orchestrator

    AdminCLI->>FBAuth: setCustomUserClaims(uid, { role: 'admin', authorized: true })
    AdminCLI->>Firestore: Upsert users/{uid} { role: 'admin', status: 'active' }
    Client->>FBAuth: Sign in (Google / GitHub / Email / Microsoft)
    FBAuth-->>Client: ID Token (JWT containing claims: role, authorized)
    Client->>Server: API Request with Authorization: Bearer <ID_TOKEN>
    Server->>FBAuth: admin.auth().verifyIdToken(token)
    Server->>Server: Read decodedToken.role & decodedToken.authorized
```

### How It Works Without Hardcoding:
1. **Firebase Custom Claims + Firestore `users/{uid}` Document**:
   - Every user has custom claims on their Firebase Auth JWT:
     ```json
     {
       "role": "admin" | "researcher" | "viewer",
       "authorized": true
     }
     ```
   - A mirrored document in Firestore `users/{uid}` stores profile and role metadata (`uid`, `email`, `displayName`, `providerIds`, `role`, `authorized`, `createdAt`, `lastLoginAt`, `approvedBy`).
2. **One-Time / Environment Bootstrap (Zero Hardcoding in Code)**:
   - On server startup, [`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js) reads an optional environment variable `ADMIN_BOOTSTRAP_UIDS` or `ADMIN_BOOTSTRAP_EMAILS` (stored in Cloud Run environment configuration / Secret Manager, never committed to code) **or** you run a one-time CLI management script (`node scripts/manage-users.js --set-admin <email-or-uid>`) that sets the Firebase Custom Claim `role: 'admin', authorized: true` on your account in Firebase Auth.
   - Once the claim is set in Firebase Auth, it persists on your Google/Firebase account across deployments, browsers, and services (`REACTInterface`, `REACTCLOUD`, `DatasetBackgroundServices`, `firestore.rules`, `storage.rules`) without any UID or email in source code.
3. **Admin User Management UI & API**:
   - From the Admin panel in `REACTInterface`, any user with `role === 'admin'` can view all registered accounts, approve pending accounts (`authorized: true`), revoke access, or promote/demote other administrators (`POST /api/admin/users/:uid/role`).

---

## 3. System Data vs. Personal Data Architecture

Because you noted that distinguishing between **System Data** and **Personal Data** will become important:

- **Personal Data Scope (`scope: 'personal'`, stored under `users/{req.user.uid}/...`)**:
  - Default target for standard users (`role: 'researcher'`).
  - Users can read, write, and delete only their own molecules, substructures, reaction patterns, mechanisms, jobs, and GCS files.
- **System Data Scope (`scope: 'system'`, stored under `users/system/...` with legacy read-compatibility for `users/user_default_local/...`)**:
  - Readable by all authorized users (used as the shared reference catalog during existence checks and mechanism generation when a structure isn't in the user's personal database).
  - **Writable, modifiable, and purgeable ONLY by users with `role === 'admin'`**.
  - When an Administrator is logged in, the UI can provide a **Target Scope Toggle (`Personal Workspace` vs. `System Catalog`)** so the administrator can explicitly choose whether database imports/stores (`ReadCheckStore`, `save-lsr`, `purgeCollection`) write to their personal sandbox or publish to the global system catalog.

---

## 4. Securing Endpoints & C-Binary (`chemdb`) Internal IPC

> [!IMPORTANT]
> **Why `/api/db/*` requires special handling**:
> When `server.js` executes the compiled C binary `chemdb` (during `/api/run-input`, `/api/run-commands`, `/api/run-submechanism`), the C code in [`REACTCLOUD/dbase/datum.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/dbase/datum.c#L27-L102) (`PostJSONToOrchestrator`) opens a raw TCP socket to `127.0.0.1:8085` and posts to `/api/db/fetch`, `/api/db/store`, `/api/db/generateNextID`, `/api/db/findOrCreateObjectIDClass`, etc.
> Meanwhile, the Angular frontend [`REACTInterface`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/existence-check.service.ts) *also* calls `/api/db/*` directly over HTTPS on Cloud Run!

To secure `/api/db/*` without breaking `chemdb`:

1. **Dual-Mode Authentication Middleware (`authenticateApiOrInternalIpc`)**:
   - **External HTTP(S) Requests (from Angular Frontend)**: Must carry a valid `Authorization: Bearer <Firebase_ID_Token>` with `authorized === true`.
   - **Internal C-Binary Loopback Requests (`chemdb` -> `127.0.0.1:8085`)**:
     - When `server.js` starts, it generates a random 256-bit secret in memory (`INTERNAL_IPC_SECRET = crypto.randomBytes(32).toString('hex')`) and passes it into `spawn(CHEMDB_BIN, ..., { env: { ...process.env, REACT_IPC_SECRET: INTERNAL_IPC_SECRET, REACT_USER_UID: req.user.uid } })`.
     - In [`REACTCLOUD/dbase/datum.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/dbase/datum.c#L59-L65), `PostJSONToOrchestrator` includes `X-React-Internal-Secret: <getenv("REACT_IPC_SECRET")>\r\n` in the HTTP header.
     - `server.js` only accepts `X-React-Internal-Secret` if `req.socket.remoteAddress` is loopback (`127.0.0.1` / `::1`) **and** the secret matches `INTERNAL_IPC_SECRET` in constant time (`crypto.timingSafeEqual`).
2. **Enforcing Tenant Ownership on Every Endpoint**:
   - **Reads (`/api/db/fetch`, `/api/db/listSummary`, `/api/db/searchRxnPatternsByCenter`, `/api/db/fetchSearchKeys`, `/api/db/keys`)**:
     - Allowed if `targetUid === req.user.uid`, OR `targetUid === 'system'` / `'user_default_local'`, OR `req.user.role === 'admin'`.
   - **Writes & Deletes (`/api/db/store`, `/api/db/delete`, `/api/db/purgeCollection`, `/api/db/generateNextID`, `/api/db/storeSearchKeys`, `/api/db/findOrCreateObjectIDClass`, `/api/db/storeObjectIDClass`)**:
     - Allowed on personal data **only** if `targetUid === req.user.uid`.
     - Allowed on system data (`'system'` / `'user_default_local'`) **only** if `req.user.role === 'admin'`.
   - **Log Content & Deletion (`/api/logs/content`, `DELETE /api/logs/job`, `/api/logs/purge-all`, `/api/logs/prune`)**:
     - Validate that `gcsPath`, `gcsPrefix`, and `docPath` strictly start with `users/${req.user.uid}/` unless `req.user.role === 'admin'`.

---

## 5. Step-by-Step Implementation Plan

### Phase 1: Role-Based Access Control & Account Authorization (Backend + CLI)
- **[NEW] `REACTCLOUD/orchestrator/scripts/manage-users.js`**:
  - CLI utility using `firebase-admin` to bootstrap or manage user roles (`--set-admin <uid|email>`, `--authorize <uid|email>`, `--revoke <uid|email>`, `--list`) without hardcoding anything in application source.
- **[MODIFY] [`REACTCLOUD/orchestrator/server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)**:
  - Remove hardcoded UID/email checks (`UOqk0KtFtaXma5TGsi8Seh9RMbx1`, `edward.blurock@gmail.com`, `includes('edward')`).
  - Update `authenticateUser` middleware:
    - Reject missing tokens with `401 Unauthorized` (remove `user_anonymous` fallback).
    - Restrict `reactcloud-bearer-token-*` to `process.env.ALLOW_DEV_TOKENS === 'true'` and `127.0.0.1` only (disabled by default and never active in Cloud Run).
    - Verify Firebase ID Token via `admin.auth().verifyIdToken(token, true)`.
    - Read `role` (`decodedToken.role || userDoc.role`) and `authorized` (`decodedToken.authorized ?? userDoc.authorized`).
  - Add `/api/auth/session` endpoint:
    - Called by frontend on login; records/updates `users/{uid}` profile in Firestore (`email`, `displayName`, `providerData`, `lastLoginAt`), checks if account is `authorized` (or matches `ADMIN_BOOTSTRAP_EMAILS` env var on first run), and returns `{ uid, email, role, authorized, scopes }`.
  - Add Admin User Management endpoints (protected by `requireAdmin`):
    - `GET /api/admin/users` — List all Firebase Auth / Firestore users and their `role` and `authorized` status.
    - `PATCH /api/admin/users/:uid` — Authorize/block a user (`authorized: true/false`) or update their `role` (`'admin' | 'researcher' | 'viewer'`), updating both Firebase Custom Claims and `users/{uid}` in Firestore.

### Phase 2: Full Firebase Auth Provider Support & Frontend Hardening (`REACTInterface`)
- **[MODIFY] [`REACTInterface/src/app/services/auth.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/auth.service.ts)**:
  - Expand `UserProfile` interface with `role: 'admin' | 'researcher' | 'viewer'`, `authorized: boolean`, `emailVerified: boolean`, and `providerId: string`.
  - Add `onIdTokenChanged(this.firebaseAuth, ...)` listener so `localStorage` token and Angular signals (`currentUser`, `isAdmin`, `isAuthorized`) automatically stay in sync and refresh before the 1-hour JWT expiration.
  - Add sign-in methods for all major Firebase Auth providers:
    - **Google** (`GoogleAuthProvider`)
    - **GitHub** (`GithubAuthProvider`)
    - **Microsoft** (`OAuthProvider('microsoft.com')`)
    - **Apple** (`OAuthProvider('apple.com')`)
    - **Email & Password** (`signInWithEmailAndPassword`, `createUserWithEmailAndPassword`, `sendPasswordResetEmail`, `sendEmailVerification`)
- **[MODIFY] [`REACTInterface/src/app/components/landing-page/landing-page.component.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/landing-page/landing-page.component.ts) & [`.html`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/landing-page/landing-page.component.html)**:
  - Remove the unauthenticated dev preset buttons ("Edward (Google UID)", "Default Local", "Alice", "Bob", and unverified "Custom Sign In") from production builds (only render if `isDevMode()` and explicitly enabled).
  - Add clean provider buttons (Google, GitHub, Microsoft, Email/Password Sign-In / Sign-Up / Forgot Password).
  - Show a clear **"Account Pending Administrator Approval"** screen if a user signs in with a valid Firebase account that has not yet been authorized (`authorized === false`).
- **[MODIFY] [`REACTInterface/src/app/services/logging-admin.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/logging-admin.service.ts)**:
  - Replace hardcoded `SUPER_ADMIN_UID` and `email.includes('edward')` checks with `this.authService.isAdmin()` (derived directly from the verified Firebase ID token custom claim `role === 'admin'`).
- **[NEW] `REACTInterface/src/app/guards/admin.guard.ts` & [MODIFY] [`auth.guard.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/guards/auth.guard.ts)**:
  - Update `authGuard` to require both `isAuthenticated()` and `isAuthorized()`.
  - Add `adminGuard` to `/logging-admin` (and User Management view) in [`app.routes.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/app.routes.ts), and hide the "Logging Admin" button in [`task-dashboard.component.html`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-dashboard/task-dashboard.component.html#L12) for non-admins.
- **[MODIFY] [`REACTInterface/src/app/interceptors/auth.interceptor.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/interceptors/auth.interceptor.ts)**:
  - Only attach `Authorization: Bearer <token>` to requests targeting the Orchestrator API (`localhost:8085` or `reactcloud-*.run.app`), never to external URLs or GCS signed upload URLs.
  - Handle `401 Unauthorized` / `403 Forbidden` responses gracefully.

### Phase 3: Endpoint Security & C-Binary Loopback Authentication
- **[MODIFY] [`REACTCLOUD/dbase/datum.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/dbase/datum.c#L27-L102)**:
  - Read `getenv("REACT_IPC_SECRET")` in `PostJSONToOrchestrator` and include header `X-React-Internal-Secret: <secret>\r\n` on all loopback HTTP requests to `127.0.0.1:8085`, then recompile `chemdb` (`make library chemdb`).
- **[MODIFY] [`REACTCLOUD/orchestrator/server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)**:
  - Protect all `/api/db/*` endpoints and `GET /api/submechanisms` with `authenticateApiOrInternalIpc`.
  - Enforce strict tenant isolation (`req.user.uid`) and System vs. Personal data write rules across all endpoints.
  - Fix path traversal / cross-tenant bugs in `GET /api/logs/content` and `DELETE /api/logs/job`.
  - Restrict CORS (`app.use(cors({ origin: allowedOrigins }))`) to `https://blurock-database.web.app`, `https://blurock-database.firebaseapp.com`, and `http://localhost:4200` (in dev).

### Phase 4: Additional Security Recommendations (Firestore/Storage Rules, Rate Limiting, Headers)
1. **Unified Firestore & Cloud Storage Security Rules** (via `firestore-rules-author` subagent):
   - Lock down `users/{uid}/**` in `firestore.rules` and `storage.rules` so clients can only access their own documents (`request.auth != null && request.auth.token.authorized == true && request.auth.uid == uid`), read `users/system/**` (`allow read: if request.auth.token.authorized == true; allow write: if request.auth.token.role == 'admin'`), and allow full read/write for `request.auth.token.role == 'admin'`.
2. **Java Backends (`DatasetBackgroundServices` & `backend-data-manager`)**:
   - In [`LoginController.java`](file:///Users/edwardblurock/git/WorkFlowProject/DatasetBackgroundServices/src/main/java/info/esblurock/background/services/controllers/LoginController.java#L146-L153), replace `email.equals("edward.blurock@gmail.com")` with reading `decodedToken.getClaims().get("role")` from Firebase Auth.
   - In [`backend-data-manager/SecurityConfig.java`](file:///Users/edwardblurock/git/WorkFlowProject/backend-data-manager/src/main/java/info/esblurock/datamanager/config/SecurityConfig.java#L34-L44), register the `FirebaseAuthFilter` that is currently defined but unused.
3. **HTTP Security Headers & Rate Limiting on Orchestrator**:
   - Add `helmet` headers and per-IP/per-user rate limiting on `/api/run-*` (which spawns C processes) and `/api/upload*` to prevent compute/storage abuse.
4. **Path Traversal Sanitization on File Uploads**:
   - Sanitize all `file.name` and `targetFilename` inputs with `path.basename()` in `/api/upload-data-files` and `resolveAndCacheInputFile` so a maliciously crafted filename (`../../...`) cannot write outside `/tmp/reactcloud/users/{uid}/`.

---

## 6. Open Design Decisions for Your Input

Before we begin executing the plan, please confirm your preferences on these three questions:

1. **New User Onboarding Policy ("All accounts should be authorized")**:
   - **Option A (Strict Admin Approval / Allowlist)**: Any user can sign in with Google/GitHub/Email, which creates their `users/{uid}` entry with `authorized: false` ("Pending Approval"), and an Administrator must toggle them to `authorized: true` in the Admin UI before they can run jobs or access data.
   - **Option B (Auto-Authorize Verified Accounts)**: Any user who authenticates through Firebase Auth (with a verified email) is automatically granted standard `role: 'researcher', authorized: true` for their personal workspace, while Admins can revoke/block accounts or promote Admins.
2. **Firebase Auth Providers to Enable in `REACTInterface`**:
   - Would you like **Google**, **GitHub**, **Microsoft**, and **Email/Password** all added to the `REACTInterface` login card? (Note: Any provider enabled in `firebase.json` / Firebase Console will immediately work).
3. **Scope of Implementation**:
   - Should we implement this first for **`REACTInterface` + `REACTCLOUD` + Firebase Rules** (the active stack), or also apply the role claim updates to the Java backends (`DatasetBackgroundServices` / `backend-data-manager`) in the same pass?
