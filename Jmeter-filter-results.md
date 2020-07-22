отфильтровать результаты плагином Filter Results (что бы он работал нужен плагин Merge Results Tool). После прогона теста из командной строки типа так: 
```
FilterResults.bat --output-file filteredout1.jtl --input-file avantarteResults50.jtl --exclude-label-regex true --exclude-labels GET2.*
```