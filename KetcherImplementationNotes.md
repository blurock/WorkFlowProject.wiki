# Ketcher Implementation Notes

The documentation page is [here](https://blurock-documentation.web.app/pages/ketcher-integration.html)

## Further Notes

### How the "Subscription" and "Monitoring" Work

You asked for an explanation of how onSnapshot(doc(this.firestore, 'molecule-tasks', docRef.id), (snapshot) => { ... }) works. Here is the breakdown:

1. _The "Observer" Pattern_
onSnapshot is an Observer. Unlike a standard getDoc() (which only asks for the data once), onSnapshot creates a persistent realtime stream (using a Web Socket) between the browser and Firestore.

* **Initial Run**: As soon as you call it, it fires immediately with the current state of the document (at this point, the status is likely still pending).
* **Live Updates**: If any other process (like the Java backend) changes that document in the database, Firestore pushes that new data to the Angular app instantly. The callback function fires again with the new values.
* **Result Capture**: Inside the loop, we check if (data.status === 'complete'). Once the backend writes that status, the browser detects it, updates your state, and displays the "Task complete!" message.
2. _How the Backend Knows Where to Look_
The backend doesn't need to know the specific ID Zi2yVY... beforehand. Instead of looking at a single document, it monitors the entire collection with a Filtered Query:
```
java
// Logic inside MoleculeTaskListenerService.java
firestore.collection("molecule-tasks")
    .whereEqualTo("status", "pending")   // Filter: only show me new tasks
    .addSnapshotListener((snapshots, e) -> {
        // This fires whenever a NEW document matching the filter is added
        for (DocumentSnapshot doc : snapshots.getDocuments()) {
            processTask(doc); 
        }
    });
```

This is a Dispatcher pattern. Any time any user adds a new task to molecule-tasks, the backend's "ear" picks it up automatically because the status matches.

## Frontend listener
```
// Add an error handler to onSnapshot to see if it's failing
this.unsubscribeTask = onSnapshot(
  doc(this.firestore, 'molecule-tasks', docRef.id), 
  (snapshot) => {
    const data = snapshot.data() as MoleculeTask | undefined;
    console.log('Received Firestore snapshot:', data); // DEBUG LOG
    
    if (!data) {
      console.warn('Document data is empty or not found yet');
      return;
    }

    this.taskStatus = data.status;
    if (data.status === 'complete') {
      this.taskResult = data.result ?? null;
      this.isSubmittingTask = false;
      this.snackBar.open('Task complete!', 'Close', { duration: 3000 });
    } else if (data.status === 'error') {
      this.taskError = data.error ?? 'Unknown error';
      this.isSubmittingTask = false;
      this.snackBar.open('Task failed: ' + this.taskError, 'Close', { duration: 5000 });
    }
    this.cdr.markForCheck();
  },
  (error) => {
    console.error('Firestore snapshot listener failed:', error); // DEBUG LOG
    this.snackBar.open('Listener error: ' + error.message, 'Close', { duration: 5000 });
  }
);

```

## Backend Listener

```
    @PostConstruct
    public void startListening() {
        System.out.println("Starting Firestore listener for molecule-tasks...");

        // Query for documents with status 'pending'
        CollectionReference tasks = firestore.collection("molecule-tasks");
        tasks.whereEqualTo("status", "pending")
             .addSnapshotListener((snapshots, e) -> {
                 if (e != null) {
                     System.err.println("Listen failed: " + e);
                     return;
                 }

                 if (snapshots != null && !snapshots.isEmpty()) {
                     for (DocumentSnapshot doc : snapshots.getDocuments()) {
                         processTask(doc);
                     }
                 }
             });
    }

```
