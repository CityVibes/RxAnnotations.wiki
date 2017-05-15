In order to produce Observables and Singles class has to be annotated as @RxClass.
```
@Singleton
@RxClass
public class Api {
}
```
will generate:
```
public class RxApi extends Api {
  private static RxApi instance = new RxApi();

  private RxApi() {
    super();
  }

  public static RxApi getInstance() {
    return instance;
  }
}
```

`@Singleton` Creates, singleton of annotated class.