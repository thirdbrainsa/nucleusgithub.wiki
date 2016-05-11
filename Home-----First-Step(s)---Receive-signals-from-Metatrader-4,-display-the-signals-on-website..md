<h1> Start with Nucleus </h1>
<h2> What is Nucleus ? </h2>
The project released is "Nucleus". It's a 6 years project managed by ThirdBrain SA and now by Duviver Inc for the open source aspect.

Nucleus is a financial robo-advisor which buy and sell automatically a lot of financial instrument directly inside your trading account (which is like a classic bank account) respecting your financial goals.

Nucleus is composed of many software called "expert advisors" which are working under Metatrader 4. This is a trading software known by all non professional traders who trade for their own. It's the number one in term of market share.

These softwares send "signals" (means the order to buy, sell, close a position). 

These signals are sent to a database. In our case it's a MYSQL Database.

A website is reading this database to display what advices are given "now" by Nucleus, it's the website 

https://www.thirdbrainfx.com

At left, you see the order to sell and buy, at right, the order to close the position (a position of trading).

You need an account with ThirdBrainFx to register and log in.

In the private zone, you define a goal to nucleus : what i want to gain (For example 100 USD) and the time you want to nucleus to play automatically in your account (for example 3 weeks).

To test this features, you need to have a valid demo account you can open here :
https://www.thirdbrainfx.com/registration/register.php

How Nucleus is working ? How the code is working ? What could be upgraded ? ect...is the project here linked to the Duvivier Inc. Coaching Method.

<h2> General philosophy of the code </h2>
Even if i am a great fan of OOP, majority of the script are in classic procedural to be faster. A large part of the code could be re-code in OOP if needed but the goal is to have a basis to start learning algorithm as you know this is project is fully linked with our coaching method. Then it's a real framework running for real with a real company behind with a lot of money playing with but developed as simple as we can to allow beginners to enter in the dance. We will during the month of may 2016 release step by step all the software then don't be afraid to have incomplete part from now until the end of june 2016 when all code will be there.

<h2> What you need to start </h2>

You need to start a LAMPP Stack (Php / Mysql ). We advice in local with windows XAMPP
https://www.apachefriends.org/index.html

And you need also Metatrader 4 (under Window only sorry or under wine for linux - you need then to emulate window to let it turn - it's not a big deal for info). (For linux : https://www.finfx.fi/en/installing-metatrader-4-ubuntu-linux)

When you have Metatrader 4 + the LAMPP Stack. Take one of the SQL in /database/sql in create the DB linked with.

<h2> Metatrader 4 : installation </h2>
We start with basis. First, you need to be aware of :

What is metatrader. It's a trading software very popular. Just look how to use the MQ4 with it. This script in the metatrader folder /mql , on *.mq4 will send orders and history to the databases. 

It's a very brutal script which is really sending "ALL" to the DB without thinking a lot to what we do : the sort will be done on the server side as with lighttpd/php in fast cgi, you can absorb a lot without any problem then we deported the load problem to the DB server on this case to not loose any signals.

You need to install the 2 EA to one metatrader: OrderSender.mq4 and HistorySender.mq4 and compile them with Metatrader Editor. You can take the metatrader of the broker you want. Just search "Metatrader 4 download" in google.

Check after how to install Metatrader and the EA :
http://www.babypips.com/school/undergraduate/junior-year/how-to-use-metatrader4/mt4-basics-how-to-install-ea.html

Becarefull to open right to Metatrader 4 to send the signals to this settings (in local) (for example, you need to adapt the path to your real path)


>your path/injectordb/receive-order-mql.php
>your path/injectordb/receive-history-mql.php<

If you install XAMPP it would be http://localhost/nucleusgithub/injectordb/receive-order-mql.php

You have help here :
http://www.metatrader4.com/en/trading-platform/help/setup/setup_experts

<h2> Manage the Injector & The display </h2>

If you attach right the 2 EA to the Metatrader 4, you have nothing to do more except change the config.php in /injectordb/ with your connection's data and in /newihm/

Point your browser to /newihm/ and that's all ! it is working : just open and close position on the Metatrader 4 's side. You need to see left and right part of the financial dashboard changed.

To go more in detail (but not need to start)

The injector is the part of the script which will :

 - Insert all the trades sent by the expert advisor (or Robo-Advisor) from Metatrader 4.
 - Check the portfolio of the users done thanks to the /newihm part and send the signals to "journal" in the DB for each users. The journal will be taken by a cron to be sent to the customer's trading account.

You will a lot of fragility of the system and we will discuss of that why we made this choices. To discuss the fragility of the system. just come to the meetup we will organize around this apps.

The OrderSender.MQ4 send the orders which are running to the Database using this call :

> http://localhost/nucleusgithub/injectordb/receive-order-mql.php?cmd=0&instrument=EURUSD&takeprofit=0&stoploss=0&swap=0&openprice=1.13872&timeopen=2016.05.10 19:05:40&profit=-3.9&vpoint=1e-005&digit=5&spread=11&strategy=wolverine

It's a very simple script in MQL which only do a loop to fetch all the trades running and inserting or updating the DB with it.

Then the next key script is receive-order.mql.php on the server side which will take the data and insert them in the DB and also , we will see, make a more complex operation checking if an user have the strategy <strategy> in his portofolio

The script receive-order-mql.php take the variable sent in GET method from the script in Metatrader 4 and insert them into the DB (tradedb) and check if there is this couple strategy/instrument inside a portfolio of a client. If it's the case, the "order" to send the signal to the trading account of the client is sent : the "order" is a registration in journal_php of the order to be sent.

Take the SQL with data in the repository, create a database called "mirror" (would be then faster), put the right settings in config.php in /newhim


