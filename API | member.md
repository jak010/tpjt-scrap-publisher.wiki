# Member Api

## Content
 - [사용자 로그인](#사용자-로그인)
 - [사용자 생성하기](#사용자-생성하기)
 - [사용자 목록조회](#사용자-목록조회)


## Specification

### 사용자 로그인

- Method : `POST`
- URL: `/api/member/login`

#### Request
  - `email` : str
  - `password` : str

#### Response
- `200`, OK
    ```json
    {
        "session_key": "7hr1mtpqmgwgsusns7vqclnjl1s18899",
        "expire_date": "2023-01-28T16:20:31.294Z"
    }
    ```
    
---

### 사용자 생성하기

- Method : `POST`
- URL: `/api/member`

#### Request
  - `email` : str
  - `password` : str

#### Response

- `200`, OK
    ```json
    {
        "member_id": 26
    }
    ```

- `406`, Not Acceptable
    ```json
    {
        "error": "MEMBER CREATE FAIL",
        "debug": "PLEASE OTHER CREDENTIAL INPUT"
    }
    ```
---

###  사용자 목록조회
- Method : `GET`
- URL: `/api/member/list`

####  Response

- `200`, OK
    ```json
    {
        "items": [
            {
                "member_id": 2,
                "email": "test02@test.com",
                "last_login": "2022-12-24T04:23:17.162Z",
                "date_of_join": "2022-12-16T21:53:51.370Z",
                "is_active": false,
                "groups": [
                    {
                        "group_id": 1,
                        "name": "test"
                    }
                ]
            }
        ]
    }
    ```
