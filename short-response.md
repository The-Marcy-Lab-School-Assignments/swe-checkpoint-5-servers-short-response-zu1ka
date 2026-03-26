Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**
A server is a computer or program that stores, processes, and delivers data to other computers called clients over a network. When you open a website in your browser, your browser acts as the client and sends a request to a server, which then responds with the data needed to display the page. Servers are always listening for incoming requests and are designed to handle many users at once.

The HTTP request-response cycle is how clients and servers communicate. A client sends an HTTP request that includes four key parts: the method, which is the action you want, like GET to retrieve data or POST to send data; the endpoint, which is the specific URL path like /api/users; the headers, which provide extra information such as content type or authentication; and sometimes a body, which is the actual data being sent, usually with POST or PUT requests. The server processes this request and sends back an HTTP response, which includes a status code such as 200 for success or 404 for not found; headers, which are metadata about the response; and a body, which is the requested data like HTML, JSON, or an error message.

A helpful analogy is a restaurant. The client is the customer and the server is the kitchen. The request is like placing an order: the method is the type of request, the endpoint is the specific item on the menu, the headers are special instructions like dietary restrictions, and the body is any extra details like customization. The response is the meal being delivered: the status code tells you if the order was successful, the headers give extra information like how hot the plate is, and the body is the actual food you receive.

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**

Middleware in Express is a function that sits between a client’s request and the server’s final response. It has access to the request and response objects and can perform tasks like logging, authentication, parsing request data, or modifying the request before it reaches the route handler. Unlike a regular controller, which directly handles a specific route and sends a response, middleware can run on multiple routes or even all routes, acting as a reusable step in the request-processing pipeline.

The next() function is used inside middleware to pass control to the next middleware function or route handler. Without calling next(), the request will hang because Express won’t know it should continue processing.

An example of middleware is authentication. For instance, you might have a middleware that checks if a user is logged in before allowing access to certain routes. If the user is authenticated, the middleware calls next() to continue to the controller; otherwise, it can send a 401 Unauthorized response.

Example:

```js
const checkAuth = (req, res, next) => {
  if (req.user) {
    next(); // user is logged in, continue to route
  } else {
    res.status(401).send("Unauthorized");
  }
};

// Apply middleware to a route
app.get("/dashboard", checkAuth, (req, res) => {
  res.send("Welcome to your dashboard!");
});
```

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**

Using API keys in client-side code is dangerous because anyone can view your frontend code in the browser, meaning your keys could be exposed to the public. If someone gets your API key, they could abuse it, make unauthorized requests, or incur costs on your account. This can lead to security breaches, unexpected charges, or data leaks.

A backend server solves this problem using the "proxy" pattern. Instead of calling the external API directly from the frontend, the frontend sends requests to your backend server. The backend, which is secure and not visible to the public, adds the API key to the request and forwards it to the external API. The backend then returns the response to the frontend. This way, the API key is never exposed to users.

Environment variables stored in a .env file are used to securely keep sensitive information like API keys on the backend. Your code can access these variables without hardcoding the key, making it easy to manage keys across environments and keeping them hidden from public view.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**

1. Route Definition: Make sure the server actually has a route defined for PATCH /api/bookmarks/:id. If the route only exists for GET, POST, or PUT, Express will return a 404 because it doesn’t recognize the method and path combination.

2. URL and Route Parameters: Check that the URL in Postman matches the route exactly, including spelling, case, and the ID parameter. For example, if the server route is /api/bookmarks/:bookmarkId instead of /api/bookmarks/:id, the request won’t match and will return 404.

3. Middleware or Path Prefixes: Verify that any middleware, like app.use("/api/bookmarks", bookmarksRouter), is set up correctly. If the route is defined in a router but the router’s path prefix is wrong or missing, the full URL /api/bookmarks/1 won’t match any route, causing a 404.
