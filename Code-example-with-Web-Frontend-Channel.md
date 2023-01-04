Original form from the HTTP-Response is `Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjcyMTMyMDg1LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.QXZULySeU0P449dZj-NuyoJoTnvsA1M7240CQOEYpXuSwO9uu9Cj0W4JCIRa_rwfvszEKIdqYigjk-gbgAacOQ`

The used form shall remove this segment `Authorization: Bearer ` before usage like below code example:

```
		    var jwtToken = 'eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjcyMTMyMDg1LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.QXZULySeU0P449dZj-NuyoJoTnvsA1M7240CQOEYpXuSwO9uu9Cj0W4JCIRa_rwfvszEKIdqYigjk-gbgAacOQ';

                var payload = jwtToken.split('.')[1];
                var decodedPayload = window.atob(payload);
                console.log('> decodedPayload => ' + decodedPayload);
                var decodedPayloadNode = JSON.parse(decodedPayload);

                var decodedRolNode = decodedPayloadNode.rol;
                var accessibleUiScreens = [];
                for (var cursor = 0; cursor < decodedRolNode.length; cursor++) {
                    accessibleUiScreens.push(decodedRolNode[cursor]);
                }
                console.log('> accessibleUiScreens => ' + accessibleUiScreens);

                var decodedExpNode = decodedPayloadNode.exp;
                var jwtTokenExpirationTime = decodedExpNode; // time in milliseconds (ms)
                console.log('> jwtTokenExpirationTime => ' + jwtTokenExpirationTime);
                /* Session period formula:
                 * =======================
                 * var sessionPeriod = jwtTokenExpirationTime - System.currentTimeMillis();
                 */
```

***

**Output:**

![image](https://user-images.githubusercontent.com/17825804/209646941-185a46bc-bf0f-4a88-b0d8-7698b3f48790.png)


