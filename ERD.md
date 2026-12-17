
![ERD](https://github.com/user-attachments/assets/11ee2e9e-68f7-4805-ba33-2abac549de7f)

***

# Notes:

* This model works well with our life needs like governmental services, banks, and similar systems where you collect username/password from frontend channels (WEB or MOBILE) then you exchange it with `jwtToken` that will has certain useful characteristics later.

* Registration of end users occurs via employees of an internal system (Example: governmental entity like university who has end users like students, grads, … etc). Note there are some other technologies designed for stable estimated load not like java technologies (high fluctuated load over time), so choose other suitable technologies for that purpose of internal system (don't pick up a garbage outside universities worldwide, just choose what is delivered inside because its trusted and verified via our societies worldwide), then do a proper integration between them.

# Relationships hints:

* A user is classified into multiple types (system actor) like user_a and user_b in this example.

* System actor:
  - represents the types of users that will interact with the developed system as student, professor, ..., etc.
  - has certain authorization level (granted authority) which means he/she is authorized to interact with certain UI (WEB or MOBILE) screens hence backend REST endpoints (configured via code later).
