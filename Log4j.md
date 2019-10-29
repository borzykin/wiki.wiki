Для подключения Log4j с офф. сайта https://logging.apache.org/log4j копируем зависимости в наш проект:
```xml
<dependencies>
  <dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
    <version>2.12.1</version>
  </dependency>
  <dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>2.12.1</version>
  </dependency>
</dependencies>
```
Теперь, для того, что бы использовать логгер, нужно добавить код в BaseTest:
```java
    protected Logger log;
```
А так же модифицировать метод setUp(), который на вход будет получать не только браузер, но и `ITestContext ctx`
```java
        String testName = ctx.getCurrentXmlTest().getName();
        log = LogManager.getLogger(testName);
```
Далее, в драйверфекторы мы теперь тоже передаем лог
```Java
DriverFactory factory = new DriverFactory(browser, log);
```
Так же модифицируем класс 
```java
public class DriverFactory {
    private String browser;
    private ThreadLocal<WebDriver> driver = new ThreadLocal<>();
    private Logger log;

    public DriverFactory(String browser, Logger log) {
        this.browser = browser.toLowerCase().trim();
        this.log = log;
    }
```