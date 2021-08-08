# API Testing -

An API (application programming interface) can be thought of as a bridge that initiates a conversation among the software components. It is a set of instructions that establishes a dialogue session between components of a software with another, like a user wishes to access a location via GPS, the necessary API will fetch the needful information from the server and generate a response to the user.

To state it very simply, an API is an interface that receives an input from the user and gets the response from a valid source.

## Few popular API's are -

Google Maps API - This API lets developers integrate Google Maps on a webpage or a mobile device.

YouTube API's - With this API, developers can integrate YouTube videos into an application or website.

Flicker API's - It is a photo sharing community. The Flicker API enables access to photos via any website where this API is present.

Twitter API's - This API lets developers to access Twitter data.

Amazon Product Advertising API - This API lets users access Amazon's product selection.


**When the API returns a response, either the result is a correct one or some output. It could one of the following:**

* Pass or Fail test
* Data or information
* A call to another API


## Need for API Testing:
Generally we conduct software testing to find bugs in an application, to offer an error free product to our clients. The performance of API is also important considering that it is responsible for processing user requests. An important dimension to API testing is security as well. If an API is vulnerable to security threats, the product as a whole may suffer and as a result we may lose out on our client base. If API fails to offer an edge, then irrespective of how easily an application is available, it won't gain acceptance among people.

## Beginning with API testing:
Before gearing up for testing the API, it is essential to take into consideration few important points:

1. The various aspects that need to be tested.
2. Select an environment that is best suitable for API testing.
3. The most important is to determine the target audience for whom the API is intended for.
4. The aspects that need to be tested.
5. Setting the priorities for testing.
6. Identifying the possible set of mishaps in the event of any failure.
7. Evaluating pass and fail results and determining the degree of impact it can have on the system.


### API testing Checklist:


# **1. HTTP Validations:**
1. While testing an API, HTTP methods like GET, HEAD, PUT, DELETE etc. are idempotent methods

2. Validate user authentication, trying to access an API using HTTP authentication header

3. Verifying various error/authentication codes, to ensure validation of a response. Some of the validation codes include 404 (server not found), 201 (request fulfilled), 204 (no content) and so on

4. 4xx vs 5xx errors are worth mentioning as they help to reflect client side and server side errors respectively.

5. To ensure best network performance, HTTP compression mechanisms should be applied to API’s being tested. (HTTP compression is a technique to facilitate efficient bandwidth between client and the server)

## 2. API Validations

1. An API must ideally support format conversion, say, JSON to XML or vice versa

2. Check with API version number to verify whether that specific version is compatible with the device being used

3. An API must be strong enough to handle bulk operations, therefore it is necessary to build an API in such a manner

4. Pagination is an important factor that helps to reduce unnecessary computations at the server, as pagination indexes a document in pages

5. An API must efficiently handle errors that arise during an application's duration of operation.

## 3. Content:

1. Type of contents such as +JSON, JSON HAL and XTML, should be included while testing an API, is an important aspect from an API testing perspective.

2. While taking RESTful API's into consideration, a feature named HATEOAS, an acronym for Hypermedia as the Engine of Application State, is a REST constraint provides an effective way for a client to interact with any network application.

3. An API's date and time must adhere to the time zone specifications meant for a particular locale


### Types of Tests to Perform on Your APIs


API testing typically involves the following practices:

1. Unit testing - Testing the functionality of individual operations.

2. Functional testing - Testing the functionality of broader scenarios, often using unit tests as building blocks for end-to-end tests. Includes test case definition, execution, validation, and regression testing.

3. Load testing - Validating functionality and performance under load, often by reusing functional test cases.

4. Runtime error detection - Monitoring an application the execution of automated or manual tests to expose problems such as race conditions, exceptions, and resource leaks.

5. Security testing - Includes penetration testing and fuzz testing as well as validating authentication, encryption, and access control.

6. Web UI testing - Performed as part of end-to-end integration tests that also cover APIs, enables teams to validate GUI items in the context of the larger transaction.

7. Interoperability testing - (SOAP only) Checking conformance to Web Services Interoperability profiles.

8. WS-* compliance testing - (SOAP only) Checking compliance to WS-* standards such as WS-Addressing, WS-Discovery, WS-Federation, WS-Policy, WS-Security, and WS-Trust.

9. Penetration testing - testing a computer system, network or Web application to find vulnerabilities that an attacker could exploit.

10. Fuzz-testing - massive amounts of purely random data, sometimes referred to as "noise" or "fuzz", is forcibly input into the system in order to attempt a forced crash, overflow, or other negative behavior. This is done to test the API at its absolute limits, and serves somewhat as a "worst case scenario".


![](https://bayergroup.sharepoint.com/:i:/r/sites/FarmRise-Engg-FarmRise-Engg-Test/Shared%20Documents/FarmRise-Engg-Test/Screenshot%201943-05-05%20at%206.04.45%20PM.png?csf=1&web=1&e=MlBEt6)

### Types of Bugs that API testing detects

> Fails to handle error conditions gracefully

> Unused flags

> Missing or duplicate functionality

> Reliability Issues. Difficulty in connecting and getting a response from API.

> Security Issues

> Multi-threading issues

> Performance Issues. API response time is very high.

> Improper errors/warning to a caller

> Incorrect handling of valid argument values

>  Response Data is not structured correctly (JSON or XML)


# An API example and a test matrix


Let’s assume a subset of our API is the /users endpoint, which includes the following API calls: 


|**API Call**|**Action**|
|------------|-------------|
|GET /users | List all users    |
|GET /users?name={username}| Get user by username|
|GET /users/{id}| Get user by ID|
|GET /users/{id}/configurations	| Get all configurations for user |
|POST /users/{id}/configurations| Create a new configuration for user|
|DELETE /users/{id}/configurations/{id}	| Delete configuration for user|
|PUT /users/{id}/configurations| update the existing configuration for user|
|PATCH /users/{id}/configuration/{id}	| Update configuration for user|


**Where {id} is a UUID, and all GET endpoints allow optional query parameters filter, sort, skip and limit for filtering, sorting, and pagination.** 
