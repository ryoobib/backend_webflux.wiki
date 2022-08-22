# Travis CI 자동화 도구 적용하기

![image](https://user-images.githubusercontent.com/61505572/185878141-da85315b-c7aa-4726-91cf-715d218b1cde.png)

위의 사진은 Travis 적용한 모습이다.

## 1. `.travis.yml` 파일 작성하기

![image](https://user-images.githubusercontent.com/61505572/185934695-f9dacfa8-1f2b-4505-929e-41c546c641a6.png)

위의 사진처럼 `.travis.yml` 파일을 src 폴더와 같은 위치에 만든다.

```` bash
before_install: // gradlew 명령 권한 부여
  - chmod +x gradlew
language: java // 프로젝트 사용 언어 지정
jdk:
  - openjdk11 // jdk 버전 지정

branches:
  only:
    - main // main 브랜치에 push가 가해지면 travis 동작
cache:
  directories:
    - '$HOME/.m2/repository'
    - '$HOME/.gradle'

script: "./gradlew clean build" // travis 동작 시, 수행할 명령어
notifications:
  email:
    recipients:
      - your email address

````
## 2. 윈도우 사용자인 경우, 아래의 명령어를 터미널에 입력

```` bash
  git update-index --add --chmod=+x gradlew
````

```` bash
./gradlew clean build
````

## 3. main 브랜치에 커밋 푸시하기


!! github에서 추가해야 하는 설정 !!

[settings] -> [webhook] -> [add] -> [travis 추가하기]

!! travis에서 추가해야 하는 설정 !!

[travis 접속] -> [github 계정으로 회원가입하기] -> [plan] -> [free로 카드 등록] -> [repository 등록]