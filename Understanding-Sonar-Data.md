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

After changes, goals and options will have like below. Grey background color indicates additional thing we added in normal maven goals and options. Green background is for arguments we took from Sonar post-build configuration.

            mvn clean install -Poracle -Dmaven.test.skip=true 
            sonar:sonar  -Dsonar.forceAnalysis=true -Dsonar.jdbc.url=<sonar 2 jdbc url> -Dsonar.jdbc.driver= <sonar 2 jdbc driver>
         -Dsonar.jdbc.username=<sonar 2 jdbc username> -Dsonar.jdbc.password=<sonar 2 jdbc password>
         -Dsonar.host.url=<sonar 2 jdbc host url> -Dsonar.profile=<xyz Profile>
         -Dsonar.branch=<xyz Branch> -DMAVEN_OPTS="-Xms512M -Xmx1024M" 
          -Dsonar.exclusions= "net/**/ImexXmlIterator.java,net/**/ImexUnmarshaller.java,net/**/ImexMarshaller.java" 


