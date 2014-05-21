# What is Sonar Data
When we analyze source code with static analysis tool like sonar, we get some statistic which sonar provides on dashboard.

![Sonar Dashboard](https://github.com/awltech/resources/raw/master/sonar-data-migrator/Sonar Dashboard.png)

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

![Sonar Data](https://github.com/awltech/resources/raw/master/sonar-data-migrator/Sonar Data.png)

