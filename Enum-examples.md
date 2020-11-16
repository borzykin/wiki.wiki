Selenide example  
```Java

    public class MoreListTaskComponent {
        public enum ListItems {
            VIEW, RESTORE, DELETE
        }

        public void clickOnItem(final MoreListTaskComponent.ListItems listItems) {
            $(String.format("ul li:nth-child(%d)", listItems.ordinal() + 1)).click();
        }
    }
```
  
Для елементов дроп-дауна, который не работает с классом Select, можно расписать локаторы в виде перечисления
```Java
public enum Currency {
    USD(By.xpath("//a[@class='dropdown-item' and contains(text(),'USD')]")),
    UAH(By.xpath("//a[@class='dropdown-item' and contains(text(),'UAH')]")),
    EUR(By.xpath("//a[@class='dropdown-item' and contains(text(),'EUR')]"));

    private By locator;

    Currency(By locator) {
        this.locator = locator;
    }

    public By getLocator() {
        return locator;
    }
}
```
После этого в метод можно передавать локатор из enum в виде: `page.selectCurrency(Currency.USD.getLocator());`