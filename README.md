# Query Intro 

The new QUERY method established in IETF RFC 10008 adds an idempotent process for 
'getting' data with no limit on the size data passed in the URI.  (~8K with GET)

Using POST to get around this has issues as the server will not allow it to be sent 
again as it expects a POST to change data. 

This is a [draft RFC](./PHP_http_query_10008.md) for the PHP internals to make the 
required changes to the relevant parts of the PHP C code.
