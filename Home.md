<h1> General philosophy of the script </h1>
Even if i am a great fan of OOP, majority of the script are in classic procedural to be faster. A large part of the code could be re-code in OOP if needed but the goal is to have a basis to start learning algorithm as you know this is project is fully linked with our coaching method. Then it's a real framework running for real with a real company behind with a lot of money playing with but developed as simple as we can to allow beginners to enter in the dance. We will during the month of may 2016 release step by step all the software then don't be afraid to have incomplete part from now until the end of june 2016 when all code will be there.

We start with basis. First, you need to be aware of :

- What is metatrader. It's a trading software very popular. Just look how to use the MQ4 with it. This script in the metatrader folder /mql , on *.mq4 will send orders and history to the databases. It's a very brutal script which is really sending "ALL" to the DB without thinking a lot to what we do : the sort will be done on the server side as with lighttpd/php in fast cgi, you can absorb a lot without any problem then we deported the load problem to the DB server on this case to not loose any signals.

<h2> Manage the Injector </h2>

The injector is the part of the script which will :

 - Insert all the trades sent by the expert advisor (or Robo-Advisor) from Metatrader 4.
 - Check the portfolio of the users done thanks to the /newihm part and send the signals to "journal" in the DB for each users. The journal will be taken by a cron to be sent to the customer's trading account.

You will a lot of fragility of the system and we will discuss of that why we made this choices. To discuss the fragility of the system. just come to the meetup we will organize around this apps.