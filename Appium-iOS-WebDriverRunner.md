http://appium.io/docs/en/drivers/ios-xcuitest-real-devices/   
```
    mkdir -p Resources/WebDriverAgent.bundle
    ./Scripts/bootstrap.sh -d
```

Xproj runner location: (for appium desktop)   
```
/Applications/Appium.app/Contents/Resources/app/node_modules/appium/node_modules/appium-webdriveragent
```
To build:  
```
xcodebuild -project WebDriverAgent.xcodeproj -scheme WebDriverAgentRunner -destination 'id=<UDID>' test -allowProvisioningUpdates
```
To get udid:  
```
ios-deploy -c
```