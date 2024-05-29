**Kitchensink-quarkus** project showcases migration of [kitchensink](https://github.com/jboss-developer/jboss-eap-quickstarts/tree/8.0.x/kitchensink) Red Hat JBoss Enterprise Application based on [H2 Database](https://h2database.com/) to [Quarkus](https://quarkus.io/) platform leveraging [MongoDB](https://www.mongodb.com/).

# Modernization Feasibility
The original application uses a set of technologies that require effort in addition to simple 'lift and shift'. This ranges from simple module update to partial code rewriting. The table below outlines the result of research on modules to replace the original:

| Original Module | Alternative for Quarkus | Risk | Effort to migrate |
| -------- | -------- | -------- | -------- |
| CDI/EJB  | [Quarkus CDI](https://quarkus.io/guides/cdi-reference)     | Low risk | Low effort     |
| JSF      | [Quarkus MyFaces](https://myfaces.apache.org/#/coregettingstarted?id=quarkus)     | High risk due to contexts and JSF CDI beans | Medium effort |
| JPA      | [MongoDB with Panache](https://quarkus.io/guides/mongodb-panache)     | Low risk | Medium effors. Data access layer needs an update |
| Database migration with Hibernate| [Liquibase](https://quarkus.io/guides/liquibase-mongodb) (originally [Flyway](https://quarkus.io/guides/flyway)) | Medium risk | Low effort |
| JAX-RS | [Quarkus REST](https://quarkus.io/guides/rest) | Low risk | Low effort |
| Arquillian | [Quarkus JUnit5](https://quarkus.io/guides/getting-started-testing) | Low risk | Medium effort |

# Modernization Plan and Implementation
## Migration approach
This project prioritized cost and risk minimization thus 'big bang' migration approach was taken. This means that in real-world scenario:
- We will set up a test environment for the modernized solution
- Perform code modernisation as described in phases I-VIII below
- Test new solution
- Prepare data migration scripts (out of scope of current project)
- Perform production cutover from the old system to the new one with the full outage of the platform

Code changes were intentionally limited to a minimum to reduce the risk of regression issues. Code smells/anti-patterns were deliberately left in place as is, including inconsistent logging, variable naming, and Exception handling. Java 21 constructions were not introduced for the same reasons.

## Phase I: Data Layer Migration
- Migrate Member.java and MemberRepository.java from Hibernate JPA to Panache with the Hibernate Validator module.
- Replace kitchensink-quickstart-ds.xml, persistence.xml with configuration of quarkus-h2 module in application.properties.

The data access layer is usually isolated and is the layer lots of other layers depend on thus it is a good choice to be the first one to migrate.

https://github.com/ifeelgood/kitchensink-quarkus/commit/092e24c055ff48b312a673ef4a8e0ddb69797d5c
https://github.com/ifeelgood/kitchensink-quarkus/commit/5f480ab728e5b222d760d9327b53228a6e671827

## Phase II: Bean Migration and Compilation
- Replace Stateless beans and JSF beans with Quarkus CDI beans.
- Ensure the application compiles successfully.

Building up on top of the data layer, adding business logic, and getting the code compilation working, can already run some tests at this point.

https://github.com/ifeelgood/kitchensink-quarkus/commit/0a7e3879fec4d4b90bd343178753eae9191b132b

## Phase III: Database Initialization
- Introduce Flyway to initialize the database with DDL and data (import.sql).

Quick win, will give us initial data for early tests.

https://github.com/ifeelgood/kitchensink-quarkus/commit/fde9090bdab6169f804a4f1e60432f554b9f1761#diff-54eeffbae371fcd1398d4ca5e89a1b8118208b7bb2f8ddf55c1aa2f7d98ab136

## Phase IV: View Rendering
- Introduce JSF views and ensure they render correctly.

Migrate the last bit of legacy code and get the application running and rendering the front end making sure that the approach itself is feasible.

https://github.com/ifeelgood/kitchensink-quarkus/commit/6c37198e2d22da25a80a92c33d9eef64a1d4770c

## Phase V: Integration Tests Migration
- Migrate integration tests from Arquilian to Quarkus tests.

Existing integration tests cover the most critical bits, and in a real-world scenario can also cover non-trivial scenarios that failed in the past.

https://github.com/ifeelgood/kitchensink-quarkus/commit/c64ebf12e13ad8560bfba076b6214ba6ef270b8a

## Phase VI: Test Coverage
- Increase test coverage to ensure the application is robust and reliable.

Making sure the code we have migrated is working as expected. Increased coverage will also allow us to do fun experiments like upgrading the major version of a library or migrating the database to MongoDB.

https://github.com/ifeelgood/kitchensink-quarkus/commit/b84e6c8f5540a0ac78390f120d0829e89158eeeb

## Phase VII: Polishing
- Conduct manual testing and fix "that annoying bug".

Making sure that major user journeys are working fine.

https://github.com/ifeelgood/kitchensink-quarkus/commit/430293d37b12df29a80118046bd9d2e4c05e118c

## Phase VIII: Database Migration
- Migrate the solution from H2 to MongoDB

Because it is fun.

https://github.com/ifeelgood/kitchensink-quarkus/commit/9e8080465996abf818257fe413152128d911ec7a

## Bonus
To compare the performance of both solutions a [hyperfoil](https://hyperfoil.io/) benchmark was used in the following setup:  
- 1 CPU@2.1 GHz
- 600 MB RAM
- test: HTTP get of /index.jsf
- test duration 300s

Test results:
- JBoss: 99%ile 20ms @75 TPS
- Quarkus: 99%ile 8ms @175 TPS

# Results

- Leveraging a modern container-first platform
  - Faster boot time: 4s vs 25s
  - Higher throughput: 175 TPS vs 75 TPS per core
  - Lower memory footprint: 350MB vs 512MB
  - Smaller image: 535 MB vs 902 MB
- Increased test coverage: 32% to 91%
- Migrated to MongoDB
- Less code (data access layer simplified and a couple of resource classes removed)