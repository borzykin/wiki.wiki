Source: https://www.callicoder.com/java-8-optional-tutorial/  
Optional is a container type for a value which may be absent. 
  
Consider the following function which takes a user id, fetches the user’s details with the given id from the database and returns it -  

`User findUserById(String userId) { ... };`
  
If userId is not present in the database then the above function returns null. Now, let’s consider the following code written by a client -  
```Java
User user = findUserById("667290");
System.out.println("User's Name = " + user.getName()); 
```
Now, let’s understand how Optional will help you mitigate the risk of running into NullPointerException here  

`Optional<User> findUserById(String userId) { ... };`  

By returning Optional<User> from the function, we have made it clear to the clients of this function that there might not be a User with the given userId. Now the clients of this function are explicitly forced to handle this fact.  

```Java
Optional<User> optional = findUserById("667290");

optional.ifPresent(user -> {
    System.out.println("User's name = " + user.getName());    
})
```
Creating an Optional object.  
```Java
Optional<User> user = Optional.empty();
Optional<User> userOptional = Optional.ofNullable(user);
```