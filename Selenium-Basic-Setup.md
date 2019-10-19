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
            <scope>test</scope>
        </dependency>
    </dependencies>
```
Далее создаем новый class для первого теста. В этом классе описываем методы setUp(), tearDown() и simpleTest(), а так же переменную driver
```Java
public class BasicTest {
    private WebDriver driver;

    @BeforeMethod
    public void setUp() {
    }

    @AfterMethod
    public void tearDown() {
    }

    @Test
    public void simpleTest() {
    }
}
```
В метод 
