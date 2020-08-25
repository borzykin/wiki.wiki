Build apks
```
java -jar bundletool.jar build-apks --bundle myapp.aab --output myapp.apks --ks=mibsdk.jks --ks-pass=pass:mibsdk --ks-key-alias=mibsdk --key-pass=pass:mibsdk --overwrite
```
Install on device
```
java -jar bundletool.jar install-apks --apks myapp.apks
```