# Wrote QN2-Exceptions/README.md
# QN2-Exceptions

Demonstrates Java exception handling mechanics: try-catch-finally execution order, custom checked exceptions, and try-with-resources.

## Structure

```
src/main/java/com/exceptions/
├── ExceptionDemo.java              // mystery() and risky() — trace output
├── InsufficientFundsException.java // Custom checked exception
├── PaymentSystem.java              // withdraw() that throws the custom exception
├── TryWithResourcesDemo.java       // Leaky file handle → try-with-resources fix
└── Main.java                       // Runs all demos
```

## How to Run

```bash
mvn compile
java -cp target/classes com.exceptions.Main
```

## Key Concepts Covered

- **Part (a):** `mystery()` — finally's return overrides try's return (output: A, C, 3)
- **Part (b):** `risky(0)` vs `risky(2)` — exception path vs normal path with finally
- **Part (c):** `InsufficientFundsException extends Exception` (checked) — must declare or catch
- **Part (d):** Try-with-resources — auto-closes `BufferedReader` even on exception

## Checked vs Unchecked

| Checked Exception | Unchecked Exception |
|---|---|
| Extends `Exception` | Extends `RuntimeException` |
| Must declare `throws` | No declaration needed |
| Must catch or propagate | May propagate unchecked |
| e.g. `IOException` | e.g. `NullPointerException` |

## GitHub

Repository: `QN2-Exceptions`
