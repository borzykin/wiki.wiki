V2 Email utils class:
```Java
@Log4j2
public class EmailUtils implements AutoCloseable {
    protected Session session;
    protected Store store;
    protected IMAPFolder folder;
    protected String username;
    protected String password;
    private boolean connected;
    private static final String URL = "imap.gmail.com";
    private static final int PORT = 993;
    private static final String PROTOCOL = "imaps";

    public EmailUtils(final String username, final String password) {
        this.username = username;
        this.password = password;
        this.connected = false;

        final Properties props = new Properties();
        props.put("mail.smtp.host", "smtp.gmail.com");
        props.put("mail.smtp.port", 465);
        props.put("mail.smtp.auth", "true");
        props.put("mail.smtp.socketFactory.port", 465);
        props.put("mail.smtp.socketFactory.class", "javax.net.ssl.SSLSocketFactory");
        props.put("mail.smtp.socketFactory.fallback", "false");

        props.setProperty("mail.store.protocol", PROTOCOL);
        props.setProperty("mail.user", username);
        props.setProperty("mail.password", password);

        session = Session.getInstance(props);

        final URLName urlName = new URLName(PROTOCOL, URL, PORT, null, username, password);
        store = new IMAPSSLStore(session, urlName);
    }

    private void connect() {
        if (!connected) {
            try {
                log.info("Connecting to inbox: {}", username);
                store.connect(URL, username, password);
                folder = (IMAPFolder) store.getFolder("INBOX");
                folder.open(Folder.READ_WRITE);
                connected = true;
            } catch (MessagingException e) {
                log.error("Error while connecting to the email server", e);
            }
        }
    }

    @Override
    public void close() {
        try {
            log.info("Closing connection to inbox: {}", username);
            if (folder != null && folder.isOpen()) {
                folder.close(true);
            }
            store.close();
            connected = false;
        } catch (MessagingException e) {
            log.warn(e);
        }
    }

    public Message[] getMessagesFrom(final String from) {
        connect();
        log.info("Trying to find emails from [{}] at inbox [{}]", from, username);
        Message[] msg = null;
        try {
            msg = folder.search(new FromTerm(new EmailAddress(from).getAddressObject()));
        } catch (MessagingException e) {
            log.error("Error while searching for emails: {}", e.getMessage());
        }
        return msg;
    }

    public Message[] getMessagesWithSubject(final String subject) {
        connect();
        log.info("Trying to find emails with subject [{}] at inbox [{}]", subject, username);
        Message[] msg = null;
        try {
            msg = folder.search(new SubjectTerm(subject));
        } catch (MessagingException e) {
            log.error("Error while searching for emails: {}", e.getMessage());
        }
        return msg;
    }

    public Message[] getMessagesFromWithSubject(final String from, final String subject) {
        connect();
        log.info("Trying to find emails from [{}] with subject [{}] at inbox [{}]", from, subject, username);
        Message[] msg = null;
        try {
            msg = folder.search(new AndTerm(new SearchTerm[]{new FromTerm(new EmailAddress(from).getAddressObject()), new SubjectTerm(subject)}));
        } catch (MessagingException e) {
            log.error("Error while searching for emails: {}", e.getMessage());
        }
        return msg;
    }

    public Message[] getMessagesTo(final String to) {
        connect();
        log.info("Trying to find emails to [{}] at inbox [{}]", to, username);
        Message[] msg = null;
        try {
            msg = folder.search(new RecipientStringTerm(Message.RecipientType.TO, to));
        } catch (MessagingException e) {
            log.error("Error while searching for emails: {}", e.getMessage());
        }
        return msg;
    }

    public Message[] getMessagesToWithSubject(final String to, final String subject) {
        connect();
        log.info("Trying to find emails to [{}] with subject [{}] at inbox [{}]", to, subject, username);
        Message[] msg = null;
        try {
            msg = folder.search(new AndTerm(new SearchTerm[]{new RecipientStringTerm(Message.RecipientType.TO, to), new SubjectTerm(subject)}));
        } catch (MessagingException e) {
            log.error("Error while searching for emails: {}", e.getMessage());
        }
        return msg;
    }

    public Message[] getMessagesToWithSubject(final String to, final String subject, final boolean isSeen) {
        connect();
        log.info("Trying to find emails to [{}] with subject [{}] at inbox [{}] that are seen: [{}]", to, subject, username, isSeen);
        Message[] msg = null;
        try {
            msg = folder.search(new AndTerm(new SearchTerm[]{
                    new RecipientStringTerm(Message.RecipientType.TO, to),
                    new FlagTerm(new Flags(Flags.Flag.SEEN), isSeen),
                    new SubjectTerm(subject)}));
        } catch (MessagingException e) {
            log.error("Error while searching for emails: {}", e.getMessage());
        }
        return msg;
    }

    public EmailMessage getEmailPojo(final Message message) {
        return new EmailMessage(data -> {
            try {
                data.setFrom(message.getFrom()[0].toString());
                data.setTo(message.getRecipients(Message.RecipientType.TO)[0].toString());
                data.setSubject(message.getSubject());
                data.setBodyText(getTextFromMessage(message));
                data.setBodyHtml(getHtmlFromMessage(message));
            } catch (MessagingException e) {
                log.error("Error while parsing email to POJO: {}", e.getMessage());
            }
        });
    }

    private String getHtmlFromMessage(final Message message) {
        String result = null;
        try {
            result = getContentFromMessage(message, "text/html");
        } catch (MessagingException | IOException e) {
            log.error("error trying to get text. assumed multipart content type with at least one plain text part: {}", e.getMessage());
        }
        return result;
    }

    private String getTextFromMessage(final Message message) {
        String result = null;
        try {
            result = getContentFromMessage(message, "text/plain");
        } catch (MessagingException | IOException e) {
            log.error("error trying to get text. assumed multipart content type with at least one plain text part", e);
        }
        return result;
    }

    private String getContentFromMessage(final Message message, final String mimeType) throws IOException, MessagingException {
        String result = null;
        if (message.isMimeType("multipart/*")) {
            final MimeMultipart mimeMultipart = (MimeMultipart) message.getContent();
            final int count = mimeMultipart.getCount();

            for (int i = 0; i < count; i++) {
                final BodyPart bodyPart = mimeMultipart.getBodyPart(i);
                if (bodyPart.isMimeType(mimeType)) {
                    result = bodyPart.getContent().toString();
                    break;
                }
                if (bodyPart.isMimeType("multipart/ALTERNATIVE")) {
                    final Multipart mp = (Multipart) bodyPart.getContent();
                    final int count2 = mp.getCount();
                    for (int j = 0; j < count2; j++) {
                        final Part bp = mp.getBodyPart(j);
                        if (bp.isMimeType(mimeType)) {
                            result = (String) bp.getContent();
                            break;
                        }
                    }
                }
            }
        }
        if (message.isMimeType("text/plain")) {
            result = (String) message.getContent();
        }
        return result;
    }
}
```
Дополнительный класс для более удобной передачи адресата:
```Java
public class EmailAddress {
    private final String from;

    public EmailAddress(final String from) {
        this.from = from;
    }

    public javax.mail.Address getAddressObject() {
        return new javax.mail.Address() {
            @Override
            public String getType() {
                return "from";
            }

            @Override
            public String toString() {
                return from;
            }

            @Override
            public boolean equals(final Object obj) {
                if (this == obj) {
                    return true;
                }
                if (obj == null || getClass() != obj.getClass()) {
                    return false;
                }
                final EmailAddress that = (EmailAddress) obj;
                return Objects.equals(from, that.from);
            }

            @Override
            public int hashCode() {
                return Objects.hash(from);
            }
        };
    }
}
```
Модель самого письма:
```Java
@Data
@AllArgsConstructor
public class EmailMessage {
    private String from;
    private String to;
    private String subject;
    private String bodyText;
    private String bodyHtml;

    public EmailMessage(final Consumer<EmailMessage> builder) {
        requireNonNull(builder).accept(this);
    }
```
V1 methods:  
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

        // конкретно в этом месте пишем код для работы с письмами 
        // например достатем текст письма с нужной темой:
        for (Message message : messages) {
            if (message.getSubject().contains("Verify Email Address")) {
                String email = getTextFromMessage(message);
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
Достав нужное письмо и сохранив его в String можно, например, вырезать URL подтверждения регистрации
```Java
    private String cropURLFromEmail(String input) {
        input = input.substring(input.lastIndexOf("https://"));
        input = input.substring(0, input.indexOf(")"));
        return input;
    }
```