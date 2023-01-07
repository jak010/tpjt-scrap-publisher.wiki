# Project Concept

- 자주 챙겨보는 블로그를 공유해서 보자.

# 개발 노트

- REST API이며 DjangoRestFrameWork를 사용하지 않고 개발해보기
- View에서 Exception Type Hinting 적용
- Middleware Exception Handling 적용

## Project Structure

### Layer
- exception
- service
- views
- orm

## Features

### Email 전송하기

django email을 이용한 email 전송
- google SMTP 활용
- Redis를 이용한 캐싱 처리 (django_redis)

### Utility

- django management를 이용한 초기 셋팅 명령어 등록



## Library

- django-jazzy
  -  fancy한 django admin page
- FeedParse를 이용해 RSS파싱
