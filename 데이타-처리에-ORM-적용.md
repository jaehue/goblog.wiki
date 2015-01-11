데이터 처리에 ORM 프레임워크를 적용해보자. 다양한 ORM 프레임워크들이 있지만 여기서는 [gorm](https://github.com/jinzhu/gorm)을 사용해보기로 한다. 

## 1. gorm 초기 설정

app/controller 경로에 gorm.go 파일을 생성하고 다음과 같이 코드를 작성한다.

```
package controllers

import (
  "github.com/jinzhu/gorm"  // ➊ gorm 패키지 임포트
  "github.com/revel/revel"
  "goblog/app/models"
)

var (
  db gorm.DB
)

// ➋ GormController 정의
type GormController struct {
  *revel.Controller
  Txn *gorm.DB
}

// ➌ 데이터베이스 초기화
func InitDB() {
  var (
    driver, spec string
    found        bool
  )

  // Read configuration.
  if driver, found = revel.Config.String("db.driver"); !found {
    revel.ERROR.Fatal("No db.driver found.")
  }
  if spec, found = revel.Config.String("db.spec"); !found {
    revel.ERROR.Fatal("No db.spec found.")
  }

  // Open a connection.
  var err error
  db, err = gorm.Open(driver, spec)
  if err != nil {
    revel.ERROR.Fatal(err)
  }

  // Enable Logger
  db.LogMode(true)
  migrate()
}

// ➍ 테이블 생성
func migrate() {
  db.AutoMigrate(&models.Post{}, &models.Comment{})
}

// ➎ 트랜잭션 설정
// Begin a transaction
func (c *GormController) Begin() revel.Result {
  c.Txn = db.Begin()
  return nil
}

// Rollback if it's still going (must have panicked).
func (c *GormController) Rollback() revel.Result {
  if c.Txn != nil {
    c.Txn.Rollback()
    c.Txn = nil
  }
  return nil
}

// Commit the transaction.
func (c *GormController) Commit() revel.Result {
  if c.Txn != nil {
    c.Txn.Commit()
    c.Txn = nil
  }
  return nil
}

// ➏ 웹어플리케이션 초기화 로직 등록
func init() {
  revel.OnAppStart(InitDB)
  revel.InterceptMethod((*GormController).Begin, revel.BEFORE)
  revel.InterceptMethod((*GormController).Commit, revel.AFTER)
  revel.InterceptMethod((*GormController).Rollback, revel.FINALLY)
}
```

위 코드를 한번 분석해보자

1. gorm 패키지 임포트   
   gorm를 사용하기 위해 패키지를 임포트 하였다. 먼저 콘솔에서 `go get github.com/jinzhu/gorm`으로 개발 PC에 gorm 패키지를 설치해주어야 한다.
2. GormController 정의   
   컨트롤로 타입으로 사용할 GormController를 정의해주었다. GormController는 revel의 기본 컨트롤러인 `*revel.Controller`에 컨트롤러에서 데이터 처리를 하기 위해 추가로 `Txn *gorm.DB`를 embeded type으로 정의해주었다. GormController 컨트롤러의 embedded type으로 사용될 것이다.
3. 데이터베이스 초기화   
   revel 프로젝트의 설정파일인 `app.conf` 파일로부터 데이터베이스 설정 정보를 가져와(`revel.Config.String()` 메쏘드 사용) 데이터베이스 커넥션을 생성하였다. `app.conf` 파일에 정의된 설정정보를 사용하는 방법은 [revel 공식 매뉴얼](http://revel.github.io/manual/appconf.html)을 참고한다.
4. 테이블 생성   
   웹어플리케이션 구동시 테이블을 생성하도록 했다. gorm.DB의 `AutoMigrate` 메쏘드는 struct의 변경사항을 인지해서 데이터베이스 테이블에 반영한다. 테이블이 존재하지 않는 경우는 새로 생성하고, 이미 존재하는 경우 테이블 컬럼과 struct의 field를 비교해서 추가된 field를 새로운 컬럼으로 생성한다.
5. 트랜잭션 설정   
   데이터 처리시 트랜잭션 관리를 위한 코드를 작성해주었다.
6. 웹어플리케이션 초기화 로직 등록   
   `init()` 함수에서 처리할 초기화 로직을 등록하였다.   
   먼저 웹어플리케이션 구동시 `InitDB()`함수를 수행하도록 했고, GormController의 모든 액션마다 Begin, Commet, Rollback을 처리하도록 Interceptor로 등록해주었다. Interceptor에 대해서는 [revel 공식 매뉴얼](http://revel.github.io/manual/interceptors.html)를 참고한다.

## 2. gorm을 사용하여 데이터 처리

다음으로는 컨트롤러에서 native query로 처리하던 작업을 ORM 방식으로 처리하도록 변경해보자.

app/controllers/post.go 파일을 아래와 같이 수정한다.

```
package controllers

import (
  "github.com/revel/revel"
  "goblog/app/models"
  "goblog/app/routes"
)

// ➊ GormController를 embedded type으로 지정
type Post struct {
  GormController
}

// ➋ Order메쏘드와 Find 메쏘드를 통해 전체 post 조회
func (c Post) Index() revel.Result {
  var posts []models.Post
  c.Txn.Order("created_at desc").Find(&posts)
  return c.Render(posts)
}

// ➌ First 메쏘드를 통해 id에 해당하는 포스트 조회
func (c Post) Show(id int) revel.Result {
  var post models.Post
  c.Txn.First(&post, id)
  c.Txn.Where(&models.Comment{PostId: id}).Find(&post.Comments)
  return c.Render(post)
}

// ➍ Save 메쏘드를 통해 포스트 수정
func (c Post) Update(id int, title, body string) revel.Result {
  var post models.Post
  c.Txn.First(&post, id)
  post.Title = title
  post.Body = body

  c.Txn.Save(&post)
  return c.Redirect(routes.Post.Show(id))
}

// ➎ Create 메쏘드를 통해 포스트 생성
func (c Post) Create(title, body string) revel.Result {
  post := models.Post{Title: title, Body: body}
  c.Txn.Create(&post)
  return c.Redirect(routes.Post.Show(int(post.Id)))
}

func (c Post) New() revel.Result {
  post := models.Post{}
  return c.Render(post)
}

func (c Post) Edit(id int) revel.Result {
  var post models.Post
  c.Txn.First(&post, id)
  return c.Render(post)
}

// ➏ Delete 메쏘를 통해 포스트 삭제
func (c Post) Destroy(id int) revel.Result {
  c.Txn.Where("post_id = ?", id).Delete(&models.Comment{})
  c.Txn.Where("id = ?", id).Delete(&models.Post{})
  return c.Redirect(routes.Post.Index())
}
```

gorm을 사용한 코드는 다음과 같다.

1. GormController를 embedded type으로 지정
2. Order메쏘드와 Find 메쏘드를 통해 전체 post 조회
3. First 메쏘드를 통해 id에 해당하는 포스트 조회   
   연관된 Comment도 조회(`c.Txn.Where(&models.Comment{PostId: id}).Find(&post.Comments)`)
4. Save 메쏘드를 통해 포스트 수정
5. Create 메쏘드를 통해 포스트 생성
6. Delete 메쏘를 통해 포스트 삭제   
   연관된 Comment도 삭제(`c.Txn.Where("post_id = ?", id).Delete(&models.Comment{})`)

코멘트 컨트롤러에서도 gorm를 사용하여 데이터 처리를 하도록 수정해보자.
app/controllers/comment.go 파일을 다음과 같이 수정한다.

```
package controllers

import (
  "github.com/revel/revel"
  "goblog/app/models"
  "goblog/app/routes"
)

type Comment struct {
  GormController
}

func (c Comment) Create(postId int, body, commenter string) revel.Result {
  comment := models.Comment{PostId: postId, Body: body, Commenter: commenter}
  c.Txn.Create(&comment)
  return c.Redirect(routes.Post.Show(postId))
}

func (c Comment) Destroy(postId, id int) revel.Result {
  c.Txn.Where("id = ?", id).Delete(&models.Comment{})
  return c.Redirect(routes.Post.Show(postId))
}
```

gorm의 자세한 사용방법은 [gorm의 README 문서](https://github.com/jinzhu/gorm)를 참고한다.

> PREV: [[리팩토링]]   
> NEXT: [[로그인 및 보안]]