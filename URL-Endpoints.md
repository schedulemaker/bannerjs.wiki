This page contains documentation for the Banner endpoints used to retrieve data. Any required params to be sent with the request are included as well as what the optimal value (used by BannerJS for max performance).

# Base URL
Varies by school, see the config file for each university to find this.
# Base path for all endpoints
`/StudentRegistrationSsb/ssb`

***
The following 2 endpoints require both a session ID and cookie be sent with the request. Perform a GET or POST request to `<base URL>/StudentRegistrationSsb/ssb/term/search` with the following params:
   * `term` - a valid term code

and save the values from the `set-cookie` header. Use the cookie value when performing a request to the following endpoints.

**Note**: These need to be reset after each request the the respective endpoint by repeating the `POST` request. The reset _does not_ need to be done between subsequent requests if they are to different endpoints.

## `/searchResults`
### Required params:
Key|Value| Notes
---|---|---
`pageOffset`|Any number| While the server will accept any value, it is most useful to leave this value at `0`. If paginating results, note that this number represents the number of _results_ offset by, _not_ the page number
`pageMaxSize`|`-1` OR (`1-500`)| The server will return at most 500 results in a single request. `-1` can be used if requesting a single subject to return all results
`txt_term`|A valid term code
`txt_subject`|One or more subject codes concatenated with a comma|If sending raw, make sure to URL encode
`chk_open_only`|`true`, or blank|Determines whether the server will send back sections that are full or not

### Returns
A JSON object witht he following (relevant) properties:
* `totalCount` - The total number of sections returned by Banner
* `data` - An array of JSON objects with the following structure:
```
{
    "courseReferenceNumber": "38351",
    "courseNumber": "0822",
    "subject": "CIS",
    "sequenceNumber": "001",
    "campusDescription": "Main",
    "scheduleTypeDescription": "Base Lecture",
    "courseTitle": "Technological Horizons: Information Technology in the 21st Century",
    "maximumEnrollment": 30,
    "enrollment": 4,
    "seatsAvailable": 26,
    "waitCapacity": 100,
    "waitCount": 0,
    "waitAvailable": 100,
    "openSection": true,
    "subjectCourse": "CIS0822",
    "faculty": [
      {
        "bannerId": "906797401",
        "displayName": "<name>",
        "emailAddress": "<email>",
        "primaryIndicator": true,
      }
    ],
    "meetingsFaculty": [
      {
        "meetingTime": {
          "beginTime": "1000",
          "building": "WCHMAN",
          "buildingDescription": "Wachman Hall",
          "campus": "MN",
          "campusDescription": "Main",
          "endTime": "1050",
          "friday": true,
          "meetingType": "LEC",
          "meetingTypeDescription": "Lecture",
          "monday": true,
          "room": "00306",
          "saturday": false,
          "sunday": false,
          "thursday": false,
          "tuesday": false,
          "wednesday": true
        }
      }
    ],
    "sectionAttributes": [
      {
        "code": "GS",
        "description": "GenEd Science &amp; Technology",
      }
    ]
  }
```

## `/courseSearchResults`
### Required params:
Key|Value| Notes
---|---|---
`pageOffset`|Any number| While the server will accept any value, it is most useful to leave this value at `0`
`pageMaxSize`|`-1` OR (`1-500`)| The server will return at most 500 results in a single request. `-1` can be used if requesting a single subject to return all results
`txt_term`|A valid term code
`txt_subject`|One or more subject codes concatenated with a comma, OR not included with request|If sending raw, make sure to URL encode. 

### Returns
A JSON object witht he following (relevant) properties:
* `totalCount` - The total number of sections returned by Banner
* `data` - An array of JSON objects with the following structure:
```
{
      "id": 8307,
      "termEffective": "201436",
      "courseNumber": "2101",
      "subject": "ACCT",
      "subjectCode": "ACCT",
      "college": "Business & Mngmnt, Fox School",
      "collegeCode": "BU",
      "department": "Business:Accounting",
      "departmentCode": "1502",
      "courseTitle": "Financial Accounting",
      "durationUnit": null,
      "numberOfUnits": null,
      "attributes": null,
      "gradeModes": null,
      "ceu": null,
      "courseScheduleTypes": null,
      "courseLevels": null,
      "creditHourHigh": null,
      "creditHourLow": 3,
      "creditHourIndicator": null,
      "lectureHourLow": null,
      "lectureHourHigh": null,
      "lectureHourIndicator": null,
      "billHourLow": 3,
      "billHourHigh": null,
      "billHourIndicator": null,
      "labHourLow": null,
      "labHourHigh": null,
      "labHourIndicator": null,
      "otherHourLow": null,
      "otherHourHigh": null,
      "otherHourIndicator": null,
      "description": null,
      "subjectDescription": "Accounting",
      "courseDescription": "Basic concepts and principles underlying the preparation and use of financial statements. Among the ",
      "division": "Undergraduate",
      "termStart": "200836",
      "termEnd": "999999",
      "preRequisiteCheckMethodCde": "C",
      "anySections": null
    }
```

### `/searchResults/getcourseDescription`
### Required params:
Key|Value| Notes
---|---|---
`term`|A valid term code
`courseReferenceNumber`|A valid CRN| 

### Returns
A string containing the course description

***

## The following endpoints all have `/classSearch` prepended:

### Endpoints that do not require any params:

* ### `/get_campus`

* ### `/get_college`

* ### `/get_attribute`

* ### `/get_instructionalMethod`

* ### `/get_partOfTerm`

* ### `/get_session`

### Returns
An array of JSON objects with the following properties:
* `code` - Abbreviation for the item
* `description` - The full name of the item

### `/getTerms`

### Required Params
Key|Value| Notes
---|---|---
`offset`|Any number| While the server will accept any value, it is most useful to leave this value at `1`
`max`|Any number| While the server will accept any value, it is most useful to leave this value at `-1`

### Returns
An array of JSON objects with the following properties:
* `code` - A numeric term code
* `description` - The full name of the term

### Endpoints that require the following params:
Key|Value| Notes
---|---|---
`term`|A valid term code
`offset`|Any number| While the server will accept any value, it is most useful to leave this value at `1`
`max`|Any number| While the server will accept any value, it is most useful to leave this value at `-1`

* ### `/get_subject`

* ### `/get_subjectcoursecombo`

### Returns
An array of JSON objects with the following properties:
* `code` - Abbreviation for the item
* `description` - The full name of the item

### `/get_instructor`
### Required params:
Key|Value| Notes
---|---|---
`term`|A valid term code
`offset`|Any _positive_ number| Should be set to `1`
`max`|Any _positive_ number| This endpoint deviates from the previous ones, which all accept -1 to return all items. Here you must specify a positive `max` value. **Note**: the request time increases quickly with a large value. Timings point to `100` being the best ratio of amount of data vs response time

### Returns
An array of JSON objects with the following properties:
* `code` - A numerical ID code for the given instructor
* `description` - The instructor's name


***

# Codes
## Term Codes
Term codes adhere to the following pattern: 

`yyyy` + a 2 digit suffix depending on the semester. Varies by school. Term codes can be obtained through the `getTerms()` method.