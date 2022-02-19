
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
****