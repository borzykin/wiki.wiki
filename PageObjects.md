**Это продолжение [BaseTest and DriverFactory](https://github.com/borzykin/wiki/wiki/BaseTest-and-DriverFactory)**  
  
Создаем клас BasePage который будут наследовать все наши страницы. В src/main/java создаем пакет pages, а в нем класс BasePage. В первую очередь клас должен иметь драйвер, который он получит при создании объекта.
```Java
public abstract class BasePage {
    protected WebDriver driver;
    protected WebDriverWait wait;

    public BasePage(WebDriver driver) {
        this.driver = driver;
        this.wait = new WebDriverWait(driver, 10);
    }
}
```
Т.к WebDriverWait мы присваиваем так же в этом классе, такой же код в BaseTest нам больше не нужен  
Далее добавляем методы, для работы с элементами страницы, самые базовые:
```Java
    protected WebElement getWebElement(By locator) {
        waitForVisibilityOfElement(locator);
        return driver.findElement(locator);
    }

    protected List<WebElement> getWebElements(By locator) {
        waitForVisibilityOfElement(locator);
        return driver.findElements(locator);
    }

    protected void clickElement(By locator) {
        waitForElementToBeClickable(locator);
        getWebElement(locator).click();
    }

    protected void typeTextToField(By locator, String text) {
        waitForVisibilityOfElement(locator);
        getWebElement(locator).sendKeys(text);
    }

    protected void waitForVisibilityOfElement(By locator) {
        wait.until(ExpectedConditions.visibilityOfElementLocated(locator));
    }

    protected void waitForElementToBeClickable(By locator) {
        wait.until(ExpectedConditions.elementToBeClickable(locator));
    }

    protected void scrollIntoView(By locator) {
        ((JavascriptExecutor) driver).executeScript("arguments[0].scrollIntoView(true);", driver.findElement(locator));
    }
```
После этого можно приступать к описанию страниц сайта, для нашего базового теста их две. Для каждой страницы нужно создать конструктор который совпадает с родителем, элементы страницы и методы для взаимодействия с ними:
```Java
public class WelcomePage extends BasePage {
    public WelcomePage(WebDriver driver) {
        super(driver);
    }

    private String url = "https://the-internet.herokuapp.com/";
    private By abTestingLink = By.linkText("A/B Testing");

    public void openPage() {
        openURL(url);
    }

    public ABTestPage clickABTestLink() {
        clickElement(abTestingLink);
        return new ABTestPage(driver);
    }
}
```
Метод после выполнения которого открывается новая страница на сайте должен возвращать эту страницу
```Java
public class ABTestPage extends BasePage {
    public ABTestPage(WebDriver driver) {
        super(driver);
    }

    private By pageNameText = By.xpath("//div[@class='example']/h3");

    public String getPageNameText() {
        return getWebElement(pageNameText).getText();
    }
}
```
Переделываем наш базовый тест с использованием page objects. Важно заметить, что все ассерты делаются в тестах, а не в объектах страниц
```Java
    @Test
    public void simpleTest() {
        WelcomePage welcomePage = new WelcomePage(driver);
        welcomePage.openPage();
        ABTestPage abTestPage = welcomePage.clickABTestLink();
        String page = abTestPage.getPageNameText();
        Assert.assertTrue(page.matches("(No A/B Test)|(A/B Test Control)"));
    }
```