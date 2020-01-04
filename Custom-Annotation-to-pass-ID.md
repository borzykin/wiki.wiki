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