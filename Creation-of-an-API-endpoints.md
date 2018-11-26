## Challenge 2
This section requires the creation of the iReporter Application Programming Interface (API) endpoints as a specification section. This section requires the use of data structures for structuring data instead of a database.

The challenge runs for not more than a week, so from _Sunday 25th/Nov/2018_ to _Friday, 30th/Nov/2018_ although I will only have three or two days for this, due to undetermined circumstances.

A pull request on GitHub is required for each feature in the challenge and then after, it is required to merge into the develop branch.

### Guideline Procedures
1. Setting up the linting library to ensure that the work follows the specific style guide for requirements.
2. Setting up the Flask framework
3. On Pivotal Tracker, this requires the creation of user stories to setting up and testing the API endpoints that do the following operations with data structures
   * creation of a red-flag record
   * getting all red-flag records
   * getting a specific red-flag record
   * editing a specific red-flag record
   * deleting a red-flag record
4. Versioning the API with URL versioning starting, with the letter “v”. A simple ordinal number would be appropriate and avoid dot notation such as 2.5 just as this example, https://somewebapp.com/api/v1/users​.
5. Using separate branches for each feature, create version 1 (v1) of your RESTful API to front-end pages.
6. Writing of unit tests for all API endpoints.
7. On Pivotal Tracker, the creation of user stories to capture any other tasks not captured above. The story format can be feature, bug or chore for this challenge.
8.  Setting up the server side of the application using the specified Flask framework.
9. Ensuring to test all endpoints and see that they work using Postman.
10.  Integrating ​TravisCI​ for Continuous Integration in your repository (with ​ReadMe​ badge).
11. Integrate test coverage reporting (e.g. Coveralls) with a badge in the ​ReadMe.
12. Obtaining CI badges (e.g. from Code Climate and Coveralls) and add to ​ReadMe.
13. Ensure the app gets hosted on ​Heroku.
14.  At the minimum, the API endpoints should be listed under the ​API endpoints
specification​ on page 14 working. Also, refer to the​ ​entity specification​ on page 13 for the minimum fields that must be present in your data models.

### API Response Specification
The API endpoints should respond with a JSON object specifying the HTTP ​status​ code, and either a ​data​ property (on success) or an ​error property​ (on failure). When present, the ​data property is always an ​array​, even if there’s none, one, or several items within it.

**On Success**

```json
{
    'status' : 200,
    'data' : {...}
}
```

**On Error**

```json
{
    'status' : 404,
    'error' : 'relevant-error-message'
}
```

The status codes above are provided as samples, and by no way specify that all success responses should have ​200​ or all error responses should have ​400.

