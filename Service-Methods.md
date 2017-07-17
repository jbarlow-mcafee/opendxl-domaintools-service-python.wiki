This page provides details regarding the service methods that are exposed by the DomainTools DXL Python Service. When a DXL Request message is received, each of these methods will invoke the corresponding DomainTools API method (via HTTPS) and return the result as a DXL Response message.

The DomainTools DXL Python Service uses JSON payloads for both the DXL Request and DXL Response messages.
DomainTools API credentials are required to use this API

## Domain Profile
Provides basic domain name registration details and a preview of additional data available from DomainTools membership and report products.
* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/domain_profile`
* **Request Fields**  
  (See DomainTools Documentation for field details)
  * `query` : (Required)
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/domain-profile/)
 
