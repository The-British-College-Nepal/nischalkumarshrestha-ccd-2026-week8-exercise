# Week 8 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `calculator-api-1.0.0.jar` to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Nischal Kumar Shrestha
- **Student ID:** c7576168
- **AWS Region:** us-east-1
- **Elastic Beanstalk URL:** http://ccd-week8-calculator-env.eba-qwwr6xrp.us-east-1.elasticbeanstalk.com
- **POST `/api/calculate` Tested:** Yes — `POST /api/calculate` returned HTTP `201` (`{"operation":"multiply","a":9.0,"b":6.0,"result":54.0,...}` and `{"operation":"power","a":3.0,"b":4.0,"result":81.0,...}`) and HTTP `400` (`{"error":"Cannot divide by zero"}`) on divide-by-zero.
- **Cleanup Confirmed (EB Environment Terminated):** Yes (terminated `ccd-week8-calculator-env` / `e-62xpupsmjy`, confirmed EC2 instance `i-05f85ffdd87c329c9` `terminated`, deleted S3 JAR bundle and EB application `ccd-week8-calculator-api`).

## Reflection & Observations
1. `GET /api/{operation}` is an idempotent read/query operation: calling `GET /api/add?a=20&b=4` computes and returns `24.0` without mutating server state, so repeating the request produces the same result and leaves history unchanged. By contrast, `POST /api/calculate` mutates server-side state by computing the result and appending a `CalculationResponse` entry to the in-memory `history` list, so repeated `POST` calls create new entries observable via `GET /api/history`.
2. Running `RestApiClient` (`java.net.http.HttpClient`) against `http://ccd-week8-calculator-env.eba-qwwr6xrp.us-east-1.elasticbeanstalk.com` produced:
   - `POST /api/calculate [201] -> {"operation":"multiply","a":9.0,"b":6.0,"result":54.0,"timestamp":"2026-12-19T12:07:07.509071689Z"}`
   - `GET  /api/history   [200] -> [{"operation":"multiply","a":9.0,"b":6.0,"result":54.0,"timestamp":"2026-12-19T12:07:07.509071689Z"}]`
   - `POST /api/calculate [201] -> {"operation":"power","a":3.0,"b":4.0,"result":81.0,"timestamp":"2026-12-19T12:07:09.595789394Z"}`
   - `GET  /api/history   [200] -> [{"operation":"multiply","a":9.0,"b":6.0,"result":54.0,...},{"operation":"power","a":3.0,"b":4.0,"result":81.0,...}]`
   - `POST /api/calculate [400] -> {"error":"Cannot divide by zero"}`
3. HTTP status codes express exact API semantics so REST clients can handle outcomes without guessing: `200 OK` indicates a successful query or state retrieval/clear (`GET /api/{operation}`, `GET /api/history`, `DELETE /api/history`), `201 Created` confirms a new history resource was created by `POST /api/calculate`, and `400 Bad Request` signals a client input error (such as division by zero or an unknown operation) with a JSON `error` message.
4. Locally, `JAVA_HOME` had to be pointed to Amazon Corretto 21 (`jdk21.0.13_1`) instead of the default JDK 17 to satisfy `<java.version>21</java.version>` in `pom.xml`. On AWS Elastic Beanstalk (`64bit Amazon Linux 2023 v4.14.8 running Corretto 21`), AWS Academy Learner Lab requires using the pre-provisioned `LabRole` service role and `LabInstanceProfile` rather than creating new IAM roles; with those configured and `server.port=${PORT:5000}` set, Elastic Beanstalk detected `calculator-api-1.0.0.jar`, generated a `Procfile`, and reached `Status: Ready` / `Health: Green` (`Ok`).
5. After testing, `ccd-week8-calculator-env` (`e-62xpupsmjy`) was terminated with `TerminateResources=True`, the S3 application bundle was deleted, and `ccd-week8-calculator-api` was deleted. Verification via AWS Elastic Beanstalk and EC2 APIs confirmed `Env Status: Terminated`, zero active EB environments/applications, and EC2 instance `i-05f85ffdd87c329c9` in the `terminated` state.
