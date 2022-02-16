![image](https://user-images.githubusercontent.com/49030779/154345615-31a949a9-a8fb-4b99-9c95-71097b6a782a.png)
If desired, you can activate the options related to inventory simulation.  

***

### Fluctuation
The stock changes randomly over time.  
You can set the maximum amount that can be changed at one time.
Strength values represent n% of the median.
***
### Stabilizing
The stock gradually returns to its median value over time.  
Strength value means n% of the gap with median.  
  
If 'Shop.UseLegacyStockStabilization' is set to true in the Config.yml, it will changes by n% of the median value.
***
### Interval
1 in Interval means 1 hour in Minecraft. This is equivalent to 50 seconds in real time.  
This is not affected by fast time passing due to sleep plugin, etc.  