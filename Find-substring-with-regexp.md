```java
Map<String, String> results = new HashMap<>();

String name = "API Test C1488. C2504. C3916. Basic crud operations with user";

Pattern pattern = Pattern.compile("C\\d+.");
Matcher matcher = pattern.matcher(name);

while (matcher.find()) {
   results.put(StringUtils.substringBetween(matcher.group(), "C", "."), isAllPassed ? "passed" : "retest");
}

```