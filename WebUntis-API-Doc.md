## GET  https://mese.webuntis.com/WebUntis/api/token/new
Returns JWT object containing the following structure:
```
{
  "tenant_id": "0",  // School ID?
  "sub": "Displayname", // Displayname
  "roles": "STUDENT",  // Roles
  "iss": "webuntis",
  "locale": "de",
  "sc": "de",
  "user_type": "USER",  // user type
  "user_id": 0, // user id
  "host": "mese.webuntis.com", // host the api uses
  "sn": "OSZ IMT", // capitalized school name
  "scopes": "",
  "exp": 1689078736,  //session expire time
  "per": [],
  "iat": 1689077836,  //session expire time?
  "username": "user_name",
  "sr": "DE-BE",
  "person_id": 0 // person ID
}
```

## GET https://mese.webuntis.com/WebUntis/api/rest/view/v1/calendar-entry/detail?elementId={elementID}&elementType={elementType}&endDateTime=2023-07-11T15%3A00%3A00&homeworkOption=DUE&startDateTime=2023-07-11T13%3A30%3A00
Parameters:
- elementType int (usually 5 for classes)
- elementId int

Response:
```
{
    "calendarEntries": [
        {
            "absenceReasonId": null,
            "booking": null,
            "color": null,
            "endDateTime": "2023-07-11T15:00:00",
            "exam": null,
            "homeworks": [],
            "id": 0, // ID of the calendar event
            "integrationsSection": [],
            "klasses": [
                {
                    "displayName": "Klasse", // Display name of the klass
                    "hasTimetable": true,
                    "id": 0, // KlassenID
                    "longName": "", // Long name of the Klass
                    "shortName": "Klasse" // Short name of the Klass
                }
            ],
            "lesson": {
                "lessonId": 0, // ID of the lesson
                "lessonNumber": 0 // number of the lesson
            },
            "lessonInfo": null,
            "mainStudentGroup": null,
            "messengerChannel": null,
            "notesAll": "wir treffen uns an der Sporthalle", // notes about the lesson
            "notesAllFiles": [],
            "notesStaff": null,
            "notesStaffFiles": [],
            "originalCalendarEntry": null,
            "permissions": [
                "READ_HOMEWORK"
            ],
            "resources": [],
            "rooms": [
                {
                    "displayName": "Raum 1", // Display name of room
                    "hasTimetable": false,
                    "id": 0, // room id
                    "longName": "Raum Eins", // Long name of room
                    "shortName": "Raum 1", // Short name of room
                    "status": "REGULAR"
                }
            ],
            "singleEntries": [],
            "startDateTime": "2023-07-11T13:30:00",
            "status": "TAKING_PLACE",
            "students": [],
            "subType": {
                "displayInPeriodDetails": false,
                "displayName": "Unterricht",
                "id": 1
            },
            "subject": {
                "displayName": "Fach", // Display name of the subject
                "hasTimetable": false,
                "id": 0, // Subject ID
                "longName": "Fachname", // Long subject name
                "shortName": "Fach" // Short subject name
            },
            "substText": null,
            "teachers": [
                {
                    "displayName": "Teach1", // Teacher Display name 
                    "hasTimetable": false,
                    "id": 0, // Teacher ID
                    "imageUrl": null,
                    "longName": "Teacher Eins", // Long Teacher name
                    "shortName": "Tea1", // Short Teacher Name
                    "status": "REGULAR"
                },
                {
                    "displayName": "Teach2",
                    "hasTimetable": false,
                    "id": 0,
                    "imageUrl": null,
                    "longName": "Teacher Zwei",
                    "shortName": "Tea2",
                    "status": "REGULAR"
                }
            ],
            "teachingContent": "Unterrichtsinhalt der Stunde", // Teaching content of this lesson
            "teachingContentFiles": [],
            "type": "NORMAL_TEACHING_PERIOD",
            "videoCall": null
        }
    ]
}
```