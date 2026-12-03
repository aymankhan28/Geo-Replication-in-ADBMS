Architecture Components and their functions
1. Users

Users are people who access an application.

For example:
- A customer using a banking application.
- A customer shopping on an e-commerce website.
They send requests such as checking account balances or viewing products.

2. Application Server

The application server acts as a connection between users and databases.

Its responsibilities include:
- Receiving user requests.
- Processing application logic.
- Communicating with databases.
- Returning results to users.
For example, when a customer checks their bank balance, the application server sends the request to an appropriate database.

3. Primary Database – Mumbai

The primary database is the main database in this architecture.

Its responsibilities include:
- Processing write operations.
- Inserting new records.
- Updating existing records.
- Deleting records.
- Sending database changes to replicas.
Example:

A customer updates their mobile number in the Mumbai database.

4. Replica Database – Delhi

A replica database maintains a copy of data received from the primary database.

Its responsibilities include:
- Receiving replicated changes.
- Applying updates.
- Supporting eligible read requests.
- Providing an alternative database copy during failures.
5. Replica Database – Bengaluru

This database performs similar functions to the Delhi replica.

It maintains another geographically distributed copy of the data.

Having replicas in different locations reduces dependency on one data center.
Explanation of arrows
Arrow	Meaning
Users → Application Server	Users send requests to the application.
Application Server → Primary Database	The application communicates with the main database.
Primary → Delhi Replica	Database changes are replicated to Delhi.
Primary → Bengaluru Replica	Database changes are replicated to Bengaluru.
Replicas → Read Requests	Replicas can serve suitable read requests.

Important: The arrows from replicas to read requests represent their ability to serve reads, not a direct connection to the user. The application server normally routes those requests.
