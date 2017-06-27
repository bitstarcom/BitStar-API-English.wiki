**URI:**   
        https://www.bitstar.com/api/v1/fund/subAccount/{contractCode} （POST）  
    **Parameter description：**      
    contractCode：See the first chapter（[General parameter specification](https://github.com/bitstarcom/BitStar-API-English/wiki/General-parameter-specification)）        
    **Return value format：**    

        {   
        	"fix":<fix asset>,       
        	"frozen":<frozen deposit>,      
        	"usedmargin":<used deposit>,              
        	"float":<float profit>,     
        	"netasset":<net asset>,        
        	"active":<active assets>     
        }   