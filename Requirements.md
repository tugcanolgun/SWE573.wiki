These are the possible requirements for the project. Although as the details of the project is still not clear, requirements are generalized.

Initial thought of the project is cryptocurrency trends based on twitter chatter.

## Functional Requirements
1. Twitter API will be used to fetch twitter messages.

    1.1. Users will be able to choose a cryptocurrency on the list, upon choosing a portion of the messages related to the cryptocurrency will be shown.
2. Bittrex API will be used to fetch cryptocurrency prices.

    2.1. Users will be able to choose a cryptocurrency on the list, upon choosing the prices will be fetched.

    2.2. Users will be able to choose date range and frequency for the cryptocurrency they choose.
2. Cryptocurrency names will be added to the database manually.
3. The system must analyse the historical prices with the twitter messages along with the new ones.
4. The system must analyse the total market volume and twitter chatter.
5. The frontend must display the results in a user friendly manner.
6. The system must store the used data in a database for not to exceed API fetching limits.

## Non-Functional Requiremens
1. Project must use only free libraries. 
2. Project must include licenses of the libraries as well as its own licenses on production.
3. UI must be scalable.