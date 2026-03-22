That's a great question! Here's how the `sessionId` works in the context of Angular and browser tabs:

### 1. Does a new SessionService get initiated at every tab?
**Yes.** Each browser tab is its own isolated world. When you open a new tab, the browser loads a completely fresh copy of your Angular application from scratch. This means:
*   A new instance of [SessionService](cci:2://file:///Users/edwardblurock/git/WorkFlowProject/manager-frontend/src/app/services/session.service.ts:5:0-73:1) is created.
*   `crypto.randomUUID()` is executed immediately when that class is initialized.
*   Therefore, **every tab will have its own unique `sessionId`.**

### 2. When does the `sessionId` get set?
It gets set **at the moment the application starts** in that specific browser window or tab. 

*   **Refresh**: If you hit "Refresh" in your browser, the application is destroyed and rebuilt. A **new** `sessionId` will be generated.
*   **Navigation**: If you stay within the same tab and click different links to navigate between pages in your app, the [SessionService](cci:2://file:///Users/edwardblurock/git/WorkFlowProject/manager-frontend/src/app/services/session.service.ts:5:0-73:1) (which is a **Singleton** in Angular) stays alive. In this case, the `sessionId` **stays the same** until the page is closed or reloaded.

### Summary Table:

| Action | `sessionId` status |
| :--- | :--- |
| **Open new tab** | Unique ID for that tab |
| **Refresh page** | New ID generated |
| **Navigate in-app** | Same ID (persists) |
| **Close browser** | ID is gone |

### Why is it designed this way?
This is actually a safety feature for your workflow. By giving each tab a unique ID, you can safely have **multiple molecule editors** open at the same time in different tabs without their Firestore tasks "bleeding" into each other. Each tab manages its own isolated "session" of tasks under its own unique ID in the `workflows/[uid]/sessions/[sessionId]` path!