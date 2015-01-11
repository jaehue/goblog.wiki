## 1. revel 설치하기

먼저 [revel 공식 웹싸이트 tutorial 페이지](http://revel.github.io/tutorial/gettingstarted.html)를 참고하여 revel을 설치한다.

설치 완료후 `revel` 도구가 정상적으로 동작하는지 확인해보자.

```
$ revel help
~
~ revel! http://revel.github.io
~
usage: revel command [arguments]

The commands are:

    new         create a skeleton Revel application
    run         run a Revel application
    build       build a Revel application (e.g. for deployment)
    package     package a Revel application (e.g. for deployment)
    clean       clean a Revel application's temp files
    test        run all tests from the command-line

Use "revel help [command]" for more information.
```

## 2. 블로그 어플리케이션 만들기

터미널에서 GOPATH의 src 디렉토리로 이동한 다음 `revel new goblog`를 입력한다.

```
$ cd $GOPATH/src

$ revel new goblog
~
~ revel! http://revel.github.io
~
Your application is ready:
   /Users/jaehuejang/Documents/workspace/go/src/goblog

You can run it with:
   revel run goblog
```

이 명령은 'goblog' 웹어플리케이션을 blog 디렉토리에 생성한다.

## 3. 데이터베이스 설정

데이터베이스 설정 정보는 `app.conf` 파일에 입력한다. 설정 파일의 default 영역에 다음과 같이 입력한다.

```
# database
db.import = github.com/mattn/go-sqlite3
db.driver = sqlite3
db.spec   = :memory:
```

> NEXT: [[Hello World]]