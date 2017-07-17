This page provides details regarding the service methods that are exposed by the DomainTools DXL Python Service. When a DXL Request message is received, each of these methods will invoke the corresponding DomainTools API method (via HTTPS) and return the result as a DXL Response message.

## Domain Profile
Provides basic domain name registration details and a preview of additional data available from DomainTools membership and report products.
* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/domain_profile`
* **Request Fields**  
  (See DomainTools Documentation for field details)
  * `query` : Domain name Ex domaintools.com (Required)
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/domain-profile/)
 
## Domain Search
Searches for domain names that match the specific request query string.
* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/domain_search`
* **Request Fields**  
  (See DomainTools Documentation for field details)
  * `query` : (Required)
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/domain-search/)

## Domain Suggestions
Provides a list of domain names that are similar to the words in a request query string.
* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/domain_suggestions`
* **Request Fields**  
  (See DomainTools Documentation for field details)
  * `query` : (Required)
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/domain_suggestions/)
