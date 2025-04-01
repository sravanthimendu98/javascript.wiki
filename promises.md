# What are Promises?

Asynchronous Operation Handling:
Promises are designed to handle asynchronous operations, like fetching data from a server or waiting for a timer to complete, in a more structured and manageable way.
 
State:
A promise can be in one of three states:
**Pending**: The initial state, meaning the asynchronous operation is not yet complete. 
**Fulfilled **(Resolved): The asynchronous operation completed successfully, and the result is available. 
**Rejected**: The asynchronous operation failed, and an error occurred. 
then() and catch():
**Promises **use the then() method to handle the fulfilled state and the catch() method to handle the rejected state. 