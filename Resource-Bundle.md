https://www.codeflow.site/ru/article/java__java-resourcebundle-example

```
2. Пример
Давайте посмотрим на приведенный ниже пример для большей ясности по теме:

MyLabels en US.properties

how__are__you = How are you?
MyLabels ms MY.properties

how__are__you = apa khabar
Application.java

package com.techfou;

import java.util.Locale;
import java.util.ResourceBundle;

public class Application {

    public static void main(String[]args) {

       //en__US
        System.out.println("Current Locale: " + Locale.getDefault());
        ResourceBundle mybundle = ResourceBundle.getBundle("MyLabels");

       //read MyLabels__en__US.properties
        System.out.println("Say how are you in US English: " + mybundle.getString("how__are__you"));

        Locale.setDefault(new Locale("ms", "MY"));

       //read MyLabels__ms__MY.properties
        System.out.println("Current Locale: " + Locale.getDefault());
        mybundle = ResourceBundle.getBundle("MyLabels");
        System.out.println("Say how are you in Malaysian Malaya language: " + mybundle.getString("how__are__you"));

    }

}
При выполнении этого кода мы получаем следующий вывод:

Current Locale: en__US
Say how are you in US English: How are you?
Current Locale: ms__MY
Say how are you in Malaysian Malaya language: apa khabar
Как видно на выходе, в зависимости от значения по умолчанию, установленного для набора Locale. Эта утилита в основном используется в веб-приложениях, где веб-браузер помогает узнать локаль удаленного пользователя. Это позволяет показать веб-сайт на определенном языке, насколько это возможно.

```