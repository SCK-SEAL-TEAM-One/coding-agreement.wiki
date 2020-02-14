# Authentication
## API Authentication
### คำอธิบาย : 
ใช้สำหรับการยืนยันตัวตนเข้าระบบ
### URL : api/v1/authentication/login
### METHOD : POST
#### Request
| ชื่อฟิลด์ | ชนิดของข้อมูล | อธิบาย |
|---------|----------|--------|
| agent_code | string (10) | รหัสของ Banking Agent |
| password | string (20) | password ที่ใช้ในการ Authentication |

#### Example
```json
{
    "agent_code": "johndoe",
    "password": "isylzjko"
}
```

#### Response
| ชื่อฟิลด์ | ชนิดของข้อมูล | อธิบาย |
|---------|----------|--------|
| token | string (256) | token ที่ใช้ในการติดต่อสื่อสารกับระบบ |
| pii_key | string (60) | Key สำหรับ Decrypt ข้อมูลที่ระบุตัวบุคคลได้ ได้แก่ ชื่อบัญชีและเลขบัญชี เป็นต้น |
* token จะมีการต่ออายุทุกครั้งที่เรียกใช้งาน API

#### Example
```json
// Success (status code: 200)
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImp0aSI6Ijc2ZWE5YzZmLTAzYWEtNDk3OS05MWJmLTg3MDFkYmRmNjA2NyIsImlhdCI6MTU0NTg5NTU3MCwiZXhwIjoxNTQ1ODk5MTcwfQ.Kn1UKyQyKlJb363cqKVxJlPXD1CUGh4z4nfmuL_Ddd8",
    "pii_key": "/B42ACdig2PBF4h1BTZodQv7btTNHKvqCkB/8DQQWYc="
}

```

#### Error response
```json
// Failed (status code: 401)
{
    "error_code": "E15010000",
    "error_message": "unauthorized"
}
```
