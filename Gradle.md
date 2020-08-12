Download gradle `https://gradle.org/install/#manually`  

Set enviromnetal variables (e.g on Windows)   
GRADLE_HOME to `C:\Gradle\gradle-6.6`  
path to `%GRADLE_HOME%\bin`  

In the Intelij IDEA go to Create new project, set IDs, Version. In the terminal enter "gradle init" and wait for «BUILD SUCCESSFUL»  
Open build.gradle and add dependencies:  
```gradle
plugins {
    id 'java'
}

defaultTasks 'clean', 'test'
group 'org.example'
version '1.0-SNAPSHOT'

sourceCompatibility = 1.8

repositories {
    mavenCentral()
}

dependencies {
    compile group: 'org.seleniumhq.selenium', name: 'selenium-java', version: '3.141.59'
    testCompile group: 'junit', name: 'junit', version: '4.12'
    testCompile group: 'org.testng', name: 'testng', version: '7.3.0'
}

test {
    useTestNG {
        suites './src/test/resources/testng.xml'
        setParallel "methods"
        setThreadCount 2
    }
}
```