Are there any solutions for Cross Domain? After researching, this is summaries for solutions, pros and cons.

1. Client side

| First Header  | Second Header | Pros & cons |
| ------------- | ------------- | ------------- |
| JsonP  | Standard solution for cross domain Ajax calls <br> Browser is hacked by pretending that service is a static JavaScript file. | Not support HTTP POST <br> Not asynchronous|
| CORS  | New standard that allows cross-domain Ajax calls (from 2014)  | Only text/plain is support for the request 's **Content-Type** header <br> No authentication or cookies will be sent with the request.

Possibility of those solution:
Are there some drawbacks of those? According to [this article](https://www.garysieling.com/blog/dont-use-access-control-allow-origin)  
> The real problem is entirely outside your control – corporate firewall proxies. The Watchguard Firewall is very aggressive by default, blocking content on a variety of heuristics. It removes HTTP headers it considers dangerous, including Access-Control-Allow-Origin, so a site built with this will never work for anyone inside their firewall.

Google apply CORS for other (non-main) api service
https://developers.google.com/api-client-library/javascript/features/cors

2. Service side
Create your wrap api to call api.

Reference:
https://www.codeproject.com/Articles/831856/Cross-Domain-RESTful-API-Calls
https://www.garysieling.com/blog/dont-use-access-control-allow-origin