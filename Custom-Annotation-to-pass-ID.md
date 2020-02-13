The first step toward creating a custom annotation is to declare it using the @interface keyword:
```Java
public @interface TestParameters {
}
```
The next step is to add meta-annotations to specify the scope and the target of our custom annotation:
```Java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface TestParameters {
    String testRailId() default "";
}
```
Then within your test put the test / case ID (without the preceding T or C, as the testrail API doesn't accept them):
```Java
@Test(priority = 0, description = "Some description")
@TestParameters(testRailId= {"1234"})
public void My_Test(){
   //do something
}
```
Then in the listener:
```Java
String testID;
IClass obj = result.getTestClass();
Class<?> newobj = obj.getRealClass();
Method testMethod = null;
try {
    testMethod = newobj.getMethod(result.getMethod().getMethodName());
    } catch (NoSuchMethodException e) {
    e.printStackTrace();
    }
if (testMethod.isAnnotationPresent(TestParameters.class)) {
    TestParameters useAsTestName = testMethod.getAnnotation(TestParameters.class);
    // Get the TestCase ID for Test Rail
    testID = (useAsTestName.testRailId());
    // Do something with the testID
}
```
Another way to pass ID is via ITestContext parameter at the test method, and set a value at the context
```Java
@Test()
public void sample(ITestContext context){
context.setAttribute("testId", 11111);
//Your test
assertEquals(true, true);
}
```
At the on success or fail method, get context from result
```Java
@Override
public void onTestSuccess(ITestResult result){
ITestContext context = result.getTestContext();
System.out.prinln(context.getAttribute("testId")); // you can get the attribute!
}
```

Look into:  
`String testNumber = result.getMethod().getConstructorOrMethod().getMethod().getAnnotation(Test.class).description().split(" ", 2)[0];`