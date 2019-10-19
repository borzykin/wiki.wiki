Что бы создать базовый тест на Appium нужно опеределить переменную драйвера и `DesiredCapabilities`
```Java
    private AndroidDriver driver;

    @Before
    public void setUp() throws MalformedURLException {
        DesiredCapabilities caps = new DesiredCapabilities();
        caps.setCapability("platformName", "Android");
        caps.setCapability("deviceName", "AEJ7N18911003704");
        caps.setCapability("appPackage", "app package");
        caps.setCapability("appActivity", "app activity");
        driver = new AndroidDriver(new URL("http://0.0.0.0:4723/wd/hub/"), caps);
        driver.manage().timeouts().implicitlyWait(5, TimeUnit.SECONDS);
        driver.rotate(ScreenOrientation.PORTRAIT);
    }
```
После каждого теста выполняем код
```Java
    @After
    public void tearDown() { 
        driver.quit();
    }
```
Сам простой тест - открыть меню навигации и нажать на переданный текст
```Java
    @Test
    public void doSomethingTest() {
        // open navigation menu and scroll to desired screen
        driver.findElementByXPath("//android.widget.ImageButton[@content-desc=\"Open navigation drawer\"]").click();
        scrollAndClick("sometext");
    }
```
Вспомагательный метод scrollAndClick
```Java
    private void scrollAndClick(String visibleText) {
        driver.findElementByAndroidUIAutomator("new UiScrollable(new UiSelector().scrollable(true).instance(0))" +
                ".scrollIntoView(new UiSelector().textContains(\""+visibleText+"\").instance(0))").click();
    }
```