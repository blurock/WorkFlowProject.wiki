# @Autowired

This is like saying: "Hey Spring, I need a specific object. Please find it and plug it in here."

The Problem: In traditional Java, you would have to manually create the 

Firestore
 object using new Firestore(...) every time you needed it. This is hard to manage if many different classes all need the same database connection.
The Solution: Spring manages a large pool of objects for you. When it sees @Autowired private Firestore firestore;, it:
Looks into its pool to find an object of type 

Firestore
 (which you defined in your 

FirebaseConfig.java
).
Automatically "wires" (plugs) that instance into your field.
Benefit: Your class doesn't have to worry about how to set up the database; it just assumes the database will be ready to use.
