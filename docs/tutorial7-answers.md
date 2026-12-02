# Tutorial 7 — Written Answers

## Activity 0 — Who builds this object?

| # | Class or line | Bean? | Who creates it — and when? |
|---|---|---|---|
| 1 | `@RestController class ProductController` | Yes | The container, at startup. `@RestController` is a stereotype and the class is in `com.example.shop.controller`, below the `@SpringBootApplication` package. |
| 2 | `@Service class ProductService` | Yes | The container, at startup (before the controller, because the controller needs it). |
| 3 | `class ProductService` (annotation deleted) | No | Fails Question 1 — not annotated, so the scan ignores it. (The controller then fails at startup with "required a bean … could not be found".) |
| 4 | `new ArrayList<>()` inside ProductService | No | Created by ProductService itself with `new`. It is the storage, and it is the `new` we remove today — moving it behind `ProductRepository`. |
| 5 | `@Component class SlugGenerator` | Yes | The container, at startup — it is in `com.example.shop.util`, inside the scan tree. |
| 6 | `@Component class PdfExporter` | No | Fails Question 2 — `com.thirdparty.tools` is outside `com.example.shop`, so the scan never sees it. |
| 7 | `new Product(1L, "Mug", 8.50)` | No | Created by our code with `new`. This is fine: Product is a domain/data object, not a collaborator, so it should never be a bean. |
| 8 | `@Repository class InMemoryProductRepository` | Yes | The container, at startup (before ProductService, which depends on it). |

**Rows 4 vs 7:** `new ArrayList<>()` is a problem because the service is building its own storage dependency (it cannot be swapped or faked); `new Product(...)` is fine because a Product is data, not a service the class depends on.

**Discussion (row 6):** If something asked for `PdfExporter` in its constructor, the app would fail **at startup** with "Parameter 0 of constructor … required a bean of type 'PdfExporter' that could not be found" — not on the first request.

## Activity 1

- **Task 5 — what improved if output is identical?** The field is now `final` (never null, never reassigned), the constructor lists every dependency, and the controller can be created in a unit test with `new ProductController(fakeService)`.
- **Task 6 — error message:** `Parameter 0 of constructor in uk.ac.westminster.products_api.ProductController required a bean of type 'uk.ac.westminster.products_api.ProductService' that could not be found.` Failing at startup is better because the bug is found immediately by the developer, before any user sends a request, instead of crashing in production later.

## Activity 2

- **Task 9 — error:** `Modifier 'private' not allowed here`. An interface cannot hold instance state because every field in an interface is implicitly `public static final` — it is a contract describing behaviour, not an object that stores data.

## Activity 4

- **Task 17 — why the interface version is better:** If the storage changes (e.g. to a database), I only write a new class implementing `ProductRepository` and `ProductService` does not change at all, whereas depending on `InMemoryProductRepository` would force me to edit the service.

## Activity 5

- **Task 19:** The new product is still there on every GET, which shows there is only one `InMemoryProductRepository` instance — Spring beans are singletons, one instance shared by everything.
- **Task 20 — error:** `Parameter 0 of constructor in ...ProductService required a single bean, but 2 were found: inMemoryProductRepository, jdbcProductRepository`. Fix (a) `@Primary` on InMemoryProductRepository; fix (b) delete JdbcProductRepository.
- **Discussion:** Zero lines of ProductService would change, because it depends only on the `ProductRepository` interface, never on a concrete class.
