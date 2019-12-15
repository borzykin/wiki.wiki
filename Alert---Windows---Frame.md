Работа с алертами  
```Java 
Alert alert = driver.switchTo().alert();
String alertText = alert.getText();
alert.accept();
// либо alert.dismiss();
```
  
Окна  
```Java
String mainWindow = driver.getWindowHandle();
Set<String> oldWindows = driver.getWindowHandles();
String newWindow = wait.until(thereIsWindowOtherThan(oldWindows));
driver.switchTo().window(newWindow);
```
  
Фреймы  
```Java
driver.switchTo().frame(driver.findElement(By.tagName("iframe")));
driver.switchTo().defaultContent();
```
