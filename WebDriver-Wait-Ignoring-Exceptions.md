```Java
    protected MobileElement waitForMobileElement(MobileElement mobileElement) {
        wait.ignoring(NoSuchElementException.class, StaleElementReferenceException.class).
                withTimeout(Duration.ofSeconds(30)).until(w -> mobileElement.isDisplayed());
        return mobileElement;
    }
```