# Week 1-4 | _1-7/10/2017_
## Project planning
***
* Architecture plan
* Technological research
* Project proposal presentation 

# Week 5 | _8-14/10/2017_
## Netflix Cloud setup
***
* Set up Eureka discovery Service
* Set up Zuul Proxy Service
* Create AWS Linux instances for Eureka and Zuul
* Dockerize Eureka and Zuul
* Create Wiki for Docker

# Week 6 | _15-21/10/2017_
## Netflix Cloud setup continue
***
* Re-configure Eureka. Problems with renewals and threshold
* Document Netflix Cloud technologies
* Create simple micro service to test Eureka and Zuul
* Start thinking about services security
* Docker databases test run

# Week 7 | _22-28/10/2017_
## Registration
***
* Create simple registration service
* Connect Neo4j database to registration service
* Connect Mongo database to (Profile) service
* Add sample data to database
* Subscribe to Eureka
* Route registration service to Zuul
* Query database through Zuul gateway
* ~~Find a way to open a port locally (for programming process)~~
***


# Week 8-9 | _29/10-15/11/2017_
## Authentication and User Verification
***
* Document problems and solutions to it from last week
* Verify registered user by email and activate account
   1. Create a token and persist to database
   2. Relate token to a newly registered user
   3. Create end-point that accepts token verification requests. Token should be placed as a path variable in URL.
   4. Check if token from request URL exist in database. If not, send exception.
   5. Make sure that token can be validated only if it is not expired. If expired, send exception.
   6. If token match and not expired, enable related user.
   7. Add email service to send token link to a user email account

* Deal with user uniqueness on registration (email / username)
* Find a way to secure Spring Cloud globally
* 

# Week 10 | _15/11/2017_
## Profile Service
***
* Build a service that handles profile related requests
* Querying, editing, adding, removing profile properties




