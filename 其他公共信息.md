**URI:**    
        https://www.bitstar.com/api/v1/market/publicInfo/{businessType} （GET）     
    **Parameter description：**      
        businessType：See the first chapter（[General parameter specification](https://github.com/bitstarcom/BitStar-API-English/wiki/General-parameter-specification)）        
    **Return value format：**    

        {       
        	"standardprice":<index price>,       
        	"storeIntrest-buy":<Buyer's holding fee rate>,          
        	"storeIntrest-sell":<Seller's holding fee rate>,   
        	"actualprice":<newest deal price>,     
        	"highprice":<highest buy price>,     
        	"lowprice":<lowest sell price>       
        }