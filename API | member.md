# Member Api
- `POST: /api/member`, 사용자 로그인 
- `POST: /api/member/create`, 사용자 생성하기
- `GET: /api/member/list`, 사용자 목록조회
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