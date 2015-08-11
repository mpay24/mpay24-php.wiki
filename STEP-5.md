Last but not least, we need to call the pay() method and parse it's PaymentResponse object. The PaymentResponse object contains a GeneralResponse object holding the response from the mPAY24 systems. 

```
if(isset($_POST["submit"])) {
    $myShop = new MyShop("MerchantID", "Password", TRUE, TRUE, null, null);
    $result = $myShop->pay();

    if($result->getGeneralResponse()->getStatus() == "OK")
      header('Location: ' . $result->getLocation());
    else
      echo "Return Code: " . $result->getGeneralResponse()->getReturnCode();
  }    
}                                            
```

Navigate your browser to the file with your code and use the test details from chapter five of the mPAY24 specification to conduct your first test transaction. Of course, you cannot finish the transaction as the Success-, Error- and Confirmation-URLs still have to be implemented (see ["How to work with the confirmation"](How-to-work-with-the-confirmation)). Please read the FAQ within Appendix B of the specification and find our contact details within Appendix C in case you have any questions.