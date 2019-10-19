Simple timestamp code:
```java
    protected String timestamp() {
        return ZonedDateTime.now(ZoneId.of("Africa/Tunis"))
                .format(DateTimeFormatter.ofPattern("uuuuMMddHHmmss"));
    }
```
Libraries to look at:
import java.time.ZoneId;  
import java.time.ZonedDateTime;  
import java.time.format.DateTimeFormatter;  