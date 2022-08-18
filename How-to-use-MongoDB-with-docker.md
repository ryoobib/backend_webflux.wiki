
# 도커를 이용한 몽고디비 사용하기

1. 터미널 접속하기

인텔리제이 하단에 [Terminal] 탭에서 진행했습니다.

2. 도커 허브에서 몽고디비 이미지 내려 받기

```` bash
 docker pull mongo
````

3. 몽고디비 컨테이너 생성하기

- 프로젝트 폴더 내에 `docker-compose.yml` 파일 생성하기

```` bash
version: "3"
services:
  mongodb:
    image: mongo
    container_name: mongo_test
    volumes:
      - ./data/db:/data/db
    ports:
      - "27017:27017"
````
> volumes 는 몽고디비 컨테이너를 삭제해도 그 데이터는 남기기 위해 설정해두었습니다.
- `application.yml` 파일에 아래와 같이 DB 설정 해주기

```` bash
spring:
  data:
    mongodb:
      uri: mongodb://0.0.0.0:27017/ryoobibRepository
````

4. 프로젝트 `run`하기

5. 컨테이너 실행하기

- 터미널에서 아래 명령어 입력하기

```` bash
docker-compose up
````
