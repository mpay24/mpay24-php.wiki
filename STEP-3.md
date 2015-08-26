a. to carry out a payment transaction, mPAY24 will need to know the amount to be paid, as well as a transaction identifier (see chapter 4.2.2 and chapter 4.2.9 of the mPAY24 specification for details), which will come in handy especially later, when we begin to obtain the result of the payment. You can refer to the "allowed properties for a transaction" for further reference. Now, create a transaction by filling the createTransaction method with life:

```
function createTransaction() {                                                          
    $transaction = new Transaction($this->tid);                                           
    $transaction->PRICE = $this->price;                                                   
                                                                                            
    return $transaction;                                                                   
  }                
```

b. in order to initialize the mPAY24 payment page, you need to supply mPAY24 with a MDXI XML (see chapter 4.2.9 of the specification for details). The MDXI XML contains all the information mPAY24 needs to authorize and/or bill, which is at least the TID specified by your system as well as the amount. The ORDER object helps you create such a XML file. We create the MDXI by utilizing the - right, you guessed it - createMDXI method.

```
function createMDXI($transaction) {                                                     
    $mdxi = new ORDER();                                                                   
                                                                                            
    $mdxi->Order->Tid   = $transaction->TID;                                               
    $mdxi->Order->Price = $transaction->PRICE;                                             
                                                                                            
    return $mdxi;                                                                          
  }                                                                                       
```

Please read the specification as well as ["How to work with the ORDER object"](How-to-work-with-ORDER-objects) to utilize the MDXI XML to it's full power.

***
### [next -->](https://github.com/mPAY24/mpay24_php_api/wiki/STEP-4)