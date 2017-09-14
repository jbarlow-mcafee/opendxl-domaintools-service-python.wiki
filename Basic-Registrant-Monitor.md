This sample invokes and displays the results of a DomainTools "registrant monitor"
query via DXL.

See [Registrant Monitor Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#registrant-monitor)
for more details.

The majority of the sample code is shown below:

### Sample Code

```python
# Create the client
with DxlClient(config) as client:
    # Connect to the fabric
    client.connect()

    logger.info("Connected to DXL fabric.")

    request_topic = \
        "/opendxl-domaintools/service/domaintools/registrant_monitor"
    req = Request(request_topic)
    MessageUtils.dict_to_json_payload(req, {"query": "domaintools"})
    res = client.sync_request(req, timeout=30)
    if res.message_type != Message.MESSAGE_TYPE_ERROR:
        res_dict = MessageUtils.json_payload_to_dict(res)
        print(MessageUtils.dict_to_json(res_dict, pretty_print=True))
    else:
        print("Error invoking service with topic '{}': {} ({})".format(
            request_topic, res.error_message, res.error_code))
```

After connecting to the DXL fabric, a _request message_ is created with a topic
that targets the "registrant monitor" method of the DomainTools API DXL service.

The next step is to set the payload of the request message. The contents of
the payload include a _query_ term.

From the DomainTools
[Registrant Monitor Documentation](https://www.domaintools.com/resources/api-documentation/registrant-monitor/):

> The Registrant Monitor API searches the ownership (Whois) records of domain
names for specific search terms. The product is ideal for monitoring specific
domain owners (such as "DomainTools LLC") to be alerted whenever their
information appears in a newly-registered domain name.

The final step is to perform a _synchronous_ request via the DXL fabric. If the
_response message_ is not an error its contents are displayed.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "alerts": [
            {
                "created": "2013-08-11",
                "current_owner": "DOMAIN PRIVACY SERVICE FBO REGISTRANT",
                "domain": "ourwindingroad.com",
                "last_owner": "DOMAIN PRIVACY SERVICE FBO REGISTRANT",
                "match_type": "removed",
                "modified": "2017-08-12"
            },
            {
                "created": "2017-08-13",
                "current_owner": "Sherlock Tools",
                "domain": "tatabrothers.com",
                "last_owner": "",
                "match_type": "added",
                "modified": "2017-08-13"
            }
        ],
        "date": "2017-08-14",
        "exclude": "not|mydomaintools",
        "limit": 3000,
        "query": "domain|tools",
        "total": 34
    }
}
```

The received results are displayed.
