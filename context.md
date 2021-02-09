1. **CRC**. 
  - Class: `Context`
  - Responsibilities:
    - Gives access to all the datsource connectors required to evaluate the rule at hand.
    - Contains cached results of datasource queries.
    - Contains IDs of all the required entities (in order to be able to retrieve their data from datasources).
  - Collaborators:
    - `Connectors` are used to retrieve entity data from various datasources and then extract their required properties.
    - `Cache` is a simple dictionnary-like storage for queries results.
2. **Stereotype and Description**
3. **Knowledge required**
4. **Message protocols (methods)**
5. **Contracts (public and private)**
6. **Events** 