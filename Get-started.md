# Get started

Here is a quick guide on how to get started with mULti4J.

1. [Install mULti4J](https://github.com/MAXOUXAX/mULti4J/wiki/Installation)
2. Create a MultiClient instance from a MultiConfig instance

```java
// First step is to create the config instance:
// You can either create a config with hard coded credentials
MultiConfig config = new MultiConfig();
config.setUsername("USERNAME HERE");
config.setPassword("PASSWORD HERE");

// or load it from a .yml file
String configPath = new URI(getClass().getClassLoader().getResource("multi4j-config.yml").toString()).getPath();
MultiConfig config = MultiConfig.loadConfig(configPath);

// Then you can create a client using the builder
MultiClient multiClient = new MultiClient.Builder().withMultiConfig(config).build();
```

3. Connect to the Multi API

```java
multiClient.connect(); // throws MultiLoginException
```

4. Use the MultiClient instance

```java
// You can either make a GQL Request manually by

// creating the GQL JSON object
JSONObject jsonObject = new JSONObject("""
                {"operationName":"factuel","variables":{},"query":"query factuel {\\n  news {\\n    title\\n    image\\n    date\\n    description\\n    link\\n    __typename\\n  }\\n}\\n"}
                """);

// and getting a JSONObject as a response
JSONObject response = multiClient.makeGQLRequest(jsonObject);

// or use one of the helpers available, like the schedule helper
// here, we are getting the schedule for the 30/01/2023
// be aware, month is zero-based, meaning december is 11 and january is 0
GregorianCalendar gregorianCalendar = new GregorianCalendar(2023, 0, 30);
ZonedDateTime date = gregorianCalendar.toZonedDateTime();
gregorianCalendar.add(Calendar.HOUR, 23);
ZonedDateTime midnight = gregorianCalendar.toZonedDateTime();
MultiHelper.getUnivSchedule(multiClient, date, midnight)
```