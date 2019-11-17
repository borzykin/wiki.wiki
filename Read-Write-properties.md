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