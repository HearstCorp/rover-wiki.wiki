[MEDIAOS-1403](https://thetower.atlassian.net/browse/MEDIAOS-1403)

# Motivation & Background

According to various statistics, web application performance is affecting the bottom line of online businesses. 40% will abandon a web page if it takes more than three seconds to load ([Akami, 2009](https://www.akamai.com/us/en/about/news/index.jsp)),
88% of online consumers are less likely to return to a site after a bad experience([Gomez, 2010](http://www.mcrinc.com/Documents/Newsletters/201110_why_web_performance_matters.pdf)). The average web page has almost doubled in size since 2010. At same time mobile web browsing accounted for near 50% in 2015 ([Clickz, 2015] (https://www.clickz.com/clickz/column/2388915/why-mobile-web-still-matters-in-2015)). It is clear to see that page load time is a key performance indicator and load/stress testing is business critical. By using in-line automated load testing approach, businesses and teams can avoid performance related issues. This story plans to analyze the load testing requirements and pick a tool for it.

#  

For our load testing, as we want to simulate distributed loads geographically There are two major use cases of load testing: continuous load testing and distributed load testing. Continuous load testing would be part of the CI pipeline, which will check whether the code change fails the load test baseline or not. For this kind of load testing, tools like JMeter, Locust and many others could serve the purpose. This load test mainly happens in dev environment with no caching enabled, the baseline would be the actual requests hitting the service. 

On the other hand, we also want to load test the system like production. In this kind of testing, caching would be available, much more loads would be generated. For cosmo only, the total requests is normally 4 times than the cache miss. And also, the loads need to be geographically distributed.



## Prod Stats