### This is how CRLFsuite works:

* Takes target(s) 
  * --> Generates payloads and injects them in the URL(s) 
    * --> Sends HTTP request to all the URL(s) 
      * --> Checks if the payload reflects in the response headers or text. 