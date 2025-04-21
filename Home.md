# Welcome to the ModularNet Project Wiki!

This wiki provides documentation and insights into the **ModularNet architecture** as implemented in this project. The goal is to build a robust, maintainable, and testable .NET application.

## What is ModularNet?

ModularNet is a **layered, modular architecture** emphasising a strong **separation of concerns**. It achieves this by leveraging:

1.  **Distinct Layers:** Each layer (Domain, Application, Business Logic, Infrastructure, Shared) has specific, well-defined responsibilities.
2.  **Interface-Based Communication:** Interactions between key layers (Application <-> Business Logic, Business Logic <-> Infrastructure) happen strictly through interfaces.
3.  **Dependency Injection (DI):** DI is used extensively to provide implementations of interfaces, decoupling layers from concrete classes in other layers.

The core idea is to isolate the application's business logic from UI/API concerns and external infrastructure details (databases, caches, external APIs). This makes the system more adaptable and easier to manage.