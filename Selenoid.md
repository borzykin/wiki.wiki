1. Download selenoid CM and run selenoid + selenoid UI on AWS EC2:  
https://aerokube.com/selenoid/latest/
2. Open ports 4444 and 8080 (AWS security group inbound rules)
3. Configure driver provider in framework to run tests against selenoid:
```Java
public class SelenoidDriverProvider implements WebDriverProvider {
    @SneakyThrows
    @Nonnull
    @Override
    public WebDriver createDriver(@Nonnull DesiredCapabilities desiredCapabilities) {
        DesiredCapabilities capabilities = new DesiredCapabilities();
        capabilities.setCapability("browserName", "chrome");
        capabilities.setCapability("browserVersion", "97.0");
        capabilities.setCapability("selenoid:options", Map.<String, Object>of(
                "enableVNC", true,
                "enableVideo", false
        ));
        return new RemoteWebDriver(
                URI.create("http://3.70.237.45:4444/wd/hub/").toURL(),
                capabilities
        );
    }
}
```
and configuration for driver factory:
```
Configuration.browser = SelenoidDriverProvider.class.getName();
```

4. Start tests with run params:  
`mvn clean test -Dbrowser=selenoid -Denv=dev -Dremote=true`