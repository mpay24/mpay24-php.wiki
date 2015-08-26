We do not need to create a constructor for our MyShop class, as it is sufficient to use the parent constructor of the MPay24Shop class. The parent constructor expects 3 mandatory variables:
1. the mPAY24 merchantID - please supply your test system merchantID, starting with the digit 9. 
2. your SOAP password supplied by mPAY24. Please note, that this is *not* the same password used for login at www.mpay24.com or test.mpay24.com!
3. a boolean to define whether to use the productive- or test systems
* TRUE to use the mPAY24 test systems, what is exactly we like to do for now...
* FALSE to use the mPAY24 productive systems
4. You can also set whether log files are going to be created or not with another boolean variable:
* TRUE to write log files
* FALSE is the default value - in this case no log files are written

5. optional: in case you are behind a proxy, you can set it's IP address...
6. ... and port.
Insert the declaration before the end of the if(isset($_POST["submit"])) control structure. If you are not behind a proxy, just set the two variables to NULL. If you are unsure whether or not you are behind a proxy, please contact your systems administrator or ISP.

```
if(isset($_POST["submit"])) {                                                             
  $myShop = new MyShop("merchantID", 'SOAPPassword', TRUE, TRUE, "proxyHost", "proxyPort");  
```

***
### [next -->](https://github.com/mPAY24/mpay24_php_api/wiki/STEP-5)