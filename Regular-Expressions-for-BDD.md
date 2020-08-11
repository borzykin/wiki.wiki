`([^"]*)` - will match anything incl multi-line string  
`(.*)` - will match **any string** | . - any char and * - repetition (any incl 0)   
`(.+)` - will match any non-empty string | . - any char and + - repetition (1+)   
`(\\d*)`  - will match zero or more digits | `\\d` - will match 1 digit and * sign means repetition (any incl 0)    
`(\\d+)`  - will match **one or more digits** | `\\d` - will match 1 digit and + sign means repetition (any but at least 1)   
`(\\w)` - will match **any symbol** (aplanumeric incl _)  
`(\\s)` - will match any blank char (space)  
`[^a-c]` - will match any letter except a-b-c (a-c range)  
`^abc` - will match abc that in the start of the line   
`efg$` - will match efg that in the end of the line  
`\D` - will match any non-digit  
`\W` - will match symbol that is not digit not char and not _  
`exp{n}` - number of repeat of expression exp  
`\A` - expression at the start of string   
`\Z` - expression at the end of string
`\b` - edge of word (or number)  
  
To match **decimal number** we can combine chars like:  
`(\\d+\\.\\d+)` - will match 10.25 (`\\d+` any number `\\.` decimal point `\\d+` any number again)  
`meters?` - question mark after char makes it **optional**. This mean we can use plural `10 meters` and well as `1 meter`  
`(meters|miles|feet)` - we can use | to limit possible value we pass to specific set  
`(?:orders|has ordered)` - non capturing root - just to make code flexible  

> Given Cathy is 100 meters from coffee shop  

to match this we can use:  
`@Given("^Cathy is 100 meters from coffee shop$")  `  
we can target any string like this:  
`@Given("^Cathy is (.*) meters from coffee shop$")  `  
or regexp to extract "100" we can use `(\\d+)`  
`@Given("^Cathy is (\\d+) meters from coffee shop$") `   
example for ? mark  
`@Given("^Cathy is (\\d+) meters? from coffee shop$") `  

If we don't use anchors - `^ and $` cucumber will match any step that contains that text:  
`@Given("Cathy is 100 meters from the")  `  
Will match both:  
> Cathy is 100 meters from the coffee shop  
> Cathy is 100 meters from the mall



