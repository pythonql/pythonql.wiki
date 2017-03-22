# What are Event Logs and why do I care?

Event log data models are becoming more common these days for a number of reasons. They are really the easiest and most error-prone way to record all the relevant data from different processes, including business processes. Take Customer Journeys data from an online retailer as an example of Event Logs: they include user's behaviour on the web site, his interaction with the recommendation engines, the shopping cart, etc. Then the order is shipped and received by the user and the user may leave a review of the site and come back for another shopping experience. All the different business processes and systems involved are better positioned to log the relevant information right when they are executed.

If you build separate systems with their own data stores instead and try to integrate them later in order to analyze and process the data, you will be risking losing important information and introducing inconsistencies into the global dataset.

However, when your data about a customer is a stream of heterogenous events from different subsystems and business processes, querying this data can become a serious problem. For example its easy to store this type of data in an SQL database, but formulating analytical queries over such data can become a nightmare and a lot of them will end up being so inefficient that they will be impractical. So here is where PythonQL with its ability to work with nested data models comes to the rescue.

# What does the data look like?
Event log data can be stored as relational or XML or even JSON data. The actual format doesn't matter that much, the issues of going from one format to another are rather trivial, compared to the difficulties one might encounter actually querying these data sets. So usually you would have a different schema for each different event type. In a relational database each different event type could have its own table, in JSON or XML storage they could all live in a single collection.

Let's focus on the logical part of the data and highlight the challenges that we'll face processing this data. We can model the data as if its already in Python's memory with the named tuples. So let take an artificial case from banking, where we focus on customer facing business processes and mix in a little bit of banks internal business processes. So we'll be interested in the following events:

* Customer opening an account with the bank
* Customer depositing/withdrawing money
* Customer applying for a loan
* Bank approving a loan
* Bank paying out a loan
* Customer making a repayment on a loan
* Bank's collection department contacting customer
* Customer closing an account with the bank

So lets do a few examples of different events. Let's start with customers opening up accounts.
When opening their accounts, customers provide their personal data, we include it in the events.
Let's define the named tuples for the open account events and the client data and client address
fields.

```python
from collections import namedtuple
from datetime import date

open_account = namedtuple('open',['event_name','client_id','date','client_data'])
client_data = namedtuple('client_data',['firstName','lastName','birthdate','address'])
address = namedtuple('address',['street','city','state','zip'])

e_1 = open_account('open', 1, date(2015,1,16), 
                     client_data('John', 'Smith', date(1968,12,5),
                          address('10 Main st.','Austin','TX',81234)))
e_2 = open_account('open', 2, date(2015,5,23), 
                     client_data('Mike', 'Leery', date(1974,8,29),
                          address('1043 Grand','San Francisco','CA',90841)))
```

We have created two open account events _e_1_ and _e_2_. All our events will have an _event_name_ field which
signifies the type of event we are dealing with, a _client_id_ and a _date_ field.

# What types of queries are there?

## Basic reporting queries

## Complex ad-hoc queries

## Process mining queries

# How would the overall architecture look like?