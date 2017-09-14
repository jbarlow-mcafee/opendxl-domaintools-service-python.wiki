This sample invokes and displays the results of a DomainTools "domain
suggestions" query via DXL.

See [Domain Suggestions Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#domain-suggestions)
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
        "/opendxl-domaintools/service/domaintools/domain_suggestions"
    req = Request(request_topic)
    MessageUtils.dict_to_json_payload(req, {"query": "domain tools"})
    res = client.sync_request(req, timeout=30)
    if res.message_type != Message.MESSAGE_TYPE_ERROR:
        res_dict = MessageUtils.json_payload_to_dict(res)
        print(MessageUtils.dict_to_json(res_dict, pretty_print=True))
    else:
        print("Error invoking service with topic '{}': {} ({})".format(
            request_topic, res.error_message, res.error_code))
```

After connecting to the DXL fabric, a _request message_ is created with a topic
that targets the "domain suggestions" method of the DomainTools API DXL
service.

The next step is to set the payload of the request message. The contents of
the payload include a _query_ term.

From the DomainTools
[Domain Suggestions Documentation](https://www.domaintools.com/resources/api-documentation/domain-suggestions/):

> The Domain Suggestions API provides a list of domain names that are similar to
the words in a query string. It has a bias toward available domains and provides
suggestions for .com, .net, .org, .info, .biz, and .us top level domain names.

The final step is to perform a _synchronous_ request via the DXL fabric. If the
_response message_ is not an error its contents are displayed.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "query": "domain tools",
        "status_codes": {
            "d": "deleted and available again",
            "e": "on-hold (pending delete)",
            "g": "on-hold (redemption period)",
            "h": "on-hold (generic)",
            "p": "registered and parked or redirected",
            "q": "never registered before",
            "w": "registered and active website",
            "x": "registered and no website"
        },
        "suggestions": [
            {
                "domain": "domainfreetools",
                "status": "qqqqqq"
            },
            {
                "domain": "domainusatools",
                "status": "qqqqqq"
            }
        ],
        "tlds": [
            "COM",
            "NET",
            "ORG",
            "INFO",
            "BIZ",
            "US"
        ]
    }
}
```

The received results are displayed.
