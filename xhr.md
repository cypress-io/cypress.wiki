### Server
- [Strategy](#strategy)
- [Routing](#routing)
- [Responding](#responding)

## Strategy

It's impossible these days to write an application that doesn't involve AJAX. The good news is that Cypress allows you, the developer to decide the best strategy to handle these types of requests.

In true integration tests, you'd typically allow your application to make real requests, thus ensuring your server responds with the correct response.

However, when writing unit tests, you never allow real requests to go out, instead you mock them. This is beneficial not only because it's faster, but it allows you to easily test edge cases, and even build out your application ahead of the server.

Cypress supports both of these options.

#### Choosing the Right Strategy

Ideally, throughout your test / develop cycle, you'll want to mock as many requests as possible. Cypress makes handling AJAX calls dead simple, and they're ridiculously easy to debug.

However, we recommend writing some tests and not mocking the **critical path** of your application. A great example is a `user login` system. You'll probably want to have real integration tests around this, and login as a real user would.

#### Mocking Responses

Cypress has everything you need when you decide to mock responses. It's API is designed to be as easy, flexible, and obvious as possible. It additionally makes debugging the request / response lifecycle incredibly easy.

Mocking a response is completely transparent to your application. Your application won't know that the response is mocked. Therefore it requires no code changes. You can easily simulate network delay, you can automatically send a response, change the status, the response body, headers, etc.

Additionally you can configure the Cypress `server` to ignore certain request patterns. This is useful when your application fetches javascript templates or source files.

#### Allowing requests to go out

Whenever a request *really* goes out to the server, you will need to ensure your server is capable of handling that type request. For instance, if you were to POST to `/users/123/comments` to create a new user comment, your server will need to already have a user with `{id: 123}` in the database.

Therefore most integration tests usually involve prepping / scaffolding out the database prior to the requests happening. Additionally after tests run, you'll need to clean out the records.

Cypress [has an example of this](https://github.com/cypress-io/cypress-examples) here. We are currently building adapters for common back-ends, and when these are ready, talking to your server will be as simple as possible.

In the mean time, you'll need to pre-seed your database with fixtures so it can accept requests. This may mean creating some fake users ahead of running your tests. This isn't ideal, but it is possible to do today.

Once we've built the adapter for your back-end, you'll be able to communicate with your server in real-time while your tests run. You'll be able to easily seed the database, clean it out between tests, and even ask about updated records, emails sent, or anything else.

#### Mix and Match

There's nothing stopping you from mixing and matching, or even having some redudant coverage. For instance you may decide not to mock the **happy path** of a feature, to ensure it's really working top to bottom, but then mock the remaining edge cases that may come up.

## Routing
- explain setting up a server
- configuration options
- what this does
- creating routes (even before visiting)
- screenshots
- debugging

## Response
- simulating delay
- response
- changing headers
- 404 responses

## Debugging
