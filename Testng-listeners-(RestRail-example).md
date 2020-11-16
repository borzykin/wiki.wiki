Для начала нужно скачать TestRail API binding for Java и закинуть оба файлы в проект:
```Java
APIClient.java
APIException.java
```
И добавить в депенденси 
```XML
        <dependency>
            <groupId>com.googlecode.json-simple</groupId>
            <artifactId>json-simple</artifactId>
            <version>1.1</version>
        </dependency>
```
После этого нужно инстанциировать соединение с API (при условии что API включен в админке тестрейла). Для удобства можно 
то сделать в методе с аннотацией @BeforeSuite
```Java
        APIClient client = new APIClient("https://qadc.testrail.io/");
        client.setUser("username@example.com");
        client.setPassword("51yM8BugWaxm2oVW2T9yyO");
```
Теперь же можно делать GET и POST запросы к API тестрейла. Пример запроса для создания suite в первый проект:
```Java
        Map<String, Serializable> data = new HashMap<>();
        data.put("name", "Suite name");
        JSONObject r = (JSONObject) client.sendPost("add_run/1", data);
```
Пример запроса для того, что бы передать результат (Failed) выполнения тест кейса номер 1234 в тест ран номер 5:
```Java
            Map<String, java.io.Serializable> data = new HashMap<>();
            data.put("status_id", 5);
            data.put("comment", "This test failed!");
            JSONObject r = (JSONObject) client.sendPost("add_result_for_case/5/1234, data);
```
Что бы отправлять результаты в TestRail после каждого прохождения / сбоя теста, необходимо создать прослушиватель TestNG, который будет прослушивать результаты теста, а затем вызывать API для отправки результата в TestRail. Для этого необходимо создать класс, который имплементирует интерфейс ITestListener и переопределить необходимые методы (например onStart):

```Java
import org.testng.ITestContext ;		
import org.testng.ITestListener ;		
import org.testng.ITestResult ;		

public class ListenerTest implements ITestListener {								
    @Override		
    public void onFinish(ITestContext result) {					
        // TODO Auto-generated method stub				        		
    }		

    @Override		
    public void onStart(ITestContext result) {					
        System.out.println("Test - " + result.getName() + " is started: " + result.getStartDate());			        		
    }		

    @Override		
    public void onTestFailedButWithinSuccessPercentage(ITestResult result) {					
        // TODO Auto-generated method stub				        		
    }		

    @Override		
    public void onTestFailure(ITestResult result) {					
        // TODO Auto-generated method stub				        		
    }		

    @Override		
    public void onTestSkipped(ITestResult result) {					
        // TODO Auto-generated method stub				        		
    }		

    @Override		
    public void onTestStart(ITestResult result) {					
        // TODO Auto-generated method stub				        		
    }		

    @Override		
    public void onTestSuccess(ITestResult result) {					
        // TODO Auto-generated method stub				        		
    }		
}
```
В итоге перед каждым прогоном тестов, в консоль будет выводится информация о его названии и дате. Важно не забыть в класс с тестами добавить слушатель:
```Java
@Listeners(TestListener.class)
```