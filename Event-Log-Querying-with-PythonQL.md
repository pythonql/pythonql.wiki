# What are Event Logs and why do I care?

Event log data models are becoming more common these days for a number of reasons. They are really the easiest and most error-prone way to record all the relevant data from different processes, including business processes. Take Customer Journeys data from an online retailer as an example of Event Logs: they include user's behaviour on the web site, his interaction with the recommendation engines, the shopping cart, etc. Then the order is shipped and received by the user and the user may leave a review of the site and come back for another shopping experience. All the different business processes and systems involved are better positioned to log the relevant information right when they are executed.

If you build separate systems with their own data stores instead and try to integrate them later in order to analyze and process the data, you will be risking losing important information and introducing inconsistencies into the global dataset.

However, when your data about a customer is a stream of heterogenous events from different subsystems and business processes, querying this data can become a serious problem. For example its easy to store this type of data in an SQL database, but formulating analytical queries over such data can become a nightmare and a lot of them will end up being so inefficient that they will be impractical. So here is where PythonQL with its ability to work with nested data models comes to the rescue.

# What does the data look like?

# What types of queries are there?

## Basic reporting queries

## Complex ad-hoc queries

## Process mining queries

# How would the overall architecture look like?