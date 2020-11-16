

> 1 | Class Name


> driver.findElementByXPath('//XCUIElementTypeTable');
> // будет выглядеть вот так:
> driver.findElementByClassName('XCUIElementTypeTable');


> 2 | Accessibility Id/Name


> driver.findElementByXPath('//XCUIElementTypeTable[@name="table"]');
> // будет выглядеть вот так:
> driver.findElementByName('table');
> // или:
> driver.findElementByAccessibilityId('table');



> 3 | Link Text

> driver.findElementByXPath('//XCUIElementTypeTable[@label="tableLabel"]');
> // будет выглядеть вот так:
> driver.findElementByLinkText('label=tableLabel');
>   
> // по умолчанию linkText будет обращаться к значению атрибута name
> driver.findElementByXPath('//XCUIElementTypeTable[@name="table"]');
> // альтернативный вариант:
> driver.findElementByLinkText('table');

> 4 | Predicate 

> Predicates поддерживаются нативно и представляют собой логические условия, которые можно использовать для фильтрации коллекций объектов. 
> Типичный селектор выглядит так: 
> type == 'XCUIElementTypeButton' AND value BEGINSWITH[c] 'bla' AND visible == 1
> Этот селектор выберет любую видимую кнопку у которой атрибут value начинается с ‘bla’. [c] значит что поиск будет case insensitive

> Детальнее с примерами тут:
> https://github.com/facebookarchive/WebDriverAgent/wiki/Predicate-Queries-Construction-Rules

> driver.findElementByXPath('//XCUIElementTypeTable[@name="table"]');
> // будет выглядеть вот так:
> driver.findElementByIosNsPredicate('type == "XCUIElementTypeTable" AND name == "table"');
>  
> driver.findElementByXPath('//XCUIElementTypeTable[@name="table" or @label="tableLabel"]');
> // будет выглядеть вот так:
> driver.findElementByIosNsPredicate('type == "XCUIElementTypeTable" AND (name == "table" OR label == "tableLabel")');
>  
> driver.findElementByXPath('//XCUIElementTypeTable[@name="table2" or @name="table1"]');
> // будет выглядеть вот так:
> driver.findElementByIosNsPredicate('type == "XCUIElementTypeTable" AND name IN {"table2","table1"}');

> 5 | Class Chain

> Этот тип запроса является слоем WebDriverAgent над родными функциями поиска XCUITest, определенными в классе XCUIElementQuery с некоторыми дополнительными функциями, такими как промежуточная индексация элементов цепочки и tail-based индексация. Поддерживается поиск по прямым дочерним и последующим элементам. 

> Базовый пример селектора:
> XCUIElementTypeWindow[`label BEGINSWITH "foo"`][-1] 
> Выберет последнее окно у которого атрибут label начинается с “foo”.

> Детально с примерами тут: https://github.com/facebookarchive/WebDriverAgent/wiki/Class-Chain-Queries-Construction-Rules

> driver.findElementByXPath('//XCUIElementTypeTable[@name="table"]/XCUIElementTypeCell[@visible="true"]');
> // будет выглядеть вот так:
> driver.findElementByIosClassChain('**/XCUIElementTypeTable[`name == "table"`]/XCUIElementTypeCell[`visible == 1`]');
>  
> driver.findElementByXPath('//XCUIElementTypeTable[@name="table"]//XCUIElementTypeTextField[@name='input' and @visible="true"]');
> // будет выглядеть вот так:
> driver.findElementByIosClassChain('**/XCUIElementTypeTable[`name == "table"`]/**/XCUIElementTypeTextField[`name == "input" AND visible == 1`]');
>  
> driver.findElementByXPath('//XCUIElementTypeTable[@name="table"]/XCUIElementTypeCell[@visible="true" and .//XCUIElementTypeTextField[@name="input]]');
> // будет выглядеть вот так:
> driver.findElementByIosClassChain('**/XCUIElementTypeTable[`name == "table"`]/**/XCUIElementTypeCell[`visible == 1`][$type == "XCUIElementTypeTextField" AND name == "input"$]');



> Полезная информация для построения запроса:
> можно искать прямых наследников, используя символ слеша ( / ) или искать непрямых наследников, используя символы двойной звезды и слеша ( **/ ).
