![image](https://user-images.githubusercontent.com/49030779/156595947-ee2b8866-c663-497b-96cc-bca613a1ffbf.png)  
![image](https://user-images.githubusercontent.com/49030779/156596124-8a174b2a-fe68-4069-92ff-c7c3340eef7d.png)  
You can set the store's trade items to change periodically.  
This feature is only available in the premium version.  

***
### Auto cycle
![image](https://user-images.githubusercontent.com/49030779/156596499-e4807245-8e87-4d6e-aee2-76d4665848c1.png)  
Rotations currently in effect are highlighted in green. When the specified time elapses, the next rotation file is automatically applied.   
(progress from left to right. Empty slots are ignored.)  
 
***
### File structure
![image](https://user-images.githubusercontent.com/49030779/156597061-3e1abe06-36df-4a67-b013-c90c40a5a7d7.png)  
When the rotation function is activated, the necessary files are automatically created.  


The {store name}_{number}.yml files record the list of items handled in each rotation (Only 1 to 7 are recognized by the plug-in). When a rotation is switched (either manually or automatically), the rotation file is updated based on the data in the store yml file. Each rotation can have a separate display name and lore.   
If you want to edit directly with Notepad, don't add items that weren't originally there. Since the corresponding data is not created in SharedData.yml, it will not work properly.  


In SharedData.yml, information of all items handled by this store is recorded. This will also be updated automatically when the rotation is switched. 
Multiple rotation files can have the same item. In this case, the item's value, inventory, median, etc. are maintained. It is recommended not to edit this file directly with Notepad.  


Stock Stabilization and Fluctuation do not affect items that are not currently in the rotation.  
