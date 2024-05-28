# Server
## Change the database structure
* Add a Flyway script in the folder `src/main/resources/db/migration` (naming convention: `V<INDEX>__description.sql`)
* Use one of the available run configurations (e.g., `rebuild DB & generate jOOQ code`) to generate the jOOQ classes
  * A local database (Docker) needs to be running

## Generate TypeScript DTO
* See `typescript-generator-maven-plugin` in the pom.xml
* All classes ending in DTO will be taken
* Make sure you annotate the fields with `@NotNull` so it is also marked in the TypeScript version as non-null
* Use the available run configuration (`generate TypeScript`) - make sure you compile the project beforehand
* The generate file can be found here: `src/main/webapp/app/rest.ts`
* This file must be copied to all the applications using it (search for the `rest.ts`)