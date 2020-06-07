0. Prepare windows EC2 machine:
- install JRE
- download browsers
- open ports in firewall (and for the EC2)
1. Download webdriver binaries e.g IEDriverServer.exe/msedgedriver.exe
2. Download selenium-server-standalone-3.141.59
3. Create nodeConfig.json
```Json
{
  "capabilities": [
    {
      "browserName": "internet explorer",
      "platform": "WIN10",
      "maxInstances": 2
    }
  ],
  "hub": "http://localhost:4444"
}
```
4. Run server  
```java -jar selenium-server-standalone-3.141.59.jar -role hub -port 4444 -timeout 1800 -browserTimeout 1800```
5. Connect node   
```java -jar -Dwebdriver.ie.driver=C:\\IEDriverServer.exe -jar selenium-server-standalone-3.141.59.jar -role node -hub http://localhost:4444/grid/register -port 5696 -nodeConfig nodeConfigIE.json```
5. Create .bat file and add to autorun:
```
cmd /C start/MIN java -jar selenium-server-standalone-3.141.59.jar -role hub -port 4444 -timeout 1800 -browserTimeout 1800
timeout /t 30
cmd /C start/MIN java -jar -Dwebdriver.ie.driver=C:\\IEDriverServer.exe -jar selenium-server-standalone-3.141.59.jar -role node -hub http://localhost:4444/grid/register -port 5696 -nodeConfig nodeConfigIE.json
timeout /t 30
cmd /C start/MIN java -jar -Dwebdriver.edge.driver=C:\\msedgedriver.exe -jar selenium-server-standalone-3.141.59.jar -role node -hub http://localhost:4444/grid/register -port 5697 -nodeConfig nodeConfigEdge.json
timeout /t 30

```