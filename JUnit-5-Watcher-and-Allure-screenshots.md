```java
@Log4j2
public class ExecutionWatcher implements TestWatcher {
    @Override
    public void testAborted(ExtensionContext extensionContext, Throwable throwable) {
        // do something
    }

    @Override
    public void testDisabled(ExtensionContext extensionContext, Optional<String> optional) {
        // do something
    }

    @SneakyThrows
    @Override
    public void testFailed(ExtensionContext extensionContext, Throwable throwable) {
        byte[] screenshot = ((TakesScreenshot) DriverFactory.getDriver()).getScreenshotAs(OutputType.BYTES);
        Allure.addAttachment("screenshot", new ByteArrayInputStream(screenshot));
    }

    @Override
    public void testSuccessful(ExtensionContext extensionContext) {
        // do something
    }
}
```
add to test class:
```
@ExtendWith(ExecutionWatcher.class)
```