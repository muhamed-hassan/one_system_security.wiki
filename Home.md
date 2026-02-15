# Securing frontend channels ([Web](https://en.wikipedia.org/wiki/Front-end_web_development) | [Mobile](https://en.wikipedia.org/wiki/Mobile_app_development)) of the system using Authentication/Authorization mechanisms:

* [Authentication](https://en.wikipedia.org/wiki/Authentication) happens once username/password are sent on the 1st time of interaction with the backend, then it receives a [JWT token](https://en.wikipedia.org/wiki/JSON_Web_Token) along with HTTP-Response.
  - [JWT token](https://en.wikipedia.org/wiki/JSON_Web_Token): has expiration time to drop the user's session based on an acceptable experience from his/her end and shall be determined according to the business requirements during the planning phase which will be used later along with subsequent requests 

* [Authorization](https://en.wikipedia.org/wiki/Authorization) will be implicitly driven via the embedded allowed action according to the defined user's role in the system

***

![pexels-matthew-montrone-230847-1324803](https://github.com/user-attachments/assets/4ff50918-839e-441f-81e2-393fec25a73b)
