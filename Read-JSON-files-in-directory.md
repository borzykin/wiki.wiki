```
        // read folder for result files
        final Path resultsFolder = Paths.get(System.getProperty("user.dir"), "target/surefire-reports/json");
        final List<Path> pathList = new ArrayList<>();
        try (Stream<Path> paths = Files.walk(resultsFolder)) {
            paths.filter(x -> isRegularFile(x) && x.toString().endsWith(".json")).forEach(pathList::add);
        } catch (IOException e) {
            System.out.println(e.getMessage());
        }

        // map json files to POJO and collect
        Gson gson = new Gson();
        List<TestResult> testResults = new ArrayList<>();
        for (Path p : pathList) {
            String obj = JsonParser.parseReader(newBufferedReader(p)).getAsJsonArray().toString();
            TestResult[] root = gson.fromJson(obj, TestResult[].class);
            // todo temp
            testResults.addAll(Arrays.asList(root));
        }
```