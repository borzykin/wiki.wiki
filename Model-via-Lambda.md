Подразумевается что установлен lombok  
Конструктор:  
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
Объекты создавать можно так:  
```Java
    @And("I fill valid user data using {string}")
    @ParameterType("Config")
    public void iFillValidUserDataUsing() {
        signInScreen.fillLogin(new User(data -> {
            data.setEmail("email");
            data.setPassword("password");
        }));
    }
```