Original form of [**Authorization header**](https://datatracker.ietf.org/doc/html/rfc9110#name-authorization) from the HTTP-Response is `Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjcyMTMyMDg1LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.QXZULySeU0P449dZj-NuyoJoTnvsA1M7240CQOEYpXuSwO9uu9Cj0W4JCIRa_rwfvszEKIdqYigjk-gbgAacOQ`

The used form shall remove this segment `Authorization: Bearer ` before usage like below Java code example:

```
String jwtToken = "eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjcyMTMyMDg1LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.QXZULySeU0P449dZj-NuyoJoTnvsA1M7240CQOEYpXuSwO9uu9Cj0W4JCIRa_rwfvszEKIdqYigjk-gbgAacOQ";
		
String payload = jwtToken.split("\\.")[1];
		
java.util.Base64.Decoder decoder = java.util.Base64.getUrlDecoder();
String decodedPayload = new String(decoder.decode(payload));
System.out.println("> decodedPayload => " + decodedPayload);
		
com.fasterxml.jackson.databind.ObjectMapper mapper = new com.fasterxml.jackson.databind.ObjectMapper();
com.fasterxml.jackson.databind.node.ObjectNode decodedPayloadNode = mapper.readValue(decodedPayload, com.fasterxml.jackson.databind.node.ObjectNode.class);
		
com.fasterxml.jackson.databind.JsonNode decodedRolNode = decodedPayloadNode.get("rol");
Iterator<com.fasterxml.jackson.databind.JsonNode> iterator = decodedRolNode.elements();
List<String> accessibleUiScreens = new ArrayList<String>();
while (iterator.hasNext()) {
     com.fasterxml.jackson.databind.JsonNode currentElement = iterator.next();
     accessibleUiScreens.add(currentElement.asText());
}
System.out.println("> accessibleUiScreens => " + accessibleUiScreens);
		
com.fasterxml.jackson.databind.JsonNode decodedExpNode = decodedPayloadNode.get("exp");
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

**Used library as a maven dependency:**

![image](https://user-images.githubusercontent.com/17825804/209640599-911f28ec-e994-4ab5-a3d6-d4f944afb0ac.png)

***
***

**Used Java version is 11**

***

### Extras:

This class represents a [**parent client class**](https://github.com/muhamed-hassan/system_integration_poc/blob/master/client_system/src/main/java/poc/integration/clients/BaseClientV2.java) that should be inherited via any class which shall call the backend.

**In action:** `1 parent client class` => `N child client classes`

[Example](https://github.com/muhamed-hassan/system_integration_poc/tree/master/client_system/src/main/java/poc/integration/clients) and note that this one shall add the usage of JWT-Token usage.



