Подключаем депенденси. 
```xml
        <dependency>
            <groupId>com.google.inject</groupId>
            <artifactId>guice</artifactId>
            <version>${guice.version}</version>
        </dependency>
```
Допустим нам нужен объект HomePage  
Для этого добавляем аннотацию @Inject к конструктору этого класса  
Аннотация @Inject в данном случае говорит фрейморку, что для создания экземпляра HomePage нужно использовать помеченный этой аннотацией конструктор, а также во время создания предоставить конструктору все входные параметры
```java
    @Inject
    public HomePage(final WebDriver driver) {
        super(driver);
    }
```
И в классе, где мы будет использовать этот объект пишем  
```java
    @Inject
    private HomePage homePage;
```
Если в вашем классе нет конструктора, аннотированного @ Inject, Guice будет использовать публичный конструктор без аргументов, если он существует  
  
Так как конструктору HomePage нужен WebDriver, нам необходимо подсказать Guice где его брать.  
Для этого создадим класс модулей который наследуется от AbstractModule
```java
public class CoreModule extends AbstractModule {
    @Override
    protected void configure() {
    }

    @Provides @Singleton
    public WebDriver getDriver(final DriverFactory driverFactory) {
        return driverFactory.getDriver();
    }
}
```
С помощью аннотации @Provides можем описать код для создания объекта. Таким образом когда в коде какой-то класс будет требовать WebDriver в качестве аргумента конструктора - он получит его из этого метода.  
`DriverFactory driverFactory` же сюда передается блягодаря аннотации @Inject по аналогии с первым примером.  
```java
    @Inject
    public DriverFactory() {
        this.browser = System.getProperty("selenium.browser");
    }
```
Аннотация @Singleton здесь для того, что бы при создании новых объектов не создавался новый инстанс WebDriver (и соответственно новое окно браузера), а передавалась ссылка на уже существующий WebDriver  
  
Важно не забыть инициализировать все это где-нибудь например в хуках  
```java
    @BeforeAll
    public void setUp() {
        injectModules();
        driver.manage().window().maximize();
    }

    private void injectModules() {
        Guice.createInjector(
                new CoreModule()
        ).injectMembers(this);
    }
```
Если же нам нужен статический класс, например генератор фейковых данных 
```java
    @Inject
    protected Fairy fairy;
```
В классе модуля мы можем забиндить этот класс к методу его инициализации
```java
public class CoreModule extends AbstractModule {
    @Override
    protected void configure() {
        bind(Fairy.class).toInstance(Fairy.create());
```
## Аннотации.  

Создаем аннотацию с помощью которой будем выбирать что инжектить.  
Допустим у нас есть RestService класс для работы апи, который при создании принимает в себя URL.  
```java
public class RestService {
    private final RequestSpecification requestSpec;

    public RestService(final String url) {
        requestSpec = new RequestSpecBuilder()
                .setBaseUri(url)
                .setContentType(ContentType.JSON)
                .build();
    }
}
```

Что бы подменять эту URL при внедрении зависимости - создадим аннотацию
```java
@Documented
@Target({FIELD, PARAMETER, METHOD})
@Retention(RUNTIME)
@BindingAnnotation
public @interface Stage {
}
```
В классе модуля создадим метод, который будет возвращать нам нужный объект по примеру как для вебдрайвера
```Java
    private RestService restService(String environmentUrl) {
        return new RestService(environmentUrl);
    }
```
В это же классе добавим два binding'a - какой сервис возвращать в зависимости от аннотации
```Java
bind(RestService.class).annotatedWith(Stage.class).toInstance(restService(STAGE_URL));
bind(RestService.class).toInstance(restService(DEV_URL));
```
Таким образом, что бы получить данные со Stage - мы инжектим сервис в класс тестами вот так:
```java
    @Inject @Stage
    private RestService restService;
```
А если нам нужен дефолтный (DEV) сервис, то просто убираем @Stage
```java
    @Inject
    private RestService restService;
```