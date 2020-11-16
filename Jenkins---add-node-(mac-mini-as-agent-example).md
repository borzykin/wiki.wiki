**Preconditions:**  
_Jenkins is installed_  
_Node machine has all required tools for project (java, maven, appium etc)_  
  
1) Go to Jenkins > Manage Jenkins > Manage Nodes  
2) Click `New Node`  
3) Fill in name, remote root dir (optionally add a label to direct jobs to that runner)  
4) Select `Launch agent by connecting it to the master` option  
5) Save  
6) Go back to nodes list and click on this node name  
7) Click the `agent.jar` hyperlink to download agent jar, copy suggested bash connection command   
8) Copy `agent.jar` to the node machine. Open terminal from location with .jar and execute command from previous step  
  

Remarks:  
Might be required to configure node tools locations, like for allure:  
```
Name: allure
Home: /usr/local/Cellar/allure/2.13.6
```