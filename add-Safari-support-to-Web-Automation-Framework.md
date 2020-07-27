Pre-requisites to run the tests in Safari:
1. Install `Safari Technology Preview` from [Apple](https://developer.apple.com/safari/technology-preview)
2. Run the "setupSafari.sh" script to enable required testing options for Safari browser
```
$ bash ./scripts/setupSafari.sh
``` 
Good idea to set up script to also run automatically as part maven command e.g `mvn clean test -Dselenide.browser=safari`

setupSafari.sh script:
```bash
# Official Apple documentation:
# https://developer.apple.com/documentation/webkit/testing_with_webdriver_in_safari
# https://developer.apple.com/documentation/webkit/about_webdriver_for_safari

if [[ "$OSTYPE" == "darwin"* ]]; then

    echo 'Safari for macOS is now being setup for test execution.'
    # Installing Command Line Tools for macOS (if not already installed) without Xcode
    echo 'Installing Command Line Tools, if not already installed...'
    xcode-select --install
    # Enables the safaridriver built into Safari for macOS High Sierra and later
    echo 'Enabling safaridriver...'
    safaridriver --enable

    # Enabling all other necessary Safari developer options
    echo 'Enabling the Safari "Develop" menu...'
    defaults write com.apple.Safari IncludeDevelopMenu YES
    echo 'Enabling the "Allow Remote Automation" Safari developer option...'
    defaults write com.apple.Safari AllowRemoteAutomation 1
    echo 'Enabling the "Allow JavaScript From Apple Events" Safari developer option...'
    defaults write com.apple.Safari AllowJavaScriptFromAppleEvents 1

else
    echo 'This is not macOS, skipping Safari setup.'
fi
```
pom.xml configuration to run that script automatically when browser=safari
```xml
    <profiles>
        <profile>
            <id>default</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
        </profile>
        <profile>
            <id>safari</id>
            <activation>
                <property>
                    <name>selenide.browser</name>
                    <value>safari</value>
                </property>
            </activation>
            <build>
                <plugins>
                    <plugin>
                        <artifactId>exec-maven-plugin</artifactId>
                        <version>3.0.0</version>
                        <groupId>org.codehaus.mojo</groupId>
                        <executions>
                            <execution>
                                <id>default-cli</id>
                                <phase>test-compile</phase>
                                <goals>
                                    <goal>exec</goal>
                                </goals>
                                <configuration>
                                    <executable>bash</executable>
                                    <commandlineArgs>.${file.separator}scripts${file.separator}setupSafari.sh</commandlineArgs>
                                </configuration>
                            </execution>
                        </executions>
                    </plugin>
                </plugins>
            </build>
        </profile>
    </profiles>
```

To add support of the basic authorization with safari it should be possible to bypass it with nginx server proxy, to do so add docker-compose.nginx.yml file with contents:
```yml
version: '3'

services:
  nginx:
    image: nginx:1.17.9
    container_name: nginx
    tty: true
    ports:
    - 8000:8000
    - 443:443
    environment:
      - NGINX_HOST=localhost
      - NGINX_PORT=8000
    volumes:
      - ./config/nginx/nginx.conf:/etc/nginx/nginx.conf
```
and create nginx.conf file in ./config/nginx/ directory
```
worker_processes  1;

events {
    worker_connections 1024;
}

http {
    server {
        listen 8000;
        server_name 127.0.0.1;

        location / {
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_pass https://dev.foerderquelle.de;
            proxy_set_header Authorization "Basic ZmRxOjA";
        }
    }
}
```
Where in the 'Basic _ZmRxOjA_' string is base64 encoded login:pass pair