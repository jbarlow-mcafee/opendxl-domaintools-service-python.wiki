This sample invokes and displays the results of a DomainTools "iris" query via
DXL.

See [Iris Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#iris)
for more details.

The majority of the sample code is shown below:

### Sample Code

```python
# Create the client
with DxlClient(config) as client:
    # Connect to the fabric
    client.connect()

    logger.info("Connected to DXL fabric.")

    request_topic = "/opendxl-domaintools/service/domaintools/iris"
    req = Request(request_topic)
    MessageUtils.dict_to_json_payload(req, {"domain": "domaintools.com"})
    res = client.sync_request(req, timeout=30)
    if res.message_type != Message.MESSAGE_TYPE_ERROR:
        res_dict = MessageUtils.json_payload_to_dict(res)
        print(MessageUtils.dict_to_json(res_dict, pretty_print=True))
    else:
        print("Error invoking service with topic '{}': {} ({})".format(
            request_topic, res.error_message, res.error_code))
```

After connecting to the DXL fabric, a _request message_ is created with a topic
that targets the "iris" method of the DomainTools API DXL service.

The next step is to set the payload of the request message. The contents of
the payload include a _domain_ to query.

From the DomainTools
[Iris Documentation](https://www.domaintools.com/resources/api-documentation/iris/):

> The Iris Pivot API enables bulk enrichment of a list of domains with parsed
domain and infrastructure profiles sourced from the Iris database. It also
provides a multivariate search across several of the most commonly-used Iris
data fields. Queries to the Iris Pivot API deduct from the same Iris query
allocation assigned to a user's Enterprise Membership for qualified Iris
customers.

The final step is to perform a _synchronous_ request via the DXL fabric. If the
_response message_ is not an error its contents are displayed.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "limit_exceeded": false,
        "message": "Enjoy your data.",
        "results_count": 1,
        "results": [
            {
                "domain": "domaintools.com",
                "whois_url": "https://whois.domaintools.helium/domaintools.com",
                "adsense": "",
                "alexa": 2346,
                "google_analytics": 76641,
                "admin_contact": {
                    "name": "DOMAIN ADMINISTRATOR",
                    "org": "DOMAINTOOLS, LLC",
                    "street": "2101 4TH AVE,SUITE 1150",
                    "city": "SEATTLE",
                    "state": "WA",
                    "postal": "98121",
                    "country": "us",
                    "phone": "12068389035",
                    "fax": "12068389056",
                    "email": [
                       "memberservices@domaintools.com"
                    ]
                },
                "billing_contact": {
                    "name": "",
                    "org": "",
                    "street": "",
                    "city": "",
                    "state": "",
                    "postal": "",
                    "country": "",
                    "phone": "",
                    "fax": "",
                    "email": []
                },
                "registrant_contact": {
                    "name": "DOMAIN ADMINISTRATOR",
                    "org": "DOMAINTOOLS, LLC",
                    "street": "2101 4TH AVE,SUITE 1150",
                    "city": "SEATTLE",
                    "state": "WA",
                    "postal": "98121",
                    "country": "us",
                    "phone": "12068389035",
                    "fax": "12068389056",
                    "email": [
                        "memberservices@domaintools.com"
                    ]
                },
                "technical_contact": {
                    "name": "DOMAIN ADMINISTRATOR",
                    "org": "DOMAINTOOLS, LLC",
                    "street": "2101 4TH AVE,SUITE 1150",
                    "city": "SEATTLE",
                    "state": "WA",
                    "postal": "98121",
                    "country": "us",
                    "phone": "12068389035",
                    "fax": "12068389056",
                    "email": [
                        "memberservices@domaintools.com"
                    ]
                },
                "create_date": "1998-08-02",
                "expiration_date": "2017-08-01",
                "email_domain": [
                    "domaintools.com",
                    "enom.com"
                ],
                "soa_email": [
                    "postmaster@domaintools.com"
                ],
                "ssl_email": [],
                "additional_whois_email": [
                    "abuse@enom.com"
                ],
                "ip": [
                    {
                        "address": "199.30.228.112",
                        "asn": [
                            17318
                        ],
                        "country_code": "us",
                        "isp": "Domaintools LLC"
                    }
                ],
                "mx": [
                    {
                        "host": "aspmx3.googlemail.com",
                        "domain": "googlemail.com",
                        "ip": [
                            "64.233.185.26"
                        ],
                        "priority": 10
                    },
                    {
                        "host": "aspmx4.googlemail.com",
                        "domain": "googlemail.com",
                        "ip": [
                            "173.194.205.27"
                        ],
                        "priority": 10
                    }
                ],
                "name_server": [
                    {
                        "host": "ns1.p09.dynect.net",
                        "domain": "dynect.net",
                        "ip": [
                            "208.78.70.9"
                        ]
                    },
                        {
                        "host": "ns4.p09.dynect.net",
                        "domain": "dynect.net",
                        "ip": [
                            "204.13.251.9"
                        ]
                    }
                ],
                "redirect": "",
                "redirect_domain": "",
                "registrant_name": "DOMAIN ADMINISTRATOR",
                "registrant_org": "DOMAINTOOLS, LLC",
                "registrar": "ENOM, INC",
                "registrar_status": [
                    "clientTransferProhibited"
                ],
                "risk_score": 0,
                "spf_info": "v=spf1 ip4:199.30.228.70 mx a:relay.nameintel.com include:mail.zendesk.com include:_spf.google.com include:mktomail.com ~all",
                "ssl_country": "",
                "ssl_hash": "",
                "ssl_org": "",
                "tld": "com",
                "website_response": 200
            }
        ]
    }
}
```

The received results are displayed.
