Inside tweet directory, there are scripts and separate database for tweets. 


Scripts are explained below:
## run
Script named "run" should be executed in 
```
nohup python3 run.py > log_run.log &
```
log_run.log will only hold the logs regarding nohup function of unix system whereas log_crypto.log, which is created by crypto.py will contain the status of the program.
run script imports crytpo module and runs its functions. 

## crypto
Crypto script contains two classes: CryptoCurrency and Twitter.

### CryptoCurrency
When class is initialized, it connects to the database. 
Class has one public method: run
run gets current 50 most popular currencies from coinmarketcap API and adds it to the database if database doesn't already has that particular currency. It also adds the newly fetched currencies to the global variable ` CURRENCIES `.

### Twitter
When class is initialized, it connects to the database.
Class has one public method: run.
When run is executed, it authenticates twitter user with tokens. The tokens are read from environment variables. If environment variables doesn't exist for given names, it raises an error and terminates.
While iterating over ` CURRENCIES ` list, it fetches 300 twitter messages (without retweets) with hashtag of that currency. It isolates the hyperlinks and writes it to the database.


