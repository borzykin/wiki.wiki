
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
```Java
    public boolean areLoginElementsDisplayed() {
        return Stream.of(emailInput, passwordInput, loginButton, sighUpBtn, readOurPrivacyPolicyLink)
                .allMatch(MobileElement::isDisplayed);
    }
```