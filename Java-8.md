The Architect's View: Why Java 8?

In the past (Java 7 and below), we used "Anonymous Inner Classes." This was heavy on memory (created a new .class file) and hard to read.
Java 8 introduced Lambdas, which allow us to pass behavior as a parameter.


Concept | Definition | Real-World Example (from your Supply Chain context) | Memory Trick (Mnemonic)
-- | -- | -- | --
Encapsulation | Hiding internal state and requiring all interaction through methods. | A Product class with private price and public getPrice() that applies a discount logic. | "Capsule" (Like a medicine pill, the ingredients are hidden inside a shell).
Inheritance | A mechanism where one class acquires the properties of another. | A generic Order class being extended by SupplierOrder or CustomerOrder. | "Family Tree" (You get your traits from your parents).
Polymorphism | One interface, multiple implementations (Overloading/Overriding). | A save() method that works differently for MySQL and Couchbase. | "Morph" (Power Rangers morphing into different forms but remaining the same person).
Abstraction | Hiding complex implementation details and showing only functionality. | Using an Interface for an API Gateway without caring if the backend is Spring Boot or Node.js. | "Remote Control" (You press 'Power', but don't know the circuit logic inside the TV).

