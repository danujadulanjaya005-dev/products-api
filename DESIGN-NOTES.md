# Design Notes — Tutorial 7

**(a) Modularity:** I applied the Dependency Inversion Principle by making `ProductService.java` depend on the `ProductRepository` interface (in `repository/ProductRepository.java`) instead of a concrete class, so storage now lives only in `InMemoryProductRepository.java` and the service holds no collection field.

**(b) Testability:** Because `ProductService` and `ProductController` now receive their dependencies through constructors instead of `@Autowired` fields, a test can create them with `new ProductService(fakeRepository)` and pass in a fake or Mockito mock, which was impossible in Lecture 6 when Spring set a private field by reflection.

**(c) The swap test:** Moving to a database would only need a new class such as `JdbcProductRepository` that implements `ProductRepository` (marked `@Primary`, or replacing `InMemoryProductRepository`), while `ProductService.java` and `ProductController.java` would change by zero lines because they only know the interface.
