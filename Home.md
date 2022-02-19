
The app supports multiple chat rooms and multiple users
The Chat Rooms and User should exist on the DB as a pre-requisite

Setup:
RabbitMQ and ErLang must be installed

* https://www.rabbitmq.com/install-windows.html#installer
* https://erlang.org/download/otp_win64_24.2.1.exe

The application was developed using Visual Studio 2019 (Framework 4.8)

SQL Server must be installed to store the DB

A Database called "ChatData" should exist on the local instance

There is a Connection String on the web app's web.config called ChatDataEntities that can be edited to connect to your DB

The following script can be used to generate the Tables and test room and user information prior to execution
[https://github.com/leogranata/Chat-Application-Challenge/blob/master/SQLServerSetupScript.sql](https://github.com/leogranata/Chat-Application-Challenge/blob/master/SQLServerSetupScript.sql)

Upon Execution, the first screen will ask for login

![image](https://user-images.githubusercontent.com/1878577/154783601-364bbbb4-cdc1-4e3f-9d35-ccbb65a1ae63.png)

After login, the initial screen will show the available channels and will show the current User on the top left corner

![image](https://user-images.githubusercontent.com/1878577/154783636-94eb5b5a-b017-46db-8d06-2fd21155adff.png)

After selecting a channel, it will display a list of users connected to that channel for information purposes and also the input box to send messages is going to be enabled.

![image](https://user-images.githubusercontent.com/1878577/154783697-c14a3fa7-94a0-4b4f-aa9e-995dfeb22564.png)

To test it you have to type on the input box and press "send" or ENTER

All other users will see the message.

The messages are kept and displayed always (last 50)

Your current channel can be switched to another one at any time.

It implements a BOT that can be called to get Stock Market Quotes using the following command

/stock=SYMBOL

E.g: /stock=AMZN.US<br>
should return from the Bot:<br>
Stock Bot: AMZN.US quote is $3052.03 per share<br><br>

Thanks for reading

****