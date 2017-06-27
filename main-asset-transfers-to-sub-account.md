**URI:**    
        https://www.bitstar.com/api/v1/fund/transferToSub/{contractCode}/{amount}（POST）   
    **Parameter description：**  
        contractCode：See the first chapter（[General parameter specification](https://github.com/bitstarcom/BitStar-API-English/wiki/General-parameter-specification)）        
        amount transfer amount     
    **Return value format：**    

        {   
        	"result":"<result code>",             
        	"message":"<result message>"	    
        }   
**additional illustrations**    
    	Result  0-sucess，other-fail， error code：     
    	202：SubFund Frozen  
    	204：MainFund Not Enough     
    	206：MainFund Frozen    