# Welcome to the golang wiki!
This Wiki is used to personal project API Event Organizer Apps

## User Register
### Request
`POST` /user/register
```
{
	"email" : "tanjung@gmail.com",
	"Password" : "password",
	"name" : "Tanjung"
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
        "email": "tanjung@gmail.com",
        "name": "Tanjung",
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
    "email"	: "erwindo@gmail.com",
    "password" : "password"
}
```
### Response
```
{
    "success": true,
    "message": "success",
    "data": {
        "id": 1,
        "created_at": "0001-01-01T00:00:00Z",
        "updated_at": "0001-01-01T00:00:00Z",
        "email": "erwindo@gmail.com",
        "name": "Erwindo",
        "role": "user",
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
            "id": 1,
            "created_at": "2020-02-15T22:18:25.954776+07:00",
            "updated_at": "2020-02-15T22:18:25.954776+07:00",
            "email": "erwindo@gmail.com",
            "name": "Erwindo",
            "role": "user",
            "event_organizer": {
                "name_eo": "Hello Event",
                "ktp_number": "1234567890KTP",
                "ktp_photo": "file:///Users/macbook/Pictures/GOPHER_MIC_DROP.png",
                "siup_number": "1234567890SIUP",
                "is_verify": false
            }
        },
        {
            "id": 2,
            "created_at": "2020-02-15T22:34:14.998465+07:00",
            "updated_at": "2020-02-15T22:34:14.998465+07:00",
            "email": "sianipar@gmail.com",
            "name": "Sianipar",
            "role": "user",
            "event_organizer": {
                "is_verify": false
            }
        },
        {
            "id": 3,
            "created_at": "2020-02-16T01:18:21.342855+07:00",
            "updated_at": "2020-02-16T01:18:21.342855+07:00",
            "email": "ridho@gmail.com",
            "name": "Ridho",
            "role": "user",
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
        "id": 1,
        "created_at": "0001-01-01T00:00:00Z",
        "updated_at": "0001-01-01T00:00:00Z",
        "email": "erwindo@gmail.com",
        "name": "Erwindo",
        "role": "user",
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
```
{
	"id" : 1,
	"event_organizer" : {
		"name_eo" : "EO Event Name",
		"ktp_number" : "1234567890KTP",
		"ktp_photo" : "file:///Users/macbook/Pictures/picture.png",
		"siup_number" : "1234567890SIUP"
	}
}
```
### Response
```
{
    "success": true,
    "message": "success",
    "data": {
        "id": 1,
        "created_at": "0001-01-01T00:00:00Z",
        "updated_at": "0001-01-01T00:00:00Z",
        "event_organizer": {
            "name_eo": "EO Event Name",
            "ktp_number": "1234567890KTP",
            "ktp_photo": "file:///Users/macbook/Pictures/picture.png",
            "siup_number": "1234567890SIUP",
            "is_verify": false
        }
    }
}
```