**это продолжение [Basic setup](https://github.com/borzykin/wiki/wiki/Selenium-Basic-Setup)**  
  
Далее средствами рефакторинга IDEA выносим методы setUp() и tearDown() в родительский клас - BaseTest. Переносим BaseTest в scr/main/java и делаем его абстрактным. Клас с simpleTest() теперь наследует BaseTest
```Java
public class BasicTest extends BaseTest {
```
Создаем клас DriverFactory, который будет возвращать нам драйвер того браузера, который он получил в качестве аргумента конструктора 
```Java
public class DriverFactory {
    private final String browser;
    private WebDriver driver;

    public DriverFactory() {
        this.browser = System.getProperty("selenium.browser");
    }

    public WebDriver getDriver() {
        if (driver == null) {
            createDriver();
        }
        return driver;
    }

    private void createDriver() {
        switch (browser.toLowerCase()) {
            case "chrome":
                WebDriverManager.chromedriver().setup();
                driver = new ChromeDriver();
                break;
            case "headless-chrome":
                WebDriverManager.chromedriver().setup();
                final ChromeOptions chromeOptions = new ChromeOptions();
                chromeOptions.addArguments("--headless");
                chromeOptions.addArguments("--window-size=1920,1080");
                chromeOptions.addArguments("--disable-dev-shm-usage");
                chromeOptions.addArguments("--disable-gpu");
                chromeOptions.addArguments("--no-sandbox");
                driver = new ChromeDriver(chromeOptions);
                break;
            case "firefox":
                WebDriverManager.firefoxdriver().setup();
                driver = new FirefoxDriver();
                break;
            default:
                log.info(String.format("Do not know how to start: '%s', starting chrome.", browser));
                WebDriverManager.chromedriver().setup();
                driver = new ChromeDriver();
                break;
        }
    }
}
```
Модифицируем BaseTest, что бы он получал строку браузера от testng и запрашивал драйвер у DriverFactory используя эту строку
```Java
    @Parameters({"browser"})
    @BeforeMethod
    public void setUp(@Optional("firefox") String browser) {
        DriverFactory factory = new DriverFactory(browser);
        driver = factory.createDriver();
        wait = new WebDriverWait(driver, 10);
        driver.manage().window().maximize();
    }
```
В scr/test/resources создаем базовый testng.xml в котором прописываем наш тест, запускаем, проверяем что ничего не сломано
```xml
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="Default Test Suite" verbose="1" parallel="tests" thread-count="1">
    <test name="Basic Test">
        <parameter name="browser" value="firefox"/>
        <classes>
            <class name="BasicTest"/>
        </classes>
    </test>
</suite>
```
**Далее: [Page Object](https://github.com/borzykin/wiki/wiki/PageObjects)**