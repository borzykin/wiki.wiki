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