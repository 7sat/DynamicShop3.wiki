### Log
![image](https://user-images.githubusercontent.com/49030779/154705285-da7bc031-77d3-41ba-b7be-433a43ed1eb8.png)  
If you wish, you can log the store's transactions into a file.  
In the free version, logs for all stores are recorded in one yml file.  
In the premium version, logs are recorded in individual csv files for each store.  

In order to minimize the impact on server performance, the csv file is saved periodically instead of for every transaction.  
If the csv file is opened in another program, it may fail to save the record. Unsaved records are maintained inside the plug-in until the server is shut down.  

***

### Log Viewer (Premium Only)

![image](https://user-images.githubusercontent.com/49030779/156924822-c68876a1-cc02-49f5-ab48-c3ff284bfba0.png)  
This menu reads recent transaction history from a csv file and displays it visually.  
The skin of the person who made the transaction, the type and quantity of the item traded, and whether it was sold or purchased are displayed.

***
### Related commands
`/ds shop <shop name> log <enable|disable|clear>`