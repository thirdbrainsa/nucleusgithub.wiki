<h1> General philosophy of the script </h1>
Even if i am a great fan of OOP, majority of the script are in classic procedural to be faster. A large part of the code could be re-code in OOP if needed but the goal is to have a basis to start learning algorithm as you know this is project is fully linked with our coaching method. Then it's a real framework running for real with a real company behind with a lot of money playing with but developed as simple as we can to allow beginners to enter in the dance. We will during the month of may 2016 release step by step all the software then don't be afraid to have incomplete part from now until the end of june 2016 when all code will be there.

We start with basis. First, you need to be aware of :

- What is metatrader. It's a trading software very popular. Just look how to use the MQ4 with it. This script in the metatrader folder /mql , on *.mq4 will send orders and history to the databases. It's a very brutal script which is really sending "ALL" to the DB without thinking a lot to what we do : the sort will be done on the server side as with lighttpd/php in fast cgi, you can absorb a lot without any problem then we deported the load problem to the DB server on this case to not loose any signals.

<h2> Manage the Injector </h2>

The injector is the part of the script which will :

 - Insert all the trades sent by the expert advisor (or Robo-Advisor) from Metatrader 4.
 - Check the portfolio of the users done thanks to the /newihm part and send the signals to "journal" in the DB for each users. The journal will be taken by a cron to be sent to the customer's trading account.

You will a lot of fragility of the system and we will discuss of that why we made this choices. To discuss the fragility of the system. just come to the meetup we will organize around this apps.

The OrderSender.MQ4 send the orders which are running to the Database using this call :

> http://localhost/nucleusgithub/injectordb/receive-order-mql.php?cmd=0&instrument=EURUSD&takeprofit=0&stoploss=0&swap=0&openprice=1.13872&timeopen=2016.05.10 19:05:40&profit=-3.9&vpoint=1e-005&digit=5&spread=11&strategy=wolverine

It's a very simple script in MQL which only do a loop to fetch all the trades running and inserting or updating the DB with it.

Then the next key script is receive-order.mql.php on the server side which will take the data and insert them in the DB and also , we will see, make a more complex operation checking if an user have the strategy <strategy> in his portofolio

The script receive-order-mql.php take the variable sent in GET method from the script in Metatrader 4 and insert them into the DB (tradedb) and check if there is this couple strategy/instrument inside a portfolio of a client. If it's the case, the "order" to send the signal to the trading account of the client is sent : the "order" is a registration in journal_php of the order to be sent.