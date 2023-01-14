
# Features
- REST API이며 DjangoRestFrameWork를 사용하지 않고 개발해보기
- View에서 Exception Type Hinting 적용
- Middleware Exception Handling 적용
- django management를 이용한 초기 셋팅 명령어 적용하기
- Makfile을 이용하여 command 관리하기

# Thought
- `apps` 밑에 `layer`를 두어 계층을 구분하려 했음
  - `resource` 단위로 구분하고 그 밑에 다시 layer를 두는 방법도 좋을 듯
    ```text
    예시..
    member
     - service
     - dto
     - view
    ``` 
- 로그인에 실패한 경우 Response로써 어떤 내용을 알려줄까?
  - 보안 측면에서 어떤 입력의 결과값을 알려주는 형태는 올바르지 않다고 봄
    - Ex) MemberDoesNotExist, MemberPasswordNotMatched
  - 단순히 로그인에 실패했다는 메시지를 전달하는게 좋을듯 함
    - `MemberLoginFailError`