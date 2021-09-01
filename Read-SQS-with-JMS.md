add dependency:
```
        <dependency>
            <groupId>com.amazonaws</groupId>
            <artifactId>amazon-sqs-java-messaging-lib</artifactId>
            <version>1.0.8</version>
            <type>jar</type>
        </dependency>
```
Java code:
```
    public static void main(String[] args) throws JMSException {
        // Used for authenticating to AWS
        AWSCredentials credentials = new BasicAWSCredentials(
                "<API>",
                "<KEY>"
        );
        

        // Create a new connection factory with all defaults (credentials and region) set automatically
        SQSConnectionFactory connectionFactory = new SQSConnectionFactory(
                new ProviderConfiguration(),
                AmazonSQSClientBuilder.standard()
                        .withCredentials(new AWSStaticCredentialsProvider(credentials))
                        .withRegion(Regions.EU_CENTRAL_1)
                        .build()
        );

        // Create the connection.
        SQSConnection connection = connectionFactory.createConnection();

        // Create the nontransacted session with AUTO_ACKNOWLEDGE mode
        Session session = connection.createSession(false, Session.AUTO_ACKNOWLEDGE);

        // Create a queue identity and specify the queue name to the session. Create a consumer for the 'elo-add-game'
        MessageConsumer consumer = session.createConsumer(session.createQueue("elo-add-game"));

        // Start receiving incoming messages
        connection.start();

        List<Message> messages = new ArrayList<>();

        try {
            // Receive a message from 'MyQueue' and wait up to 1 second
            for (int i = 0; i < 5; i++) {
                messages.add(consumer.receive(1000));
            }
        } finally {
            connection.close();
        }

        // Cast the received message as TextMessage and display the text
        for (Message message : messages) {
            if (message != null) {
                System.out.println("Received: " + ((TextMessage) message).getText());
            }
        }
    }
```