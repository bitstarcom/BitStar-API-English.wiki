**URI:**
        https://www.bitstar.com/api/v1/trade/orderinfo/{businessType}/{orderid}（POST）     
    **Parameter description：**      
        businessType：See the first chapter（[General parameter specification](https://github.com/bitstarcom/BitStar-API-English/wiki/General-parameter-specification)）        
        orderid Order ID      
    **Return value format：**       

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
        }   
**additional illustrations：**  
    	return {} if no this order