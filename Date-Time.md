Simple timestamp code:
```java
    protected String timestamp() {
        return ZonedDateTime.now(ZoneId.of("Africa/Tunis"))
                .format(DateTimeFormatter.ofPattern("uuuuMMddHHmmss"));
    }
```
To format date/year (for example card expiry date)  
Given method receives expiryDate as `03/30`  
```java
        final DateTimeFormatter inputFormat = DateTimeFormatter.ofPattern("MM/yy");
        final YearMonth yearMonth = YearMonth.parse(expiryDate, inputFormat);
```  
To format single digit month to 2 digits (to send as input for PickerWheel on iOS)  
```java
sendKeys(cardExpiryMonthPicker, new DecimalFormat("00").format(yearMonth.getMonthValue()));
``` 
to format time hours from '09:30'("09" to "9")   
```java
String.format("%01d", Integer.parseInt(hours));
```
Reverse "9" hours to "09"  
```java
String.format("%02d", Integer.parseInt(minutes));
```