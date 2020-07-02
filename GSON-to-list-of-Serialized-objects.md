    public List<EmailMessage> getMessages() {
        final Response response = given()
                .spec(requestSpec)
                .when()
                .get(Endpoints.MESSAGES, INBOX_ID)
                .then()
                .extract().response();

        final Type userListType = new TypeToken<ArrayList<EmailMessage>>() {
        }.getType();
        return new GsonBuilder().create().fromJson(response.asString(), userListType);
    }