add dependency:
```
        <dependency>
            <groupId>com.amazonaws</groupId>
            <artifactId>amazon-sqs-java-messaging-lib</artifactId>
            <version>1.0.8</version>
            <type>jar</type>
        </dependency>
```
WITH JMS:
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
WITH AWS LIB:
```
    public static void main(String[] args) {
        String SQS_URL = "<SQS URL>";

        AWSCredentials credentials = new BasicAWSCredentials(
                "<API>",
                "<KEY>"
        );

        //Create SQS Client
        AmazonSQS sqs = AmazonSQSClientBuilder.standard()
                .withCredentials(new AWSStaticCredentialsProvider(credentials))
                .withRegion(Regions.EU_CENTRAL_1)
                .build();

        ReceiveMessageRequest receive_request = new ReceiveMessageRequest()
                .withQueueUrl(SQS_URL)
                .withWaitTimeSeconds(1);

        GetQueueAttributesRequest getQueueAttributesRequest
                = new GetQueueAttributesRequest(SQS_URL)
                .withAttributeNames("All");
        GetQueueAttributesResult getQueueAttributesResult
                = sqs.getQueueAttributes(getQueueAttributesRequest);
        System.out.println(String.format("The number of messages on the queue: %s",
                getQueueAttributesResult.getAttributes()
                        .get("ApproximateNumberOfMessages")));
        System.out.println(String.format("The number of messages in flight: %s",
                getQueueAttributesResult.getAttributes()
                        .get("ApproximateNumberOfMessagesNotVisible")));

        // Read from queue
        List<Message> messages = sqs.receiveMessage(receive_request).getMessages();

        for (Message message : messages) {
            System.out.println(message.getBody());
            sqs.deleteMessage(new DeleteMessageRequest()
                    .withQueueUrl(SQS_URL)
                    .withReceiptHandle(message.getReceiptHandle()));
        }
    }
```
Get messages until 0
```
        GetQueueAttributesRequest getQueueAttributesRequest = new GetQueueAttributesRequest(SQS_URL).withAttributeNames("All");
        GetQueueAttributesResult getQueueAttributesResult = sqs.getQueueAttributes(getQueueAttributesRequest);
        System.out.printf("The number of messages on the queue: %s%n", getQueueAttributesResult.getAttributes().get("ApproximateNumberOfMessages"));
        System.out.printf("The number of messages in flight: %s%n", getQueueAttributesResult.getAttributes().get("ApproximateNumberOfMessagesNotVisible"));

        int messagesInQueue = Integer.parseInt(getQueueAttributesResult.getAttributes().get("ApproximateNumberOfMessages"));

        while (messagesInQueue > 0) {
            // Read from queue
            List<Message> messages = sqs.receiveMessage(messageRequest).getMessages();

            for (Message message : messages) {
                System.out.println(message.getBody());
                sqs.deleteMessage(new DeleteMessageRequest()
                        .withQueueUrl(SQS_URL)
                        .withReceiptHandle(message.getReceiptHandle()));
            }

            messagesInQueue = Integer.parseInt(sqs.getQueueAttributes(getQueueAttributesRequest).getAttributes().get("ApproximateNumberOfMessages"));
        }
```