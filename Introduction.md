## Ideas 

# The bot should not be Microsoft bot framework dependent 
- The idea is we need a core framework of our own which is used in Microsoft Bot Framework.
- For Example, when you receive a chat request you may process it with LUIS and identify the intent which will be part of Microsoft Bot Framework but the process happens in the intent is to be handled by Binaryway core framework. It takes some data and should be able to process it and give the results for Microsoft Bot Framework. 
- If we follow this pattern we should be able to support other bot frameworks like facebook, IBM etc. 

# Database Connectivity 
- Since this is analytics related bot we need to interact with the database to get some information and compute aggregations on it to get the final results. 
- Create a Database framework which takes the connection to any database and processes the request. pretty much like an API. 