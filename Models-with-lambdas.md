Подразумевается что установлен lombok  
При создании модели нужно запилить конструктор:  
```Java
@Data
@AllArgsConstructor
public class User {
    private String email;
    private String username;
    private String password;

    public User(final Consumer<User> builder) {
        requireNonNull(builder).accept(this);
    }
}
```
Затем в пейдж обжекте запилить вариант метода принимающего эту модель:  
```Java
    public void fillLogin(final User user) {
        enterText(EMAIL_FIELD, user.getEmail());
        enterText(PASSWORD_FIELD, user.getPassword());
    }
```
Тогда в самом тесте можно вызывать его вот так:  
```Java
    @And("I fill valid user data using {string}")
    @ParameterType("Config")
    public void iFillValidUserDataUsing() {
        signInScreen.fillLogin(new User(data -> {
            data.setEmail(new ProjectConfig().getBaseUser());
            data.setPassword(new ProjectConfig().getBaseUserPassword());
        }));
    }
```