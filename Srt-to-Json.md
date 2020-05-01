Regular expression to match each block:
```
(\d+)(\n)(\d+:\d+:\d+,\d+ --> \d+:\d+:\d+,\d+)(\n)(.*|.*\n.+)*
```
V2 parser:
```java
public class SrtParser {
    public String readText(String input) {
        Pattern pattern = Pattern.compile("\\d+\\n\\d+:\\d+:\\d+,\\d+ --> \\d+:\\d+:\\d+,\\d+\\n(.*|.*\\n.+)*");
        Matcher matcher = pattern.matcher(input);
        List<String> textBlocks = new ArrayList<>();

        while (matcher.find()) {
            textBlocks.add(matcher.group());
        }
        return textBlocks.toString();
    }
}
```
  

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
        System.out.println(new GsonBuilder().setPrettyPrinting().create().toJson(texts).replace("\\u0027","'"));
    }
    }
```

Model:  

```Java
@Data
@AllArgsConstructor
public class TextBlock {
    @SerializedName("index")
    int index;
    @SerializedName("timeFrame")
    String timeFrame;
    @SerializedName("text")
    String text;

    public TextBlock(final Consumer<TextBlock> builder) {
        requireNonNull(builder).accept(this);
    }
}
```

Srt example:  
```Java
1
00:00:02,468 --> 00:00:04,743
Here's little Ben nodding off.

2
00:00:05,389 --> 00:00:07,698
Look at Aunt Monica's Little boy.

3
00:00:07,948 --> 00:00:11,099
-Look, he's got Ross' hair cut.
-Let me see.

```
Parse results:
```json
[
   {
      "index":1,
      "timeFrame":"00:00:02,468 - 00:00:04,743",
      "text":"Here's little Ben nodding off."
   },
   {
      "index":2,
      "timeFrame":"00:00:05,389 - 00:00:07,698",
      "text":"Look at Aunt Monica's Little boy."
   },
   {
      "index":3,
      "timeFrame":"00:00:07,948 - 00:00:11,099",
      "text":"-Look, he's got Ross' hair cut. \n -Let me see."
   }
]

```