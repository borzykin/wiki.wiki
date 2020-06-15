> from  https://stackoverflow.com/questions/42721422/junit5-how-to-get-test-result-in-aftertestexecutioncallback/53204678#53204678
1. Create class that extends SummaryGeneratingListener
```java
public class ResultAnalyzer extends SummaryGeneratingListener {
    @Override
    public void testPlanExecutionFinished(TestPlan testPlan) {
        //This method is invoked after all tests in all containers is finished
        super.testPlanExecutionFinished(testPlan);

        log.info(getSummary().getTestsSucceededCount());
        log.info(getSummary().getFailures().size());

        analyzeResult();
    }

    private void analyzeResult() {
        var summary = getSummary();
        var failures = summary.getFailures();
        //Do something
    }
}
```
2. Register listener by creating file
```xml
src\main\resources\META-INF\services\org.junit.platform.launcher.TestExecutionListener
```
and specify your implementation in it
```java
path.to.class.ResultAnalyzer
```
or use
```
https://github.com/google/auto/tree/master/service
```
3. Enable auto-detection of extensions, set parameter
```java
-Djunit.jupiter.extensions.autodetection.enabled=true
```
