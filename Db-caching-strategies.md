### Strategies

# Cache aside (Lazy loading)
When data is requested, first check cache. Return from cache if found. Else query and return data and also update it in cache.
Pros : 
* Reduced response time
* Reduced load on DB server

Cons: 
* Need extra effort in developing cache update / discard mechanism incase of DB update.


