Are there any solutions for Cross Domain? After researching, this is summaries for solutions, pros and cons. And answer the question: Do we apply Cross Domain for
Solution:
* JsonP
* CORS:
Google apply CORS for other (non-main) api service
https://developers.google.com/api-client-library/javascript/features/cors

* Server-side proxy

Possibility of those solution:
Are there some drawbacks of those? According to [this article](https://www.garysieling.com/blog/dont-use-access-control-allow-origin)  
> The real problem is entirely outside your control – corporate firewall proxies. The Watchguard Firewall is very aggressive by default, blocking content on a variety of heuristics. It removes HTTP headers it considers dangerous, including Access-Control-Allow-Origin, so a site built with this will never work for anyone inside their firewall.


Reference:
https://www.codeproject.com/Articles/831856/Cross-Domain-RESTful-API-Calls
https://www.garysieling.com/blog/dont-use-access-control-allow-origin