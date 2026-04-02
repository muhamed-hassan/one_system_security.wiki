Original form of [**Authorization header**](https://datatracker.ietf.org/doc/html/rfc9110#name-authorization) from the HTTP-Response is `Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjcyMTMyMDg1LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.QXZULySeU0P449dZj-NuyoJoTnvsA1M7240CQOEYpXuSwO9uu9Cj0W4JCIRa_rwfvszEKIdqYigjk-gbgAacOQ`

The used form shall remove this segment `Authorization: Bearer ` before usage like below Java code example:

```
/*
# Fully qualified names of the used classes:
--------------------------------------------

java.util.ArrayList,
java.util.Base64,
com.fasterxml.jackson.databind.ObjectMapper,
com.fasterxml.jackson.databind.node.ObjectNode,
com.fasterxml.jackson.databind.JsonNode;
*/


String jwtToken = "eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjcyMTMyMDg1LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.QXZULySeU0P449dZj-NuyoJoTnvsA1M7240CQOEYpXuSwO9uu9Cj0W4JCIRa_rwfvszEKIdqYigjk-gbgAacOQ";
		
String payload = jwtToken.split("\\.")[1];
		
Base64.Decoder decoder = Base64.getUrlDecoder();
String decodedPayload = new String(decoder.decode(payload));
System.out.println("> decodedPayload => " + decodedPayload);
		
ObjectMapper mapper = new ObjectMapper();
ObjectNode decodedPayloadNode = mapper.readValue(decodedPayload, ObjectNode.class);
		
JsonNode decodedRolNode = decodedPayloadNode.get("rol");
Iterator<JsonNode> iterator = decodedRolNode.elements();
ArrayList<String> accessibleUiScreens = new ArrayList<String>();
while (iterator.hasNext()) {
     JsonNode currentElement = iterator.next();
     accessibleUiScreens.add(currentElement.asText());
}
System.out.println("> accessibleUiScreens => " + accessibleUiScreens);
		
JsonNode decodedExpNode = decodedPayloadNode.get("exp");
long jwtTokenExpirationTime = decodedExpNode.asInt(); // time in milliseconds (ms)
System.out.println("> jwtTokenExpirationTime => " + jwtTokenExpirationTime);
/* Session period formula:
* =======================
* long sessionPeriod = jwtTokenExpirationTime - System.currentTimeMillis();
*/
```

***

**Output:**

```
> decodedPayload => {"sub":"username_x","exp":1672132085,"rol":["screen_name_x1","screen_name_x2","screen_name_x3"]}

> accessibleUiScreens => [screen_name_x1, screen_name_x2, screen_name_x3]

> jwtTokenExpirationTime => 1672132085
```

***
***

# Used library as a maven dependency:

```
<!-- Source: https://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-databind -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.0.0</version>
</dependency>
```

