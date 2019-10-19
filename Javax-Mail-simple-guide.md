Допустим нужно подключиться к Gmail с помощью логина и пароля
```Java
        final String username = "email";
        final String password = "password";

        Properties prop = new Properties();
        prop.put("mail.smtp.host", "smtp.gmail.com");
        prop.put("mail.smtp.port", "587");
        prop.put("mail.smtp.auth", "true");
        prop.put("mail.smtp.starttls.enable", "true"); //TLS
```
После определения всех параметров, аутентифицируемся с помощью Authenticator()
```Java
        Session session = Session.getInstance(prop,
                new javax.mail.Authenticator() {
                    protected PasswordAuthentication getPasswordAuthentication() {
                        return new PasswordAuthentication(username, password);
                    }
                });
```
Подключаемся к серверу и сохраняем имеющиеся письма в массив
```Java
        Store store = session.getStore("pop3s");
        store.connect("smtp.gmail.com", username, password);

        Folder emailFolder = store.getFolder("INBOX");
        emailFolder.open(Folder.READ_WRITE);
        Message[] messages = emailFolder.getMessages();

        // конкретно в этом месте пишем код для работы с письмам, например достать текст письма с нужной темой:
        for (Message message : messages) {
            if (message.getSubject().contains("Verify Email Address")) {
                String email = getTextFromMessage(message);
                confirmationURL = cropURLFromEmail(email);
                message.setFlag(Flags.Flag.DELETED, true);
            }
        }

        // в конце работы с почтой надо бы закрыть соединения 
        emailFolder.close(false);
        store.close();
```
В примере работы использовались методы для чтения текста сообщения, для случаев `plain text` и `mimeMultipart `
```Java
    private static String getTextFromMessage(Message message) throws MessagingException, IOException {
        String result = "";
        if (message.isMimeType("text/plain")) {
            result = message.getContent().toString();
        } else if (message.isMimeType("multipart/*")) {
            MimeMultipart mimeMultipart = (MimeMultipart) message.getContent();
            result = getTextFromMimeMultipart(mimeMultipart);
        }
        return result;
    }
```
```Java
    private static String getTextFromMimeMultipart(MimeMultipart mimeMultipart) throws MessagingException, IOException {
        StringBuilder result = new StringBuilder();
        int count = mimeMultipart.getCount();
        for (int i = 0; i < count; i++) {
            BodyPart bodyPart = mimeMultipart.getBodyPart(i);
            if (bodyPart.isMimeType("text/plain")) {
                result.append("\n").append(bodyPart.getContent());
                break; // without break same text appears twice in my tests
            } else if (bodyPart.isMimeType("text/html")) {
                String html = (String) bodyPart.getContent();
                result.append("\n").append(org.jsoup.Jsoup.parse(html).text());
            } else if (bodyPart.getContent() instanceof MimeMultipart) {
                result.append(getTextFromMimeMultipart((MimeMultipart) bodyPart.getContent()));
            }
        }
        return result.toString();
    }
```
Достав нужное письмо и сохранив его в String можно, к примере, вырезать URL подтверждения регистрации
```Java
    private String cropURLFromEmail(String input) {
        input = input.substring(input.lastIndexOf("https://"));
        input = input.substring(0, input.indexOf(")"));
        return input;
    }
```