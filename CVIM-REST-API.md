CVIM REST API Lab for Devnet-2068

# Exercise 1

**Getting started with the PostMan Client. **

Create a GET Request with the following parameters  
URL:  https://10.201.241.229:8445/  
Authorization Type: Basic    
Username:  admin  
Password: 166d4312ec940bf2204d  



# Exercise 2 

** Fetching the Hardware Information from the Cisco VIM POD **

Append "v1/hwinfo" to the URL in Exercise#1 and send the GET request again. 


# Exercise 3 

** Obtaining the Feature Mapping for the Software Release **

Append  "v1/releasemapping/mandatory_features_mapping" to the URL in Exercise#1 and send the GET request again.


# Exercise 4 

** Submitting YAML file for Offline Validation **

### Step1: Get the setup data yaml file from the Cisco VIM POD.

Create a GET Request with the following parameters and send it.  
URL:  https://10.201.241.229:8445/v1/setupdata  
Authorization Type: Basic   
Username:  admin  
Password: 166d4312ec940bf2204d  

In the body of the HTTP response you will find the setup_data content. 


### Step2:

Copy the setup data from the HTTP response and edit the json format to look like 

   {      
          "jsondata": {.. .. ..}
   } 

Tip:   Change  

"jsondata": "{  \\"external_lb_vip_address\\": \\"172.29.86.9\\"  
                         to  
"jsondata":  {"external_lb_vip_address": "172.29.86.9"   

Remove the " before the curly bracket at the start.
Remove backslash from the string wherever they appear  


### Step3:

Create a POST Request and add the jsondata in the body  
URL:  https://10.201.241.229:8445/v1/offlinevalidation  
Content-Type:   application/json  
Authorization Type: Basic   
Username:  admin  
Password: 166d4312ec940bf2204d  
Body:   
   {        
          "jsondata": {.. .. ..}  
   }   

Note down the UUID in the response 

### Step4:

To check the status of the offline validation, send a GET request to the following URL  
https://10.201.241.229:8445/v1/offlinevalidation/{uuid}







