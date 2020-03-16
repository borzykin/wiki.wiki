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