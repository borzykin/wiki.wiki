запуск из консоли
```
jmeter.bat -n –t awakening10.jmx -l 10results.jtl
```
в jmeter.bat нужно корректно выставить макс обьем ОЗУ - Mxm 
```
set HEAP=-Xms1g -Xmx1512m -XX:MaxMetaspaceSize=256m
```
отфильтровать результаты плагином Filter Results (что бы он работал нужен плагин Merge Results Tool). После прогона теста из командной строки типа так: 
```
FilterResults.bat --output-file filteredout1.jtl --input-file runResults50.jtl --exclude-label-regex true --exclude-labels GET2.*
```
для слития результатов с нескольких машин нужно поставить плагин, настроить merge-results.properties и выполнить команду:
```
PluginsManagerCMD --tool Reporter --generate-csv merged.csv --input-jtl merge-results.properties --plugin-type MergeResults
```

Reg ex extractor:
```
name: checkoutLink
regex: Location: (.*)\/(.*)
template: $2$
Match #: 1
```
Variables:
`${BASE_WAIT}`