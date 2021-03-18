Создаем объект пропертей  
`private Properties properties = new Properties();`

Метод для чтения из хэшмапа  
```Java
    private void readPlayersFromFile() {
        try {
            properties.load(new FileInputStream("data.properties"));
        } catch (IOException e) {
            e.printStackTrace();
        }

        for (String key : properties.stringPropertyNames()) {
            players.put(key, Double.parseDouble(properties.get(key).toString()));
        }
    }
```

Метод для записи в хэшмап  
```Java
    private void savePlayersToFile() {
        for (Map.Entry<String, Double> entry : players.entrySet()) {
            properties.put(entry.getKey(), entry.getValue().toString());
        }
        try {
            properties.store(new FileOutputStream("data.properties"), null);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
```
Сериализация объекта в файл и обратно
```Java
        ObjectOutputStream oss = new ObjectOutputStream(new FileOutputStream("user.out"));
        oss.writeObject(user1);
        oss.close();

        ObjectInputStream ois = new ObjectInputStream(new FileInputStream("user.out"));
        User user2 = (User) ois.readObject();
        ois.close();
```
Прочее IO:
```java
Read files:  
InputStream fileInput = Files.newInputStream(Paths.get("src/application.properties"));
or
URL imageUrl = this.getClass().getClassLoader().getResource("image.jpg");
File image = new File(imageUrl.getPath());
```
https://howtodoinjava.com/gson/gson-parse-json-array/

```java
        final String filePath = String.format("%s/target/environment.properties", System.getProperty("user.dir"));
        if (new File(filePath).exists()) {
            try (InputStream input = new FileInputStream(filePath)) {
                final Properties prop = new Properties();
                prop.load(input);
                lastBuildPrimary = prop.getProperty("Application.version.primary");
                lastBuildSecondary = prop.getProperty("Application.version.secondary");
            } catch (IOException e) {
                log.warn(String.format("Error during saving invoice user to properties file: %s", e.getMessage()));
            }
        }
```