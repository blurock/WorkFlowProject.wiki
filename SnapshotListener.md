# SnapshotListener

```
CollectionReference tasks = firestore.collection("molecule-tasks");
        tasks.whereEqualTo("status", "pending")
             .addSnapshotListener((snapshots, e) -> {
}
```
## 1. The Initial Run
Right when the backend starts up and calls 

****startListening(), Firestore sends it a "Snapshot" of all currently existing documents that match status: 'pending'.

If you have 5 unprocessed tasks from yesterday, they will all be processed immediately.

## 2. The Future Watching

Once the initial run is done, the listener stays open. Firestore keeps a persistent "push" connection (using GRPC/WebSockets) to your backend:

* **New Documents**: Whenever a user in the Angular app clicks "Submit" and a new document is created with status: 'pending', Firestore instantly pushes that new document to your listener.
* **Modified Documents**: If an existing document (which was not pending) is changed to status: 'pending', it will also fall into the query, and the listener will fire.

## 3. Automatic Updates
You don't have to poll the database or ask "Is there anything new?" every few seconds. Your code just sits and waits (idle) until Firestore says, "Hey, I just got a new pending task! Here it is."

## 🧱 Critical Tip: Avoiding Loops

Because the listener fires on any change to the query result, you have to be careful when you update the document:

* Backend detects task with status: 'pending'.
* Backend updates task to status: 'processing'.
* Because the status is no longer 'pending', the task automatically drops out of that specific query, and your listener won't try to process it a second time.