Problem:
> public class ExampleService {
>     public String strangeMethod() {
>         privateMethod();
>         return "Done!";
>     }

>     private String privateMethod() {
>         throw new UnsupportedOperationException();
>     }
> }
> My test method:

> @Test
> public void strangeMethodTest() throws Exception {
>     ExampleService exampleService = PowerMockito.spy(new ExampleService());
>     PowerMockito.when(exampleService, "privateMethod").thenReturn("");
>     exampleService.strangeMethod();
> }
> As a result of the test I'm getting UnsupportedOperationException. This means, that privateMethod() is called.

Explain:

When you use PowerMockito.spy(new ExampleService()); all method calls at first will be delegated to instance of real class. What's why you get UnsupportedOperationException at line:

PowerMockito.when(exampleService, "privateMethod").thenReturn("");

If you want to avoid calling real method, then use PowerMockito.mock( ExampleService.class); and doCallRealMethod/thenCallRealMethod for method which shouldn't be mocked.

This example is show that private method is mocked: