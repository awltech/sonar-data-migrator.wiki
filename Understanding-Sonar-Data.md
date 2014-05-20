# What is Sonar Data
When we analyze source code with static analysis tool like sonar, we get some statistic which sonar provides on dashboard.

![Sonar Dashboard](Sonar Dashboard.png)

Above dashboard gives you all static data, means you can generate same statistic as long as your code is same and no mater on which sonar server you generate this report.  This means if you maintain same DB state and other configuration (used during JUnit execution), same profile with same rules (used for analyzing sonar issues (violations)) and same code (for other statistics like LOC, classes etc.), you can easily obtain same report on another sonar server. So nothing to do to obtain this data if you just send analysis on another sonar server.

Then what is the data we need to migrate when we change sonar server?

Once you analyze report with sonar, there are some data we manually add to this report. This includes

1.	Marking sonar issues as False positive
2.	Adding comment to issue
3.	Adding action plan
4.	Assign issue to any action plan
5.	Assign issue to any user
6.	Changing severity of issue manually (different than defined by rule)
7.	Changing Issue status (Confirmed, Resolved, Reopened)

Besides that there are users who are registered on sonar and associated with comments, issues etc. Migrating data also require migration of these users. The Sonar data migrator tool takes care of all these data.

![Sonar Data](Sonar Data.png)

# Prerequisite

As mentioned earlier, static data which is displayed on sonar dashboard can be generated any points of time with same code. So target of the tool is not to migrate issues (violations) itself. This tool targets to migrate manual data (issue history) associated with issue (violations). In order to migrate data for any sonar issue, we need to have same issue raised at both sonar instance with same rule and on same line.

In order to achieve this, we have 2 ways

## With Command Line

1.	Do maven build

			mvn clean install -Poracle -Dmaven.test.skip=true
Not necessary to run install goal, you can just run compile goal also as we just need to make sure code compiles. JUnit result can anyway generated again on new server so no need to run test phase too.

2.	Run sonar analysis for old server

			mvn sonar:sonar -Dsonar.profile=<xyz Profile> -Dsonar.branch=<xyz Branch> -Dsonar.forceAnalysis=true
           -Dsonar.jdbc.url=<sonar 1 jdbc url> -Dsonar.jdbc.driver= <sonar 1 jdbc driver> -Dsonar.jdbc.username=<sonar 1 jdbc username> 
           -Dsonar.jdbc.password=<sonar 1 jdbc password> -Dsonar.host.url=<sonar 1 jdbc host url>

3.	Run sonar analysis for new server (on same built code)

		       mvn sonar:sonar -Dsonar.profile=<xyz Profile> -Dsonar.branch=<xyz Branch> -Dsonar.forceAnalysis=true
             -Dsonar.jdbc.url=<sonar 2 jdbc url> -Dsonar.jdbc.driver= <sonar 2 jdbc driver> -Dsonar.jdbc.username=<sonar 2 jdbc username>
              -Dsonar.jdbc.password=<sonar 2 jdbc password> -Dsonar.host.url=<sonar 2 jdbc host url>


## With Jenkins Job

In Jenkins, Sonar is added as Post-build Action. However, due to restriction at Jenkins, you can't add 2 sonar under this section. So we need to use work around.

1.	Use one sonar server (preferably new server) as post build action.
2.	Add sonar:sonar goal as part of normal maven goals and add same argument value as you used as part of post-build configuration (Branch name, MAVEN_OPTS and Additional properties) + all old sonar server specific details (e.g. db username,host etc.). This will effectively prepare same command which is executed via post-build action but for report on old sonar server.

![Jenkins Settings](Jenkins Settings.png)

After changes, goals and options will have like below. Here 2nd & 3rd lines are additional thing we added in normal maven goals and options. 4th & 5th lines are for arguments we took from Sonar post-build configuration.

          mvn clean install -Poracle -Dmaven.test.skip=true 
          sonar:sonar  -Dsonar.forceAnalysis=true -Dsonar.jdbc.url=<sonar 2 jdbc url> -Dsonar.jdbc.driver= <sonar 2 jdbc driver>
         -Dsonar.jdbc.username=<sonar 2 jdbc username> -Dsonar.jdbc.password=<sonar 2 jdbc password> -Dsonar.host.url=<sonar 2 jdbc host url>
         -Dsonar.profile=<xyz Profile> -Dsonar.branch=<xyz Branch> -DMAVEN_OPTS="-Xms512M -Xmx1024M" 
         -Dsonar.exclusions= "<some exclusions>" 


![Pre step - before chnages](Pre step - before.png)

![Pre step - after chnages](Pre step - after.png)

Now when you run this job, it will first execute normal maven build task and then run sonar analysis on old sonar server. After that with the same code it will again run sonar analysis on new sonar server as part of post-build action. This way we will be able to run sonar analysis on 2 different sonar server with same code as code checkout will happen just once in beginning of job.  You don't need to worry if JUnit statistics are different due to 2 times sonar execution as correct statistic can be generated later again on new sonar instance (alternatively pass argument -Dsonar.dynamicAnalysis=reuseReports).

## Verify data

Once we have sonar analysis report available on both the places, make sure that its same. Mainly comparing lines of code and total issues should be enough. Note that for old sonar report total issues would be issues you see on dashboard + false positive you see under reviews tab.

![Result before](Result before.png)

![Result after](Result after.png)

If you find that lines of code and total number of issues are same then it means now you already have correct report available on new sonar server and you are ready for data migration.

Note that while you start with data migration, new analysis should not start on any sonar server which may potentially create differences between 2 reports.

# Using Sonar Data Migration tool

## Basic Configuration

When you extract Data migrator tool zip file, you will see below structure. 

![Zip Layout](Layout.png)

The sonar data migrator tool need first setup of source and target sonar database and need some temp table created on target database for tracking migrated data.

### Database configuration

* sourceDriver: JDBC Driver class for source sonar database e.g. for oracle oracle.jdbc.driver.OracleDriver
for postgres org.postgresql.Driver 
* sourceConnectionString: JDBC connection string for source sonar database. e.g. for oracle jdbc:oracle:thin:@localhost:1521/xe for postgres jdbc:postgresql://localhost:5432/sonar_new
* sourceUserName: DB username for source sonar database
* sourcePassword: DB password for source sonar database
* targetDriver: JDBC Driver class for target sonar database
* targetConnectionString: JDBC connection string for target sonar database
* targetUserName: DB username for target sonar database
* targetPassword: DB password for target sonar database

### Target database initialization

In order to track migrated data and allow resume functionality, some tables needed to be available on target sonar database. Execute init.sql file on target database to create those tables. You can drop them and recreate again on every new report migration or you may continue with same tables for all migration. However, you should not drop them till all data for any sonar report is migrated.

### Script update

There are readymade scripts for windows and linux environment available to execute tool. You might need to configure full path for java executable in case it is not defined in PATH environment variable.

**Windows**

       java -classpath .;sonar-data-migrator-1.0.0.jar com.worldline.awltech.sonar.SonarMigrationUtil %1 %2

**Linux**

      java -classpath .:sonar-data-migrator-1.0.0.jar com.worldline.awltech.sonar.SonarMigrationUtil $1 $2

## Running tool

Once setup is done, run the tool by calling script. If you run without passing any argument, it will show you usage message.

        Usage: java -classpath .;sonar-db-migration-<version>.jar com.worldline.awltech.sonar.SonarMigrationUtil <migration Type either users/data> <project key> 
        OR
        Usage: ./script.sh <migration Type either users/data> <project key>

There are basically 2 arguments

1.	Run the bat/sh script passing users as argument for migration of users. This is required only one time as it will migrate all users from old sonar server to new sonar server. 
2.	Run the bat/sh script passing data as first argument and project key as per "Key" value in sonar report as second argument. If key is not passed, it will work for all projects in db (after confirmation).

![Sonar Project Info](Sonar Project Info.png)

e.g. 

        [www@myserver /home/user]$ ./script.sh users

and

        [www@myserver /home/user]$ ./script.sh data com.worldline.awltech:myBranch

Note that script is idempotent meaning that running it multiple times doesn't create any issue as data already migrated won't migrate again. 

All logs are by default generated under logs folder. It can be configured under log4j.xml file provided in zip.

### Verify Report

Once sonar data migration tools run successfully, new sonar server data will be updated. However, the sonar dashboard will still refer old data, even after refresh. This is because, the statistic shown on dashboard is calculated only during analysis and it's not dynamic data. In order to get updated data, you need to run sonar analysis again on new sonar server. It is ok if by this time code is changed. On running fresh analysis, sonar will consider all false positives we have marked during data migration and you can see updated dashboard.

**Now you have new sonar server ready for your project and can continue analysis on it.**
