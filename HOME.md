## Service URL Endpoint
    https://api.sherpadesk.com/

## Definitions
**Organization** - SherpaDesk accounts are organized at Org/Instance. 99% of the time you only have 1 instance. By default this instance is named "Main".

**Instances** - 99% of SherpaDesk clients should only have 1 Org and 1 Instance.  If for some reason you are a larger organization you might have multiple instances like: HR, Account,IT, ....

## Authenticate
Pass your email address and password to retrieve an api token.

    https://api.sherpadesk.com/
    Request Method:GET
    Base64Encode: email:password
    
    Header eg.:
    Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==
    
    {
        "email" : "jon@acme.com",
        "password" : "XXXXXXXXXXX"
    }
    
   



