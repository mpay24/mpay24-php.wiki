Out of the ten abstract methods within the MPay24Shop class, you will have to implement functionality into at least two of the methods to initialize the mPAY24 payment page. We initialize also two variables, which are responisble for the the mandatory tags from the MDXI(see chapter 4.2.9 of the specification for details). We start out by inserting all the functions into our class like this:

```
...                                                                                      
class MyShop extends MPay24Shop { 
   
  var $tid = "My first order";
  var $price = 123.45;
                                                          
  function updateTransaction($tid, $args, $shippingConfirmed) {}                          
  function getTransaction($tid) {}                                                        
  function createProfileOrder($tid) {}                                                    
  function createExpressCheckoutOrder($tid) {}                                            
  function createFinishExpressCheckoutOrder($tid, $shippingCosts, $amount, $cancel) {}    
  function write_log($operation, $info_to_log) {}                                         
  function createSecret($tid, $amount, $currency, $timeStamp) {}                          
  function getSecret($tid) {}                                                             
  function createTransaction() {}                                                         
  function createMDXI($transaction) {}                                                    
}                                                                                        
   ...    
```

***
### [next -->](https://github.com/mPAY24/mpay24_php_api/wiki/STEP-3)