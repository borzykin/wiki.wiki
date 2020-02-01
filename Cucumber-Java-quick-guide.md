Для начала депенденси: кукумбер и junit
```XML
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <version>5.6.0</version>
            <scope>test</scope>
        </dependency>
        <!-- https://mvnrepository.com/artifact/info.cukes/cucumber-java -->
        <dependency>
            <groupId>info.cukes</groupId>
            <artifactId>cucumber-java</artifactId>
            <version>1.2.5</version>
        </dependency>
        <!-- https://mvnrepository.com/artifact/info.cukes/cucumber-junit -->
        <dependency>
            <groupId>info.cukes</groupId>
            <artifactId>cucumber-junit</artifactId>
            <version>1.2.5</version>
            <scope>test</scope>
        </dependency>
```
Затем нужно создать папку features в корне проекта и добавить туда немного фич:
```Gherkin
Feature: Welcome screen

  Scenario: User should be able to skip onboarding guide with "Create account" button
    Given I am on the "Welcome" screen
    When I tap the "Create account" button
    Then the "Create Account" screen should be opened

  Scenario: User should be able to skip onboarding guide with "Sign in" link
    Given I am on the "Welcome" screen
    When I tap the "Create account" button
    Then the "Create Account" screen should be opened
```
После этого создаем файл, в котором пишем имплементацию шагов
```Java
public class WelcomeSteps extends BaseTest {
    @Given("^I am on the \"Welcome\" screen$")
    public void i_am_on_the_welcome_screen() {
        WelcomeScreen welcomeScreen = new WelcomeScreen(driver);
        System.out.println(welcomeScreen.getWelcomeText());
    }

    @When("^I tap the \"Create account\" button$")
    public void i_tap_the_create_account_button() {
        WelcomeScreen welcomeScreen = new WelcomeScreen(driver);
        welcomeScreen.clickCreateAccountButton();
    }

    @Then("^the \"Create Account\" screen should be opened$")
    public void the_create_account_screen_should_be_opened()  {
        CreateAccountScreen createScreen = new CreateAccountScreen(driver);
        String screenTitle = createScreen.getScreenTitle();
        Assert.assertEquals("Screen title doesn't match with 'Create account'", "Create Account", screenTitle);
    }
}
```
И создаем класс - раннер
```Java
@RunWith(Cucumber.class)
@CucumberOptions(features = "features", glue = "Steps")
public class Runner {
}
```