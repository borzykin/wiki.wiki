Base Page Methods:

```java
    protected void waitForElementToBeClicable(By locator) {
        webDriverWait.until(ExpectedConditions.elementToBeClickable(locator));
    }

    protected void waitForElementToBeClicable(WebElement element) {
        webDriverWait.until(ExpectedConditions.elementToBeClickable(element));
    }

    protected void clickOnElement(WebElement element) {
        element.click();
    }

    protected void writeTextToField(WebElement element, String text) {
        element.sendKeys(text);
        waitTextPresentInField(element, text);
    }

    protected void writeTextToField(By locator, String text) {
        waitForElementPresent(locator);
        waitForVisibleElement(locator);
        WebElement element = getWebElement(locator);
        element.sendKeys(text);
        waitTextPresentInField(element, text);
    }

    protected void clearField(By locator) {
        waitForElementPresent(locator);
        getWebElement(locator).clear();
    }

    protected void clearField(WebElement element) {
        element.clear();
    }

    protected void waitTextPresentInField(WebElement element, String text) {
        webDriverWait.until(ExpectedConditions.textToBePresentInElementValue(element, text));
    }

    protected void waitForVisibleElement(WebElement element) {
        webDriverWait.until(ExpectedConditions.visibilityOf(element));
    }

    protected void waitForVisibleElement(By locator) {
        webDriverWait.until(ExpectedConditions.visibilityOfElementLocated(locator));
    }

    protected void waitForPageLoad() {
        webDriverWait.until(driver -> String
                .valueOf(((JavascriptExecutor) driver).executeScript("return document.readyState"))
                .equals("complete"));
    }

    public void simpleWait(int numberOfSeconds) {
        try {
            TimeUnit.SECONDS.sleep(numberOfSeconds);
        } catch (InterruptedException ex) {
            ex.printStackTrace();
        }
    }

    protected void waitForElementPresent(By locator) {
        webDriverWait.until(ExpectedConditions.presenceOfElementLocated(locator));
    }

    protected void waitForElementPresent(By locator, int secOfWaiting) {
        webDriverWait.until(ExpectedConditions.presenceOfElementLocated(locator));
    }

    protected <T extends Function<? super WebDriver, V>, V> V waitForResult(T input, int secondsToTry) {
        WebDriverWait w = new WebDriverWait(driver, secondsToTry);
        w.ignoring(StaleElementReferenceException.class, NoSuchElementException.class);
        return w.until(driver -> input.apply(driver));
    }

    protected WebElement getWebElement(By by) {
        waitForElementPresent(by);
        return driver.findElement(by);
    }

    protected List<WebElement> getWebElements(By by) {
        return driver.findElements(by);
    }

    protected void waitForAtributeToBe(WebElement element, String nameOfAttribute, String attribute) {
        webDriverWait.until(new ExpectedCondition<Boolean>() {
            public Boolean apply(WebDriver driver) {
                String enabled = element.getAttribute(nameOfAttribute);
                if (enabled.equals(attribute))
                    return true;
                else
                    return false;
            }
        });
    }



    public boolean waitForUrlContain(String pathOfURL) {
        try {
            webDriverWait.until(ExpectedConditions.urlContains(pathOfURL));
        } catch (TimeoutException ex) {
            return false;
        }
        return true;
    }

    public void jsClickToElement(By locator, int secWaitBefore, int secWaitAfter) {
        simpleWait(secWaitBefore);
        waitForElementPresent(locator);
        WebElement btn = getWebElement(locator);
        waitForElementToBeClicable(btn);
        js.executeScript("arguments[0].click();", btn);
        simpleWait(secWaitAfter);
    }

    public void scrollToElementByJs(WebElement element) {
        js.executeScript("arguments[0].scrollIntoView(true);", element);
    }

    public void scrollToElementByJs(WebElement element, int verticalScroll) {
        js.executeScript("arguments[0].scrollIntoView(true);", element);
        simpleWait(3);
        js.executeScript("window.scrollBy(0," + verticalScroll + ")");
        simpleWait(3);
    }

    public void switchToFrame(By locator){
        waitForElementPresent(locator);
        WebElement frame = getWebElement(locator);
        switchToFrame(frame);
    }

    public void switchToFrame(WebElement elem) {
        driver.switchTo().frame(elem);
    }

    public void switchToDefaultContex() {
        driver.switchTo().defaultContent();
    }

    protected void clickToBtn(By btnLocator, int waitBeforeSec, int waitAfterSec) {
        simpleWait(waitBeforeSec);
        waitForElementPresent(btnLocator);
        WebElement btn = getWebElement(btnLocator);
        clickToBtn(btn, 0, waitAfterSec);
    }

    protected void clickToBtn(WebElement btn, int waitBeforeSec, int waitAfterSec) {
        simpleWait(waitBeforeSec);
        waitForElementToBeClicable(btn);
        simpleWait(3);
        btn.click();
        simpleWait(waitAfterSec);
    }

    protected void clickToBtnWithJsScroll(By btnLocator, int waitBeforeSec, int waitAfterSec) {
        simpleWait(waitBeforeSec);
        waitForElementPresent(btnLocator);
        WebElement btn = getWebElement(btnLocator);
        clickToBtnWithJsScroll(btn, 0, waitAfterSec, 0);
    }

    protected void clickToBtnWithJsScroll(WebElement btn, int waitBeforeSec, int waitAfterSec) {
        clickToBtnWithJsScroll(btn, waitBeforeSec, waitAfterSec, 0);
    }

    protected void clickToBtnWithJsScroll(By btnLocator, int waitBeforeSec, int waitAfterSec, int additionalScroll) {
        simpleWait(waitBeforeSec);
        waitForElementPresent(btnLocator);
        WebElement btn = getWebElement(btnLocator);
        clickToBtnWithJsScroll(btn, 0, waitAfterSec, additionalScroll);
    }

    protected void clickToBtnWithJsScroll(WebElement element, int waitBeforeSec, int waitAfterSec, int additionalScroll) {
        simpleWait(waitBeforeSec);
        scrollToElementByJs(element, additionalScroll);
        simpleWait(5);
        waitForElementToBeClicable(element);
        element.click();
        simpleWait(waitAfterSec);
    }

    public boolean waitForNumberOfElementIs(By locator, int numberOfElements) {
        simpleWait(5);
        try {
            webDriverWait.until(ExpectedConditions.numberOfElementsToBe(locator, numberOfElements));
        } catch (TimeoutException ex) {
            return false;
        }
        simpleWait(2);
        return true;
    }

    public boolean waitForNumberOfElementMore(By locator, int numberOfElements) {
        simpleWait(5);
        try {
            webDriverWait.until(ExpectedConditions.numberOfElementsToBeMoreThan(locator, numberOfElements));
        } catch (TimeoutException ex) {
            return false;
        }
        simpleWait(2);
        return true;
    }

    public String getInnerHTMLWithJs(By locator) {
        WebElement element = getWebElement(locator);
        String innerhtml = (String) js.executeScript("return arguments[0].innerHTML;", element);
        return innerhtml;
    }

    public String getInnerHTMLWithJs(WebElement element) {
        String innerhtml = (String) js.executeScript("return arguments[0].innerHTML;", element);
        return innerhtml;
    }

    public String getText(By locator) {
        waitForElementPresent(locator);
        waitForVisibleElement(locator);
        return getWebElement(locator).getText();
    }

    public String getText(WebElement element) {
        return element.getText();
    }

    protected void selectDropDownValue(By element, String value) {
        Select dropdown = new Select(getWebElement(element));
        dropdown.selectByValue(value);
    }

    protected void selectDropDownByText(By element, String value) {
        Select dropdown = new Select(getWebElement(element));
        dropdown.selectByVisibleText(value);
    }

    protected void waitForDisappear(By element) {
        FluentWait wait = new WebDriverWait(driver, 70)
                .pollingEvery(Duration.ofSeconds(2))
                .withTimeout(Duration.ofSeconds(70))
                .ignoring(NoSuchElementException.class);
        wait.until(ExpectedConditions.invisibilityOf(getWebElement(element)));
    }

    protected String getElementValue(By element) {
        return getWebElement(element).getAttribute("value");
    }

    protected String getElementValue(WebElement element) {
        return element.getAttribute("value");
    }

    public boolean textInElementNotEqual(By locator, String text) {
        simpleWait(5);
        try {
            webDriverWait.until(ExpectedConditions.not(ExpectedConditions.textToBe(locator, text)));
        } catch (TimeoutException ex) {
            return false;
        }
        simpleWait(2);
        return true;
    }

    public void clcikOnButtonInListByText(By locator, String text, int waitBefore, int waitAfter) {
        List<WebElement> listOfWebElements = getWebElements(locator);
        for (WebElement element : listOfWebElements) {
            if(element.getText().contains(text)){
                clickToBtnWithJsScroll(element, waitBefore, waitAfter);
                return;
            }
        }
    }

    public void simpleJsClick(By locator){
        WebElement btn = getWebElement(locator);
        simpleJsClick(btn);
    }

    public void simpleJsClick(WebElement el){
        js.executeScript("arguments[0].click();", el);
    }

```