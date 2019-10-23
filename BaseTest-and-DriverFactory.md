**это продолжение [Basic setup](https://github.com/borzykin/wiki/wiki/Selenium-Basic-Setup)**  
  
Далее средствами рефакторинга IDEA выносим методы setUp() и tearDown() в родительский клас - BaseTest. Переносим BaseTest в scr/main/java и делаем его абстрактным. Клас с simpleTest() теперь наследует BaseTest
```Java
public class BasicTest extends BaseTest {
```
Создаем клас DriverFactory, который будет возвращать нам драйвер того браузера, который он получил в качестве аргумента конструктора 
```Java
public class DriverFactory {
    private String browser;
    private ThreadLocal<WebDriver> driver = new ThreadLocal<>();

    public DriverFactory(String browser) {
        this.browser = browser.toLowerCase().trim();
    }

    public WebDriver createDriver() {
        switch (browser) {
            case "chrome":
                System.setProperty("webdriver.chrome.driver", "src/main/resources/chromedriver.exe");
                driver.set(new ChromeDriver());
                break;
            case "firefox":
                System.setProperty("webdriver.gecko.driver", "src/main/resources/geckodriver.exe");
                driver.set(new FirefoxDriver());
                break;
            default:
                System.out.println("Do not know how to start: " + browser + ", starting chrome.");
                System.setProperty("webdriver.chrome.driver", "src/main/resources/chromedriver.exe");
                driver.set(new ChromeDriver());
                break;
        }
        return driver.get();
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