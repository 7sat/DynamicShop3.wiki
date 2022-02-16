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

### Buy only or Sell only
![image](https://user-images.githubusercontent.com/49030779/154339583-b26d17b6-1dd7-440d-bc0f-ee9634645231.png)  
![image](https://user-images.githubusercontent.com/49030779/154339801-0c793a1f-2d76-41c2-abf7-07ada5912b07.png)


***
### Set an arbitrary selling price
If you specify a separate sales value, the item will override the sales tax setting.  
![image](https://user-images.githubusercontent.com/49030779/154340059-3ef8c3ef-6afb-42c3-84cd-a9c0fe2947d3.png)  

***

### Set the price to not change
If the median value is set to -1, the item's price is always fixed regardless of the stock.  
![image](https://user-images.githubusercontent.com/49030779/154340427-f480236b-7a61-45c3-b309-b8243519477b.png)  

***
### Set stock to infinite
![image](https://user-images.githubusercontent.com/49030779/154340783-a028f51e-3b73-4646-9aaf-e50795f83aaf.png)  


***


### Related commands
`/ds shop <shop name> edit <item> <value> <median> <stock>`  
`/ds shop <shop name> editall <stock|median|value|valueMin|valueMax> <=|+|-|*|/> <amount>`