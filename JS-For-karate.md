uuid
```
    * def uuidFunc = function(){ return java.util.UUID.randomUUID() + '' }
    * def uuid = call uuidFunc
```
find
```
    * def getPostIdByType =
      """
        function(posts) {
          return posts.find((post) => post.postType == 6).id;
        }
      """
```
find last el and get value
```

    * def getLatestPostIdOfTypeNot =
      """
        function(posts) {
          return posts.filter((post) => post.postType != 4).slice(-1).pop().id;
        }
      """
```