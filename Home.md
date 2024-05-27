# Summary
**Kitchensink-quarkus** project showcases migration of [kitchensink](https://github.com/jboss-developer/jboss-eap-quickstarts/tree/8.0.x/kitchensink) Red Hat JBoss Enterprise Application based on [H2 Database](https://h2database.com/) to [Quarkus](https://quarkus.io/) platform leveraging [MongoDB](https://www.mongodb.com/).

# Modernization Feasibility
Original application uses set of technologies that require efforts in addition to simple 'lift and shift'. This ranges from simple module update to partial code rewriting. Table below outlines the result of research of modules to replace original:

| Original Module | Alternative for Quarkus | Risk/effort |
| -------- | -------- | -------- |
| CDI/EJB  | [Quarkus CDI](https://quarkus.io/guides/cdi-reference)     | Low risk / effort     |
| JSF      | [Quarkus MyFaces](https://myfaces.apache.org/#/coregettingstarted?id=quarkus)     | High risk / effort due to contexts and JSF CDI beans |
| JPA      | [MongoDB with Panache](https://quarkus.io/guides/mongodb-panache)     | Low risk / medium efforts. Data access layer needs update    |
| Database migration with Hibernate| [Liquibase](https://quarkus.io/guides/liquibase-mongodb) (originally [Flyway](https://quarkus.io/guides/flyway)) | Medium risk / low effort |
| JAX-RS | [Quarkus REST](https://quarkus.io/guides/rest) | Low risk / effort |
| Arquillian | [Quarkus JUnit5](https://quarkus.io/guides/getting-started-testing) | Low risk / medium effort |

# Modernization Plan

TBD

# Implementation and Key challenges

TBD

# Results

TBD
