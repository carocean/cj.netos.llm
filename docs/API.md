# Java API

**Version:** 0.1.0.

Register an implementation of `ModelProvider` under a host-controlled ID. The router
copies the registration map and sends the model, instruction, and input to exactly
one provider. A request with an unknown provider is rejected. A provider failure is
reported as a generic I/O error, without including the provider's original payload.

```java
import cj.studio.ecm.llm.ModelProvider;
import cj.studio.ecm.llm.ModelRouter;
import java.util.Collections;

public final class Demo {
    public static void main(String[] args) throws Exception {
        ModelProvider local = (model, instruction, input) -> "Hello, " + input;
        ModelRouter router = new ModelRouter(Collections.singletonMap("local", local));
        System.out.println(router.complete("local", "fixture", "Say hello", "ECM"));
    }
}
```

The example prints `Hello, ECM` and never makes a network request. For hosted adapters,
see [provider configuration](PROVIDERS.md). The standalone artifact coordinates are
`cj.netos:cj.netos.llm:0.1.0`. To stage it locally without a package-registry upload:

```bash
gradle --no-daemon -PsuiteRepo=/absolute/path/to/suite-maven publish
```
