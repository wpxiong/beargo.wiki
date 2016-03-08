Routing Function provides dynamic parameter binding 

Example

 the below routing setting which will match /test/1234, /test/456 to IndexCtrl Controller

 and will process by Index method. and the value of field pam in Intexfrom  will be set 1234 or 456 
 
 app.AddRoute("/test/<pam:[0-9]+>",indexCtrl,"Index",Indexform{})
 
 