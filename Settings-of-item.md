![image](https://user-images.githubusercontent.com/49030779/154338023-9eb0d377-dcb8-4f61-b149-38a1f02bbfd0.png)


### Price calculation formula
The price of an item is determined by the formula:  
> Price = (Median * Value) / Stock  

The larger the median, the slower the price changes.  

***

### Auto setup
Click the button at the bottom center to automatically set the value, stock, and median.  
This value is determined based on the 'Shop.NumberOfPlayer' value in the config.yml file and data in the Worth.yml file.

Enter the following command to apply it to all items in the shop.  
`/ds shop <shop name> setToRecAll`


***

### Buy Only, Sell Only
![image](https://user-images.githubusercontent.com/49030779/154339583-b26d17b6-1dd7-440d-bc0f-ee9634645231.png)  
![image](https://user-images.githubusercontent.com/49030779/154339801-0c793a1f-2d76-41c2-abf7-07ada5912b07.png)


***

### Related commands
`/ds shop <shop name> edit <item> <value> <median> <stock>`  
`/ds shop <shop name> editall <stock|median|value|valueMin|valueMax> <=|+|-|*|/> <amount>`