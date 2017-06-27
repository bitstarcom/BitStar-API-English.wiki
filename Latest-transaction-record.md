**URI：**
        https://www.bitstar.com/api/v1/market/trades/{businessType} （GET）   
    **Parameter description：**   
    businessType：See the first chapter（[General parameter specification](https://github.com/bitstarcom/BitStar-API-English/wiki/General-parameter-specification)）   
    **Return value format：**   

        {   
        	"list":[  
        	       {  
                		"price":<deal price>,     
                		"amount",<deal amount（digital cash）>，     
                		"direction",<deal direction>，    
                		"time",<deal time>，     
                		"tid","<trade record ID>"    
        	       },   
        	       {    
                		"price":<deal price>,     
                		"amount",<deal amount（digital cash）>，       
                		"direction",<deal direction>，        
                		"time",<deal time>，     
                		"tid",<trade record ID>      
        	       },       
        	       ...      
        	]       
        }       
**additional illustrations：**      
    	Direction:  1：buy  2：sell , time：type is long