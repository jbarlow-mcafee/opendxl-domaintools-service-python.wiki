This sample invokes and displays the results of a DomainTools "reverse IP whois"
query via DXL.

See [Reverse IP Whois Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#reverse-ip-whois)
for more details.

The majority of the sample code is shown below:

### Sample Code

```python
# Create the client
with DxlClient(config) as client:
    # Connect to the fabric
    client.connect()

    logger.info("Connected to DXL fabric.")

    request_topic = "/opendxl-domaintools/service/domaintools/reverse_ip_whois"
    req = Request(request_topic)
    MessageUtils.dict_to_json_payload(req, {"query": "google"})
    res = client.sync_request(req, timeout=30)
    if res.message_type != Message.MESSAGE_TYPE_ERROR:
        res_dict = MessageUtils.json_payload_to_dict(res)
        print(MessageUtils.dict_to_json(res_dict, pretty_print=True))
    else:
        print("Error invoking service with topic '{}': {} ({})".format(
            request_topic, res.error_message, res.error_code))
```

After connecting to the DXL fabric, a _request message_ is created with a topic
that targets the "reverse IP whois" method of the DomainTools API DXL service.

The next step is to set the payload of the request message. The contents of
the payload include a domain name to _query_.

From the DomainTools
[Reverse IP Whois Documentation](https://www.domaintools.com/resources/api-documentation/reverse-ip-whois/):

> The Reverse IP Whois API provides a list of IP ranges that are owned by an
Organization. You can enter an organization’s name and receive a list of all of
the organization’s currently owned IP ranges.

The final step is to perform a _synchronous_ request via the DXL fabric. If the
_response message_ is not an error its contents are displayed.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "ip_addresses": {
            "domain_count": 3,
            "domain_names": [
                "DOMAINTOOLS.COM",
                "WHOISAPI.COM",
                "WHOISSUGGEST.COM"
            ],
            "ip_address": "199.30.228.112"
        }
    }
}
```

The received results are displayed.
