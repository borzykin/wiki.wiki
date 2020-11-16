Simple **timestamp** code:
```java
    protected String timestamp() {
        return ZonedDateTime.now(ZoneId.of("Africa/Tunis"))
                .format(DateTimeFormatter.ofPattern("uuuuMMddHHmmss"));
    }
```
**Payment card** month/year formatting:  
Given method receives expiryDate as `03/30`  
```java
        DateTimeFormatter inputFormat = DateTimeFormatter.ofPattern("MM/yy");
        YearMonth yearMonth = YearMonth.parse(expiryDate, inputFormat);
```  
Format **single digit** month **to 2 digits** (e.g to send as sendkeys for PickerWheel on iOS)  
```java
sendKeys(cardExpiryMonthPicker, new DecimalFormat("00").format(yearMonth.getMonthValue()));
``` 
Format time hours from '09:30'("09" to "9")   
```java
String.format("%01d", Integer.parseInt(hours));
```
Reverse "9" hours to "09"  
```java
String.format("%02d", Integer.parseInt(minutes));
```