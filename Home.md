# Welcome to the golang wiki!
This Wiki is used to personal project API Event Organizer Apps

## User Register
### Request
`POST` /user/register
```
{
	"email" : "erwindosianipar@gmail.com",
	"Password" : "password",
	"name" : "Erwindo Sianipar"
}
```
### Response
```
{
    "success": true,
    "message": "success",
    "data": {
        "id": 4,
        "created_at": "0001-01-01T00:00:00Z",
        "updated_at": "0001-01-01T00:00:00Z",
        "email": "erwindosianipar@gmail.com",
        "name": "Erwindo Sianipar",
        "avatar": "default.png",
        "role": "user",
        "submission_status": "not_submit",
        "event_organizer": {
            "is_verify": false
        }
    }
}
```

## User Login
### Request
`POST` /user/login
```
{
	"email"	: "erwindosianipar@gmail.com",
	"password" : "password"
}
```
### Response
```
{
    "success": true,
    "message": "success",
    "data": {
        "id": 4,
        "created_at": "2020-02-17T16:22:58.402837+07:00",
        "updated_at": "2020-02-17T16:22:58.402837+07:00",
        "email": "erwindosianipar@gmail.com",
        "name": "Erwindo Sianipar",
        "avatar": "default.png",
        "role": "user",
        "submission_status": "not_submit",
        "event_organizer": {
            "is_verify": false
        }
    }
}
```

## Get All User
### Request
`GET` /user
### Response
```
{
    "success": true,
    "message": "success",
    "data": [
        {
            "id": 4,
            "created_at": "2020-02-17T16:22:58.402837+07:00",
            "updated_at": "2020-02-17T16:22:58.402837+07:00",
            "email": "erwindosianipar@gmail.com",
            "name": "Erwindo Sianipar",
            "avatar": "default.png",
            "role": "user",
            "submission_status": "not_submit",
            "event_organizer": {
                "is_verify": false
            }
        }
    ]
}
```

## Get User By ID
### Request
`GET` /user/{id}
### Response
```
{
    "success": true,
    "message": "success",
    "data": {
        "id": 4,
        "created_at": "2020-02-17T16:22:58.402837+07:00",
        "updated_at": "2020-02-17T16:22:58.402837+07:00",
        "email": "erwindosianipar@gmail.com",
        "name": "Erwindo Sianipar",
        "avatar": "default.png",
        "role": "user",
        "submission_status": "not_submit",
        "event_organizer": {
            "is_verify": false
        }
    }
}
```

## Delete a User
### Request
`DELETE` /user/{id}
### Response
```
{
    "success": false,
    "message": "User has been deleted."
}
```

## Upgrade a User to EO account
### Request
`POST` /user/upgrade
**form-data**
| key | value |
| -- | -- |
| id | 1 |
| name_eo | Programmer Summit |
| ktp_number | 1234567890 |
| ~~ktp_photo~~ | ~~ktp-file.png~~ |
| siup_number | 1234567890 |
### Response
```
{
    "success": true,
    "message": "success",
    "data": {
        "id": 1,
        "created_at": "2020-02-17T16:02:05.690905+07:00",
        "updated_at": "2020-02-17T16:02:05.690905+07:00",
        "email": "erwindo@gmail.com",
        "name": "Erwindo",
        "avatar": "default.png",
        "role": "event_organizer",
        "submission_status": "submitted",
        "event_organizer": {
            "name_eo": "Pora Event",
            "ktp_number": "1234567890KTP",
            "ktp_photo": "default.png",
            "siup_number": "1234567890SIUP",
            "is_verify": true
        }
    }
}
```

## Confirm User who requested a upgrade account
### Request
`PUT` /user/upgrade/handle
```
{
	"id" : {id},
	"submission_status" : "accepted"
}
```
### Response
```
{
    "success": true,
    "message": "success",
    "data": {
        "id": 1,
        "created_at": "2020-02-17T16:02:05.690905+07:00",
        "updated_at": "2020-02-17T16:02:05.690905+07:00",
        "email": "erwindo@gmail.com",
        "name": "Erwindo",
        "avatar": "default.png",
        "role": "user",
        "submission_status": "submitted",
        "event_organizer": {
            "name_eo": "Pora Event",
            "ktp_number": "1234567890KTP",
            "ktp_photo": "ktp-user-1-2cd5e2d395.png",
            "siup_number": "1234567890SIUP",
            "is_verify": false
        }
    }
}
```