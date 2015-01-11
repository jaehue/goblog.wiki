필수 기능을 모두 갖춘 블로그가 완성되었다. 
이제 실제 운영환경에 배포하여 블로그를 사용해보자.
이번 포스트에서는 Heroku에 배포하는 과정을 소개한다.

Revel 프로젝트에서는 [revel용 Heroku 빌드팩](https://github.com/revel/heroku-buildpack-go-revel/blob/master/README.md)을 제공한다. 
revel용 Heroku 빌드팩을 활용하여 Heroku에 배포를 해 보자.

## Setup

1. Create .godir
  ```
  $ echo goblog > .godir
  
  $ git add .godir
  
  $ git commit .godir -m 'add .godir'
  ...
  ```
2. Remove `routes/` in .gitignore file
  - .gitignore file   
  ```
  test-results/
  tmp/
  ```
3. Add routes.go file
  ```
  $ git add app/routes/routes.go
  
  $ $ git commit -a -m 'Add routes.go file'
  ...
  ```
4. Create heroku app
  ```
  $ heroku create -b https://github.com/revel/heroku-buildpack-go-revel.git
  Creating fierce-citadel-7377... done, stack is cedar-14
  BUILDPACK_URL=https://github.com/revel/heroku-buildpack-go-revel.git
  https://fierce-citadel-7377.herokuapp.com/ | https://git.heroku.com/fierce-citadel-7377.git
  Git remote heroku added
  ...
  ```
  
5. Create database
  ```
  $ heroku addons:add heroku-postgresql:hobby-dev
  Adding heroku-postgresql:hobby-dev on fierce-citadel-7377... done, v7 (free)
  Attached as HEROKU_POSTGRESQL_GRAY_URL
  Database has been created and is available
   ! This database is empty. If upgrading, you can transfer
   ! data from another database with pgbackups:restore.
  Use `heroku addons:docs heroku-postgresql` to view documentation.
  
  $ heroku config | grep HEROKU_POSTGRESQL
  HEROKU_POSTGRESQL_GRAY_URL: [YOUR_DATABASE_CONNECTION_URL]
  ```
6. Set production database settings in app.conf file
  - conf/app.conf
  ```
  [prod]
  ...
  db.import = github.com/lib/pq
  db.driver = postgres
  db.spec   = ${HEROKU_POSTGRESQL_GRAY_URL}
  ...
  ```

Complete!
  
  

## Deploy

```
$ git push heroku master
Counting objects: 350, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (334/334), done.
Writing objects: 100% (350/350), 118.16 KiB | 0 bytes/s, done.
Total 350 (delta 165), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote:
remote: -----> Fetching custom git buildpack... done
remote: -----> Revel app detected
remote: -----> Installing go1.3... done
remote:        Installing Virtualenv... done
remote:        Installing Mercurial... done
...
```