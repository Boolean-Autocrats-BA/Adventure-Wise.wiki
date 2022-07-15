# AWS Database Creation!

**If you have not, sign up with [AWS](https://aws.amazon.com/).**

Assuming you have logged in, explore or search for *Amazon RDS*.

This is what you should see at the top:
![image](https://user-images.githubusercontent.com/100092222/178019022-47543d29-8c22-4485-a1d5-09b9193c06b0.png)

Clicking on `Create Database` creates a DB instance, which is what we want. This will take you to a page to setup all of the configurations.
From here, follow this link https://aws.amazon.com/getting-started/hands-on/create-connect-postgresql-db/ but only the "Create PostgreSQL DB Instance.

***NOTE***: Make sure to give your Database a name (Do not confused with the instance name) to be able to easily use the command below.

Connecting to AWS RDS from local CLI:

`psql --host=<db-host-endpoint> --port=5432 --username=<username> --password --dbname=<dbname>`

