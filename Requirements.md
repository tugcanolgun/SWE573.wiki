These are the possible requirements for the project. Although as the details of the project is still not clear, requirements are generalized.

Initial thought of the project is cryptocurrency trends based on twitter chatter.

1. The data must be fetched using Twitter API about the individual coins.
2. Cryptocurrency coins' prices and volumes must be fetched from Bittrex API.
3. The system must analyse the historical prices with the twitter messages along with the new ones.
4. The system must analyse the total market volume and twitter chatter.
5. The frontend must display the results in a user friendly manner.
6. The system must store the used data in a database for not to exceed API fetching limits.

### Languages and libraries
Backend will be written with Python3.6.4 with Django, preferably along with newly introduced channels 2.0 features.
Frontend will be written with Chart.js and Bootstrap.