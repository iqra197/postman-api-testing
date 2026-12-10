# Postman API Testing
API test automation practice using Postman and the free JSONPlaceholder API.

## What this project covers
- GET, POST, PUT and DELETE requests
- Automated checks for status codes, response time and response content
- A negative test (404 for a missing resource)
- An environment variable (`baseUrl`) instead of hard-coded URLs
- Running all requests together with the Collection Runner

## Tools
Postman, JavaScript (Postman test scripts), JSONPlaceholder (public practice API)

## How to run it
1. Import `API Test Practice.postman_collection.json` into Postman.
2. Create an environment with the variable `baseUrl` = `https://jsonplaceholder.typicode.com`.
3. Select the environment and run the collection with the Collection Runner.

## Result
All requests and tests pass in the Collection Runner.

## Author
Iqra Toheed Chughtai, Software Quality Assurance Engineer
