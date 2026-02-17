![ERD - 1 System Boundary (Authentication - Authorization)](https://github.com/user-attachments/assets/86c89d14-ebb7-4e30-a6bc-b6762d6827bb)

# Notes:

* This model works well with our lives needs like governmental services, banks, and similar systems where you collect username/password from frontend channels (WEB or MOBILE) then you exchange it with JWT who has certain useful characteristics.

* Registration of end users occurs via employees of an internal system (Example: governmental entity like university who has end users like students, grads, … etc). Note there are some other technologies designed for stable estimated load not like java technologies (high fluctuated load over time), so choose other suitable technologies for that purpose of internal system (don't pick up a garbage outside universities worldwide, just choose what is delivered inside because its trusted and verified via our societies worldwide), then do a proper integration between them.

# Relationships hints:

* A user is classified into multiple types (system actor) like user_a and user_b.

* System actor has certain authorization level (granted authority) which means he/she is authorized to interact with certain UI (WEB or MOBILE) screens hence backend REST endpoints (configured via code later).

* UI screens are classified into 2 types (WEB or MOBILE).

***

# SQL scripts are under `db` folder:

* Fill the db-skeleton with `schema.sql` 

* Initialize the data with `init-data.sql`

***

[Contract](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/core/userdetails/UserDetails.html) of `user` table from [spring-security project](https://en.wikipedia.org/wiki/Spring_Security).
