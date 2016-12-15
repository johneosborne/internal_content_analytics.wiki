While Confluence provides some built-in analytics, these will not typically give you insights for decision making. They are very high-level summaries that are useful for IT to confirm that the system is running and being used. You'll need to go with either a third-party tool or your own customization to get information that's detailed enough and segmented enough to support decision making.

##Third-Party Confluence Plugins
###Google Analytics Plugin
* For a business that has relatively low needs for data security, this is a great option. Just keep in mind that your internal operational data will be processed by a third party.
* Use classic digital marketing methods to tailor your content to internal "customers".

###Archiving Plugin
* This is a very powerful though simple tool. It generates lists of pages that have not been visited or updated, which helps with archiving (the original intent) and also for understanding the activity on your site.
* Break down visits and freshness by space, and architect spaces to correspond to teams, and you get a way to prioritize effort by team for training in best writing practices.

##Other Third-Party Options
###Piwik
* This open-source tool is a good alternative to Google Analytics, with the significant advantage that it can be run on premises and therefore keeps all of your operational data behind the firewall.
* Integrate Piwik with Confluence by inserting a JavaScript snippet in a root page. Then configure reporting to capture what you need, including potentially the full range of digital marketing tricks, from search data to conversions.
* A caveat is that Piwik doesn't know which Confluence space a page is in, so the data it generates doesn't benefit from the space structure of your site.

##Custom Solutions
###Confluence REST APIs
* The Confluence REST APIs give access to back end data that can be easily incorporated into spreadsheets or other tools. You may find that SQL queries are a quicker way to explore the structure of the database in an early stage of report design, while the REST calls are more efficient for ongoing reporting.

###Confluence Database Queries
* The Confluence database runs on MySQL. To run queries, you can download MySQL Workbench for free from http://www.mysql.com/products/workbench/. You can also query directly from Excel by using [Power Query](https://www.microsoft.com/en-us/download/details.aspx?id=39379&CorrelationId=e492bffc-bd8a-4ece-91de-3fd77fbb46b8). 