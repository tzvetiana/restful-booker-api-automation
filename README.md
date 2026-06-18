## RESTful Booker API Automation

### Project

This project contains automated API tests for the Restful Booker public API.

API documentation: 
https://restful-booker.herokuapp.com/apidoc/index.html

Tested endpoints:
- Create Booking
- Retrieve Booking by id
- Update Booking
- Partial update booking without auth (negative test)

### How to run tests in Postman and Newman:

Postman:
1. Install Postman from https://www.postman.com/downloads/
2. Import collection from /automation/Restful-Booker_API_Tests.postman_collection.json
3. Import environment from /automation/Restful-Booker_API.postman_environment.json
4. Select the environment
5. Run the collection

Newman:
1. Install Node.js from https://nodejs./org/
2. Verify installation:
   ```bash
   node -v
   npm -v
   ```
3. Install Newman:
   ```bash
   npm install -g newman
   ```
4. Run the collection
   ```bash
   newman run Restful-Booker_API_Tests.postman_collection.json -e Restful-Booker_API.postman_environment.json
   ```



### Why I chose this framework:

I chose Postman and Newman because they are a good option for API automation. They allow me to create and validate requests quickly, use environment variables, prepare test data with pre-request scripts, and run the collection from the command line with Newman. For this project, the main focus is validating API behavior and end-to-end request flow.


### One limitation of the currect setup:

The current setup creates temporary booking records during the test run and does not include a cleanup step afterward. This is acceptable for the public booking API, but in a real project I would add a cleanup logic, such as deleting created test records after validation, so repeated runs do not leave unnecessary data in the environment.
