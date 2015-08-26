a. create a PHP file, preferably in a folder dedicated to testing the mPAY24 PHP API within the DocumentRoot, for example: ../DocumentRoot/mPAY24_PHP_API/index.php

b. copy the files supplied by mPAY24 into this same directory.

```
    <html>                                                                                     
      <head>                                                                                    
        <title>Proceed with payment</title>                                                      
      </head>                                                                                   
      <body>                                                                                    
        <form method="post">                                                                     
          <input name="submit" type="submit" value="Proceed to the mPAY24 payment page"/>         
        </form>                                                                                  
      </body>                                                                                   
    </html>
```

c. ...and implement some functionality. First of, we need to include the file "MPay24Shop.php" in our script and initialize our own class. Let's just use the name "MyShop" for the moment. MyShop extends the MPay24Shop class supplied from the MPay24Shop.php file. We'll leave this class empty for this step. 

```
      <?php                                                                                      
        include_once("MPay24Shop.php");                                                           
                                                                                            
        class MyShop extends MPay24Shop {                                                        
                                                                                            
        }                                                                                        
      ?>                                                                                         
    <html>                                                                                     
    ...
```

***

### [next -->](https://github.com/mPAY24/mpay24_php_api/wiki/STEP-2)