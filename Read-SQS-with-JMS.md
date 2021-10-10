add dependency:
```
        <dependency>
            <groupId>com.amazonaws</groupId>
            <artifactId>aws-java-sdk</artifactId>
            <version>1.12.68</version>
        </dependency>
```
Credentials can be set via CODE or picked by env/Java params/.credentials file  
More info: https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html  
First, there is a need to init SQS and SNS clients:
```
    public final AmazonSQS SQS = AmazonSQSClientBuilder
            .standard()
            .withRegion(Regions.US_WEST_1)
            .build();
    public final AmazonSNS SNS = AmazonSNSClientBuilder
            .standard()
            .withRegion(Regions.US_WEST_1)
            .build();
```
Then call the SQS client to create a new queue (polling interval time as param example)
```
    public String createQueue(String queueName) {
        return SQS.createQueue(new CreateQueueRequest()
                .withQueueName(queueName)
                .addAttributesEntry("ReceiveMessageWaitTimeSeconds", "1")).getQueueUrl();
    }
```
Subscribe new SQS to existing SNS Topic (additionally example sets raw message delivery subscription attribute)
```
    public static String subscribeQueueToTopic(final String queueUrl, final String topicArn) {
        final String subArn = Topics.subscribeQueue(SNS, SQS, topicArn, queueUrl);
        SNS.setSubscriptionAttributes(new SetSubscriptionAttributesRequest()
                .withSubscriptionArn(subArn)
                .withAttributeName("RawMessageDelivery")
                .withAttributeValue("true"));
        return subArn;
    }
```
Clean up by removing queue and unsubscribing from the topic
```
    public void unsubscribeQueueFromTopic(String subscriptionUrl) {
        SNS.unsubscribe(subscriptionUrl);
    }

    public void deleteQueue(String queueUrl) {
        SQS.deleteQueue(new DeleteQueueRequest(queueUrl));
    }
```
To send messages directly to SQS
```
    public void sendMessageToSqs(String queueUrl, String message) {
        SQS.sendMessage(new SendMessageRequest()
                .withQueueUrl(queueUrl)
                .withMessageBody(message));
    }
```
To collect messages from SQS use receiveRequest
```
    public String listen(String queueUrl, int timeout) {
        final Set<String> messages = new HashSet<>();
        final ReceiveMessageRequest receiveRequest = new ReceiveMessageRequest()
                .withQueueUrl(queueUrl)
                .withWaitTimeSeconds(1)
                .withMaxNumberOfMessages(10);

        for (int i = 0; i < timeout; i++) {
            SQS.receiveMessage(receiveRequest).getMessages().forEach(x -> {
                messages.add(x.getBody());
                deleteMessageFromSQS(queueUrl, x);
            });
            if (getMessagesInQueueAmount(queueUrl) == 0 && messages.size() > 0) break;
        }
        return messages.toString();
    }

    private int getMessagesInQueueAmount(String queueUrl) {
        GetQueueAttributesRequest attributesRequest = new GetQueueAttributesRequest(queueUrl)
                .withAttributeNames("All");
        return Integer.parseInt(SQS.getQueueAttributes(attributesRequest).getAttributes().get("ApproximateNumberOfMessages"));
    }

    private void deleteMessageFromSQS(String queueUrl, Message message) {
        SQS.deleteMessage(new DeleteMessageRequest()
                .withQueueUrl(queueUrl)
                .withReceiptHandle(message.getReceiptHandle()));
    }
```
Clean up SQS msg:  
```
    public static String cleanJson(final String input) {
        return input
                .replaceAll("\\[\"", "[")
                .replaceAll("\\\"]", "]")
                .replaceAll("}\",", "},")
                .replaceAll(",\"\\{", ",{")
                .replaceAll("\\\\\"", "\"");
    }
```