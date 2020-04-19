```Java
    public void readText() throws IOException {
        File file = new File("sample.srt");
        List<String> text = Files.readAllLines(Paths.get(file.getAbsolutePath()), StandardCharsets.UTF_8);
        List<TextBlock> texts = new ArrayList<>();
        TextBlock textBlock = null;

        for (String s : text) {
            if (s.matches("\\d+")) {
                textBlock = new TextBlock(data -> data.setIndex(Integer.parseInt(s)));
            } else if (textBlock != null && s.matches("\\d+:\\d+:\\d+,\\d+ --> \\d+:\\d+:\\d+,\\d+")) {
                textBlock.setTimeFrame(s.replace("-->", "-"));
            } else if (textBlock != null && s.length() > 0) {
                if (textBlock.getText() == null) {
                    textBlock.setText(s.concat(" \n "));
                } else {
                    textBlock.setText(textBlock.getText().concat(s.concat(" \n ")));
                }
            } else if (s.equals("") || s.length() == 0) {
                textBlock.setText(textBlock.getText().trim());
                texts.add(textBlock);
            } else {
                System.out.println("Can't read file");
            }
        }
        System.out.println(new Gson().toJson(texts).replace("\\u0027","'"));
    }
```