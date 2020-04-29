To find the first element by a predicate
```Java
    @Test
    @DisplayName("Streams for WebElements test")
    public void simpleCollectionTest() {
        homePage.navigate();
        List<String> filteredLinks = homePage.getAvailableLinks()
                .stream()
                .filter(x -> x.getText().contains("Dynamic"))
                .map(WebElement::getText)
                .collect(Collectors.toList());
        log.info(filteredLinks.toString());
    }
```