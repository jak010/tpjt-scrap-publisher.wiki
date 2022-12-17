# Home

# Funtional

## Member
- `POST: /api/member`, 사용자 로그인 
- `POST: /api/member/create`, 사용자 생성하기
- `GET: /api/member/list`, 사용자 목록조회

## Group
- `GET: /api/group/list`, 그룹 목록 조회
- `POST: /api/group/create`, 그룹 생성하기
- `GET: /api/group/<int:group_id>`,그룹 상세보기
- `POST: /api/group/<int:group_id>/member`, 그룹 멤버 추가
- `POST: /api/group/<int:group_id>/subscribe`, 그룹 구독 정보 추가

## Publish
- `POST: /api/publish/email/groups/<int:group_id>`, 그룹 멤버에 메일 전송
- `POST: /api/publish/email/member`, 사용자 메일 전송
