This page provides details regarding the service methods that are exposed by the DomainTools DXL Python Service. When a `DXL Request` message is received, each of these methods will invoke the corresponding DomainTools API method (via HTTPS) and return the result as a `DXL Response` message.

The service utilizes the [Python wrapper for the DomainTools API](https://github.com/DomainTools/api-python)

## Account Information

Provides a quick and easy way to get a snapshot of API product usage for an account.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/account_information`
* **Request Fields**
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/account-information/)

## Brand Monitor

Searches across all new domain registrations worldwide, and return result sets consisting of domain names that contain a customer's brand or monitored word/string. 

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/brand_monitor`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `exclude` : (Optional)
  * `domain_status` : (Optional)
  * `days_back` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/brand-monitor/)

## Domain Profile

Provides basic domain name registration details and a preview of additional data available from DomainTools membership and report products.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/domain_profile`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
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
  * `exclude_query` : (Optional)
  * `max_length` : (Optional)
  * `min_length` : (Optional)
  * `has_hyphen` : (Optional)
  * `has_number` : (Optional)
  * `active_only` : (Optional)
  * `deleted_only` : (Optional)
  * `anchor_left` : (Optional)
  * `anchor_right` : (Optional) 
  * `page` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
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
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/domain-suggestions/)

## Hosting History

Provides a list of changes that have occurred in a Domain Name's registrar, IP address, and name servers.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/hosting_history`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/hosting-history/)

## Host Domains

Provides a list of domain names that share the same Internet host (i.e. the same IP address).
Also see [Reverse IP](#reverse-ip) below

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/host_domains`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `ip` : (Required)
  * `limit` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/reverse-ip/)

## Reverse IP

Provides a list of domain names that share the same Internet host (i.e. the same IP address).

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/reverse_ip`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `domain` : (Required)
  * `limit` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/reverse-ip/)

## IP Monitor

Searches the daily activity of all our monitored TLDs on any given IP address.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/ip_monitor`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `days_back` : (Optional)
  * `page` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/ip-monitor/)

## IP Registrant Monitor

Searches the ownership (Whois) records of IP address allocations for specific search terms.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/ip_registrant_monitor`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `days_back` : (Optional)
  * `country` : (Optional)
  * `server` : (Optional)
  * `include_total_count` : (Optional)
  * `org` : (Optional)
  * `page` : (Optional)
  * `search_type` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/ip-registrant-monitor/)

## Iris

Enables bulk enrichment of a list of domains with parsed domain and infrastructure profiles sourced from the Iris database. It also provides a multivariate search across several of the most commonly-used Iris data fields.
Only available via user's Enterprise Membership for qualified Iris customers.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/iris`
* **Request Fields**
  (See DomainTools Documentation for field details). At least one of the
  following has to be specified: `domain`, `ip`, `email`, `nameserver`,
  `registrar`, `registrant`, `registrant_org`. 
  * `domain` : (Optional)
  * `ip` : (Optional)
  * `email` : (Optional)
  * `nameserver` : (Optional)
  * `registrar` : (Optional)
  * `registrant` : (Optional)
  * `registrant_org` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/iris/)

## Name Server Monitor

Searches the daily activity of all our monitored TLDs on any given name server. 

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/name_server_monitor`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `days_back` : (Optional)
  * `page` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/name-server-monitor/)

## Parsed Whois

Provides parsed information extracted from the raw Whois record. 

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/parsed_whois`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/parsed-whois/)

## PhishEye Domain List

PhishEye Domain List returns domain results for monitored terms. Also see
[PhishEye Term List](#phisheye-term-list) below.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/phisheye`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `days_back` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/phisheye/)

## PhishEye Term List

Provides a list of terms that are set up for this account. 

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/phisheye_term_list`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `include_inactive` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/phisheye/)

## Registrant Monitor

Searches the ownership (Whois) records of domain names for specific search terms. 

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/registrant_monitor`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `exclude` : (Optional)
  * `days_back` : (Optional)
  * `limit` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/registrant-monitor/)

## Reputation

The Reputation API is only available via Enterprise Solutions team, and is not included in a membership. See DomainTools Documentation for more details.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/reputation`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `include_reasons` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/reputation/)

## Reverse IP Whois

Provides a list of IP ranges that are owned by an Organization.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/reverse_ip_whois`
* **Request Fields**
  (See DomainTools Documentation for field details). Either `ip` or `query`
  (but not both) must be specified.
  * `query` : (Required for lists of ranges)
  * `ip` : (Required for single IP result)
  * `country` : (Optional)
  * `server` : (Optional)
  * `include_total_count` : (Optional)
  * `page` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/reverse-ip-whois/)

## Reverse Name Server

Provides a list of domain names that share the same primary or secondary name server.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/reverse_name_server`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `limit` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/reverse-name-server/)

## Reverse Whois

Provides a list of domain names that share the same Registrant Information. 

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/reverse_whois`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `exclude` : (Optional)
  * `scope` : (Optional)
  * `mode` : (Optional)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/reverse-whois/)

## Whois Lookup

Provides the ownership record for a domain name or IP address with basic registration details. 

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/whois`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/whois-lookup/)

## Whois History

Provides a list of historic Whois records for a domain name.

* **DXL Request Topic**
  * `/opendxl-domaintools/service/domaintools/whois_history`
* **Request Fields**
  (See DomainTools Documentation for field details)
  * `query` : (Required)
  * `format` : (Optional) Output format for response. Supported values are `json` and `xml`. Defaults to `json`.
* **Response Fields**
  * See DomainTools Documentation
* **DomainTools Documentation**
  * [API Documentation](https://www.domaintools.com/resources/api-documentation/whois-history/)
