**URI:**    
        https://www.bitstar.com/api/v1/trade/orders_in/{businessType}（POST）   
    **Parameter description：**      
        businessType：See the first chapter（[General parameter specification](https://github.com/bitstarcom/BitStar-API-English/wiki/General-parameter-specification)）        
    **Return value format：**    

        {   
        	"list":[    
        	     {  
        		"orderid":"<Order ID>",        
        		"tradeType":<trade order>,     
        		"state":<order state>,               
        		"createTime":<create time>,        
        		"orderPrice":<order price>,        
        		"orderAmount":<order amount（digital cash）>,       
        		"avgPrice":<average price>,        
        		"dealAmount":<deal amount（digital cash）>,        
        		"fee":<commission charges>    
        	     },
        	     {
        		"orderid":"<Order ID>",        
        		"tradeType":<trade order>,     
        		"state":<order state>,               
        		"createTime":<create time>,        
        		"orderPrice":<order price>,        
        		"orderAmount":<order amount（digital cash）>,       
        		"avgPrice":<average price>,        
        		"dealAmount":<deal amount（digital cash）>,        
        		"fee":<commission charges>
        	     },
        	     ...
        	]
        }