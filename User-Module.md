## Tables

### users
| Field            | Constraints   | Type               | Description                                                                        |
|------------------|---------------|--------------------|------------------------------------------------------------------------------------|
| username         | NN, U         | VARCHAR(12)        |                                                                                    |
| password         | NN            | VARCHAR(255)       | Password must hash before save into persistence.                                   |


***


## Commands

### Login
`POST /user/login`
- ใช้สำหรับให้ User login

**Request body**
Name     | Type   | Required  | Value         |	 Rule                                  | Description                                         |
---------|--------|-----------|---------------|----------------------------------------|-----------------------------------------------------|
username | String |	Y     | user01        |	                                       |                                                     |
password | String |	Y     | pass          |	                                       |                                                     | 

**Response Example**
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlVzZXIwMSJ9.saNh8MedJAAeSWE06XH5M-2EcWny0ZFfvIS-qJjFfWk",
  }
}
```


