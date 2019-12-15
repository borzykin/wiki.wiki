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
Положение окна, размер  
```Java
WebDriver.Window window = driver.manage().window();
window.maximize();
window.setSize(new Dimension(800, 600));
```
  
Фреймы  
```Java
driver.switchTo().frame(driver.findElement(By.tagName("iframe")));
driver.switchTo().defaultContent();
```
