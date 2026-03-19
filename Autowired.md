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

## 1. Is @Autowired connected to a Bean?

Yes. In fact, _@Autowired_ ONLY works if there is a matching Bean found in the Spring Context.

When you added this to your 

```
@Bean
public Firestore getFirestore() {
    return FirestoreClient.getFirestore();
}

```
You were telling Spring: "I am creating a Bean of type 

Firestore
. Please take this object and put it in your registry."

Later, when you used @Autowired in your MoleculeTaskListenerService:
```
@Autowired
private Firestore firestore;
```

Spring says: "Oh, this class needs a Firestore object! Let me look in my registry... Ah, here's one I grabbed from 

FirebaseConfig
! I'll plug it in."

## 2. Is a Bean "global"?

In a sense, yes.

By default, Spring Beans are Singletons. This means:

Spring creates exactly one instance of that object.
Every time you use @Autowired for that type across different classes in your project, Spring gives you the same shared instance.
### Why this is beneficial:
* Memory Efficiency: Instead of opening 50 separate connections to the database, every service in your app shares the same Firestore connection.
* Consistency: Because it’s the same "global" object, all your services are looking at the exact same database configuration and state.
🧱 ### The Lifecycle Connection
Think of it this way:

* **@Configuration**: The "Blueprint" (your FirebaseConfig).
* **@Bean**: The "Factory" that manufactures the specific tool (the Firestore object).
* **Spring Context**: The "Warehouse" where all the manufactured tools are stored.
* **@Autowired**: The "Request" to pull the tool out of the warehouse and deliver it to your service.
So yes, a Bean is a shared "global" object managed for you by the Spring warehouse.
Benefit: Your class doesn't have to worry about how to set up the database; it just assumes the database will be ready to use.
