# Server
## Change the database structure
* Add a Flyway script in the folder `src/main/resources/db/migration` (naming convention: `V<INDEX>__description.sql`)
* Use one of the available run configurations (e.g., `rebuild DB & generate jOOQ code`) to generate the jOOQ classes
  * A local database (Docker) needs to be running
