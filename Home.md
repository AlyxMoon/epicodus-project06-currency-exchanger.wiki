# Epicodus Project 6 | Currency Exchanger

### Brief write-up

Let's begin with my approach to testing. I tried to follow one recommended code pattern, which is to isolate the parts of your code that need to communicate with outside resources. We've mostly talked about UI to this point, but communicating with API and storing data can be considered external as well. So I split this up into a separate `API` folder.

However, I still wanted to try my hand at testing a bit. To do so, I utilized mocking. I only needed to override two built-ins in my tests: `fetch` and `localStorage`. My usage of these was simple so fortunately mocking them was very straightforward. My tests are very reliant on how these two built-ins are calls and I realize that makes them quite brittle. But for a small project like this I felt it was worth the practice to fully test them.

Past that, the core functionality of the app (converting currencies) was a very easy task. By converting any currency to a standard (USD in this case) and then converting to the desired currency, it was one-two small lines of code to convert between any two currencies.

I wanted to make use of the core functionality a bit more though, so I made a "Bank" of sorts. What I wanted to practice with this class was converting any currency to another, and remembering the results. As a bonus, I added an activity log, because every bank should have an activity log!

I implemented caching from the very beginning. There are two rules for whether to return a cache or do an api call:
- if there was no data in the cache, call the API
- if there was data but it is out of date (a check made easier thanks to the ExchangeRate API including a timestamp when their data updates), call the API