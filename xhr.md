### AJAX / XHR
- [Strategy](#strategy)
- [Routing](#routing)
- [Responding](#responding)

## Strategy

It's almost impossible these days to write an application that doesn't involve AJAX. The good news is that Cypress allows you, the developer, to decide the best strategy to handle these types of requests.

In true integration tests, you'd typically allow your application to make real requests, thus ensuring your server responds with the correct response.

However, when writing unit tests, you never allow real requests to go out, instead you mock them. This is beneficial not only because it's faster, but it allows you to easily test edge cases, and even build out your application ahead of the server.

Cypress supports both of these options.

#### Choosing the Right Strategy

Ideally, throughout your test/development cycle, you'll want to mock as many requests as possible. Cypress makes handling AJAX calls simple and easy to debug.

However, we recommend writing *some* tests without mocking the **critical path** of your application. A great example is a `user login` system. You'll probably want to have real integration tests around this and login as a real user would.

#### Mocking Responses

Cypress has everything you need when you decide to mock responses. It's API is designed to be as easy, flexible, and obvious as possible. It additionally attempts to make debugging the request / response lifecycle incredibly easy.

Mocking a response is completely transparent to your application. Your application won't know that the response is mocked. Therefore it requires no code changes. In Cypress you can simulate network delay, automatically send a response, change the status, the response body, headers, etc.

Additionally you can configure the Cypress `server` to ignore certain request patterns. This is useful when your application fetches javascript templates or source files.

#### Allowing requests to go to a server

Whenever a request *really* goes out to the server, you will need to ensure your server is capable of handling that request. For instance, if you were to `POST` to `/users/123/comments` to create a new user comment, your server will need to already have a user with `{id: 123}` in the database.

Therefore most integration tests usually involve prepping / scaffolding out the database prior to the requests happening. Additionally after tests run, you need to clean out those records.

Cypress [has an example of this strategy](https://github.com/cypress-io/cypress-examples) here. We are currently building adapters for common back-ends, and when these are ready, talking to your server will be much simpler.

In the mean time, you'll need to pre-seed your database with fixtures so it can accept requests. This may mean creating some fake users ahead of running your tests. This isn't ideal, but it is possible to do today.

Once we've built the adapter for your back-end, you'll be able to communicate with your server in real-time while your tests run. You'll be able to easily seed the database, clean it out between tests, and even ask about updated records, emails sent, or anything else.

#### Mix and Match

There's nothing stopping you from mixing and matching these strategies by mocking and sending real requests. For instance, you may decide to not use mocks for the **happy path** of a feature, to ensure it's really working top to bottom, but then mock the remaining edge cases that come up.

## Routing
- explain setting up a server
- configuration options
- what this does
- creating routes (even before visiting)
- screenshots
- debugging

## Responding
- simulating delay
- response
- changing headers
- 404 responses

## Debugging
