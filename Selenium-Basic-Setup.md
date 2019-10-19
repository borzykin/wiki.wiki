Для начала создаем новый проект и добавляем зависимости в `pom.xml`
```xml
    <dependencies>
        <dependency>
            <groupId>org.seleniumhq.selenium</groupId>
            <artifactId>selenium-java</artifactId>
            <version>3.141.59</version>
        </dependency>
        <dependency>
            <groupId>org.testng</groupId>
            <artifactId>testng</artifactId>
            <version>7.0.0</version>
        </dependency>
    </dependencies>
```
Далее создаем новый class для первого теста. В этом классе описываем методы setUp() и tearDown(), а так же переменные driver и wait. В методе setUp() прописываем путь к файлу `geckodriver` и инициализируем драйвер. В методе tearDown() закрываем драйвер
```Java
public class BasicTest {
    private WebDriver driver;
    private WebDriverWait wait;

    @BeforeMethod
    public void setUp() {
       System.setProperty("webdriver.gecko.driver", "src/main/resources/geckodriver.exe");
       driver = new FirefoxDriver();
       wait = new WebDriverWait(driver, 10);
       driver.manage().window().maximize();
    }

    @AfterMethod
    public void tearDown() {
        driver.quit();
    }
}
```

Добавляем метод простого теста нашего сайта и убеждаемся в работоспособности
```Java
    @Test
    public void simpleTest() {
        driver.get("https://the-internet.herokuapp.com/");
        WebElement link = driver.findElement(By.linkText("A/B Testing"));
        wait.until(ExpectedConditions.elementToBeClickable(link)).click();
        String pageHeader = 
            driver.findElement(By.xpath("//div[@class='example']/h3")).getText();
        Assert.assertFalse(pageHeader.isEmpty());
    }
```
Далее средствами рефакторинга IDEA выносим методы setUp() и tearDown() в родительский клас - BaseTest. Переносим BaseTest в scr/main/java и делаем его абстрактным. Клас с simpleTest() теперь наследует BaseTest
```Java
public class BasicTest extends BaseTest {
```
Создаем класс DriverFactory, который будет возвращать нам драйвер того браузера, который он получил в качестве аргумента
```Java
public class DriverFactory {
    private String browser;
    private ThreadLocal<WebDriver> driver = new ThreadLocal<>();

    public DriverFactory(String browser) {
        this.browser = browser.toLowerCase();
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