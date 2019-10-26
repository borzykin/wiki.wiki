To find first element by predicate
```Java
        List<WebElement> rows = driver.findElements(row);
        WebElement targetRow = rows.stream().filter(x -> x.getText().contains(time)).findFirst().orElse(null);
```