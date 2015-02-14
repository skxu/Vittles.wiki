##API  
Base URL is http://vittles.code.io/api

###Registration  
To register a new account, make a POST to  
    
    /users  
    
with the following payload:  
    
    username=YOUR_USERNAME&password=YOUR_PASSWORD
    
If the registration is successful, the response will be status 200 OKAY with:
    
    {
    userid: 9
    }
    
But with your actual userid instead of 9.
Username must be unique, or the registration will fail with response 400 bad request with:
    
    {
    message: "username taken"
    }
    
