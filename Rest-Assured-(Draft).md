Импортируем нужные либы и создаем BeforeClass метод
```Java
import io.restassured.builder.RequestSpecBuilder;
import io.restassured.specification.RequestSpecification;
import org.testng.annotations.BeforeClass;

import static io.restassured.RestAssured.given;

@BeforeClass
public class BaseTest {
    protected String baseURI = "url";
    protected static RequestSpecification reqSpec;

  reqSpec = new RequestSpecBuilder().
                setBaseUri(baseURI).
                setBasePath("basePath").
                addHeader("Content-Type", "application/json").
                addHeader("Accept", "application/json"). 
                build();
}
```
Теперь классе с тестом (который наследует класс с кодом выше) пишем тест
```Java
@Test
public void basicLogin() {
    given().spec(reqSpec).body(reqParamsAuth(Account.EMAIL_VALID, Account.PASS_VALID)).
            when().post(Endpoint.LOGIN).
            then().statusCode(200).
            body("message", Matchers.equalTo("Identified user"));
    }
}

private String reqParamsAuth(String email, String pass) {
    JSONObject reqParams = new JSONObject();
    reqParams.put("email", email);
    reqParams.put("password", pass);
    return reqParams.toString();
}
```
Альтернативный способ передачи параметров в URL запроса (помеченных в духе /user/{id}/profile/{version}  

```java
        final Response response = given()
            .header(new Header("Authorization", String.format("Bearer %s", accessToken.getAuthToken())))
            .pathParam("id", userId)
            .pathParam("version", version)
            .when()
            .put(Endpoints.USER)
            .then()
            .statusCode(200)
            .extract()
            .response();
```
Сериализовать ответ как объект:  
```java
        final Response response = given()
                .spec(requestSpec)
                .when()
                .get(Endpoints.BOARDS, boardId)
                .then()
                .spec(responseSpec)
                .extract().response();
        return response.getBody().as(Board.class);
```
Сериализовать ответ как лист объектов:  
```java
        final Response response = given()
                .spec(requestSpec)
                .when()
                .get(Endpoints.CARDS_ON_BOARD, boardId)
                .then()
                .spec(responseSpec)
                .extract().response();

        final Type userListType = new TypeToken<ArrayList<Card>>() {
        }.getType();
        return new GsonBuilder().create().fromJson(response.asString(), userListType);
```
Сделать GSON дефолтным маппером:
```java
    private static RequestSpecification given() {
        return RestAssured.given()
                .config(RestAssured.config()
                        .objectMapperConfig(new ObjectMapperConfig(ObjectMapperType.GSON)));
    }
```