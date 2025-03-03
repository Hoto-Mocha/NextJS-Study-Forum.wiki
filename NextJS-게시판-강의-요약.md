# 1. 데이터베이스 생성
mongodb.com 접속

로그인 후 project 생성

Clusters에서 새로운 cluster 생성. 샘플 사용 체크해제

요금제와 클러스터 이름, 지역을 선택한 후 create deployment

security 탭의 Database Access로 이동해서 admin 계정 생성. 이 때 Built-in Role은 Atlas Admin으로 할 것

Network Access로 이동해서 IP 추가

Allow access from anywhere를 사용하거나 신뢰할 수 있는 IP를 추가

# 2. NextJS에서 데이터베이스 사용하기
1. 터미널에 npm install mongodb
2. 서버 컴포넌트 안에 아래 코드 작성

```
const client = await MongoClient.connect('DB접속URL~~')
const db = client.db("데이터베이스이름")
db.collection().어쩌구~
```

3. 아까 만든 Cluster로 돌아와서 connect를 눌러 Drivers 선택
4. 중간에 나오는 url 복사
5. `DB접속URL~~`에 url 입력 후 아까 만들었던 DB 접속용 아이디와 비밀번호를 입력. 예: `mongodb+srv://admin:1234@cluster0~~~`
6. 해당 코드가 담긴 function을 async로 만들기
7. connect를 자주 하면 좋지 않기 때문에 별도의 파일로 분리하는 것이 좋다.
8. 최상위 경로에 util/database.js 생성 후
```
import { MongoClient } from 'mongodb'
const url = 'DB접속 URL'
let connectDB

if (process.env.NODE_ENV === 'development') {
  if (!global._mongo) {
    global._mongo = new MongoClient(url).connect()
  }
  connectDB = global._mongo
} else {
  connectDB = new MongoClient(url).connect()
}
export { connectDB }
```
입력

9. NextJS는 개발 중 저장하면 거의 모든 JS파일을 읽고 지나가기 때문에 저장할 때마다 DB에 connect될 우려가 있음. 따라서 
```
if (process.env.NODE_ENV === 'development') {
  if (!global._mongo) {
    global._mongo = new MongoClient(url).connect()
  }
  connectDB = global._mongo
} else {
  connectDB = new MongoClient(url).connect()
}
```
를 넣는 것

10. db를 사용할 파일에 가서
```
const client = await connectDB
const db = client.db("forum")
```
를 입력해 사용하면 된다.

컬렉션의 모든 document를 꺼내오려면...
```
await db.collection('post').find().toArray()
```

DB 입출력 코드는 server component 안에서만 사용하는 것이 좋다. client component에서 사용하게 될 경우 사용자가 데이터베이스에 정보를 요청하는 코드들을 그대로 열람할 수 있게 되기 때문. 보안의 문제가 있다.

# 3. 혼자서 코드짜는 방법
1. 사이트가 어떤 기능을 하는지 상세히 정리
2. 기능이 어떤 식으로 동작하는지 한글로 상세히 정리
3. 정리해 놓은 것을 코드로 번역
모르는 것이 무엇인지 모르면 질문에 대한 답도 추상적일 수밖에 없다. 정확하게 내가 모르는 것을 파악하고 그것에 대한 해답을 찾는 것이 빠르게 문제를 해결하는 길이다.

# 4. db에서 데이터 가져오기
- util/database.js
```
import { MongoClient } from 'mongodb'
const url = 'DB 접속 URL'
let connectDB

if (process.env.NODE_ENV === 'development') {
  if (!global._mongo) {
    global._mongo = new MongoClient(url).connect()
  }
  connectDB = global._mongo
} else {
  connectDB = new MongoClient(url).connect()
}
export { connectDB }
```

- 데이터를 가져올 페이지의 page.js
```
import { connectDB } from "@/util/database"

export default async function Page() {
    const db = (await connectDB).db("db 이름")
    let result = await db.collection('컬렉션 이름').find().toArray()
}
```

# 5. 상세 페이지 만들기
/detail/1, /detail/2, /detail/3 이런 식으로 만드려면 Dynamic Route를 사용

/detail/[작명] 경로로 폴더를 생성 후 그 하위에 page.js를 생성

그렇게 하면 /detail/ 뒤에 아무거나 넣어도 해당 page.js를 보여 준다.

그 다음 findOne을 이용해 `title: "안녕"`인 데이터를 데이터베이스에서 한 개 찾아 온다.
```
const db = (await connectDB).db("forum")
let result = await db.collection('post').findOne({title: '안녕'})
```
다만 `title`이 '안녕'인 게시물이 중복될 수도 있기 때문에, 각 데이터마다 고유하게 가진 `ObjectId`를 사용해서 가져올 수도 있다.
```
const db = (await connectDB).db("forum")
let result = await db.collection('post').findOne({_id: new ObjectId('679c7287c66ca5aa14ac8197')})
```
유저가 URL에 적은 값을 가지고 오려면 function의 파라미터에 props를 적고, 다음과 같이 사용한다.
```
const params = await props.params
console.log(params.작명)
```
이 때 작명은 폴더를 만들 때 대괄호 안에 넣었던 단어이다.
# 6. 동적 페이지 전환
버튼을 눌렀을 때 페이지 전환이 빠르게 되게 하고 싶다면 useRouter를 사용할 수 있다.
```
'use client'

import { useRouter } from "next/navigation"

export default function DetailLink() {
    let router = useRouter()
    return (
        <button onClick={() => {router.push('/')}}>버튼</button>
    )
}
```
- `router.push('경로')`를 사용해 페이지를 동적으로(새로고침 없이) 이동시킬 수 있다.
- `router.back()`을 사용해 뒤로가기를 사용할 수 있다.
- `router.forward()`를 사용해 앞으로 가기를 사용할 수 있다.
- `router.refresh()`를 사용해 변동이 있는 HTML만 새로고침(soft refresh)을 사용할 수 있다.
- `router.prefetch('경로')`를 사용해 해당 경로를 미리 불러올 수 있다.
useRouter는 클라이언트 컴포넌트 내에서만 작동하기 때문에, 서버 컴포넌트에서 사용하려면 useRouter를 사용하는 클라이언트 컴포넌트를 하나 만든 후 서버 컴포넌트에서 해당 컴포넌트를 불러와서 사용하면 된다.

Link 태그에도 prefetch 기능이 내장되어 있다. 차이점은 `router.prefetch`는 읽히는 즉시 페이지를 미리 불러오지만, Link 컴포넌트는 화면에 Link 컴포넌트가 보이는 순간 페이지를 불러온다.

Link 태그의 경우 보이는 즉시 페이지를 미리 불러오기 때문에, 굳이 방문하지 않을 페이지를 미리 로드하는 성능 문제가 발생할 수 있다. 이 경우 Link 컴포넌트의 prefetch 속성을 false로 바꾸면 해결할 수 있다.

- usePathname()을 사용하면 현재 URL를 출력할 수 있다.
- useSearchParams()를 사용하면 Search parameter(쿼리 스트링)를 출력할 수 있다.
- useParams()를 사용하면 유저가 [dynamic route]에 입력한 것을 출력할 수 있다.
# 7. 글 작성 기능(서버 기능)
1. 글작성 페이지 필요
2. 버튼 누르면 작성한 글 DB에 저장 -> 유저가 공백만을 보내거나 javascript 문장을 적어서 보내면 위험할 수 있다
> 유저와 DB 사이에 프로그램을 둬서 검사하는 과정을 두어 해결(3-tier architecture) - 이 프로그램을 서버(server)라고 부른다.
3. 버튼 누르면 서버에 글 저장해 달라고 요청
4. 서버는 요청받으면 검사하고 DB에 저장

서버: 이거 해달라고 요청하면 진짜 해 주는 프로그램을 의미한다.

서버 개발자가 코드를 작성하는 방법
> /URL, method
- 이런 요청하면 이런 코드 실행해주세요
> /URL, method
- 저런 요청하면 저런 코드 실행해주세요

서버 요청 method의 종류
- GET - 유저한테 데이터를 전송 시
- POST - DB에 새로운 데이터 추가 시
- PUT - DB에 있는 데이터를 수정 시
- DELETE - DB에 있는 데이터를 삭제 시
- PATCH

-> 유저한테 URL과 method를 기재해서 요청하라고 할 수 있게 된다.

NextJS에서 서버기능을 만드려면
1. @/app/api/경로에 서버기능 JS 만들기
> 조금 더 신버전 문법, 안되는 기능들이 많음
2. @/pages/api/경로에 서버기능 JS 만들기
> 안정적 문법

기존에 서버 기능을 만들던 방식:
> 어떤놈이 `/a` `GET` 요청하면
>
> 이런 코드 실행해 주세요
NextJS에서 서버 기능을 만드는 방식
> 누가 /api/서버기능.js로 GET/POST/PUT/DELETE/PATCH 요청을 하면 파일 안의 export default function 코드를 실행해 준다.
>
> -> 자동 라우팅 기능이 있기 때문

GET 요청을 하는 방법: URL에 주소 작성

서버는 기능 실행 후에 유저에게 응답해줘야 한다. 응답이 없으면 유저의 브라우저가 무한으로 대기 상태가 되기 때문

서버 기능에 응답을 추가하는 방법
> function의 파라미터에 `요청, 응답`을 추가한다. `req, res`라고 쓰기도 한다. 작명은 자유
> 
> 첫 번째 파라미터에는 유저의 요청과 관련된 정보가 담겨 있다.
>
> 두 번쨰 파라미터에는 응답과 관련도니 메서드가 담겨 있다.
요청에 대한 응답을 하려면 응답.status(응답코드).json('메시지')를 실행하면 된다.

응답코드의 종류
- 서버기능 처리 성공: 200
- 서버기능 처리실패: 500
- 유저 잘못으로 처리실패: 400
- status code 검색하여 자세히 알아볼 수 있다.

서버에 POST method로 요청하려면 form 태그를 사용할 수 있다.
```
<form action="/api/test" method="POST">
    <button type="submit">버튼</button>
</form>
```
요청 메소드에 따라 다른 코드 실행하기
```
if (요청.method == 'POST') {} //POST 메소드로 요청한 경우
if (요청.method == 'GET') {} //GET 메소드로 요청한 경우
```
응답으로 다른페이지 이동시키기
```
응답.redirect(302, '경로')
```
DB에 document 하나 발행하는 방법: insertOne()
```
const db = (await connectDB).db("forum")
await db.collection('post').insertOne(req.body)
```
DB 에러 예외처리
```
try {
    const db = (await connectDB).db("forum")
    await db.collection('post').insertOne(req.body)
    return res.redirect(302, '/list')
} catch (error) {
    DB 에러시 실행할 코드
}
```

# 9. 수정 페이지 만들기

수정 페이지에 필요한 기능들
1. 글마다 수정버튼 만들고, 수정버튼 누르면 수정 페이지로 이동
2. 수정페이지 만들기(글 가져와서 채워 놔야 함)
3. 발행 버튼 누르면 DB에 있는 글 수정
먼저 수정 페이지의 URL은 /edit/[게시글 id]로 설정

1번을 수행하기 위해 수정 버튼을 제작 - detail페이지에 있는 page.js를 다음과 같이 수정
```
export default async function Detail(props) {
    const params = await props.params

    const db = (await connectDB).db("forum")
    let result = await db.collection('post').findOne({
        _id: new ObjectId(params.id)
    })
    return (
        <div>
            <h4>상세페이지</h4>
            <h4>{result.title}</h4>
            <p>{result.content}</p>
            <Link href={`/edit/${params.id}`}>
                <h4>수정</h4>
            </Link>
        </div>
    )
}
```

2번을 수행하기 위해 수정페이지 생성 - `/edit/[id]` 폴더를 만든 후 page.js에 다음과 같은 코드 작성
```
import { connectDB } from "@/util/database"
import { ObjectId } from "mongodb"

export default async function Edit(props) {
    const params = await props.params

    const db = (await connectDB).db("forum")
    let result = await db.collection('post').findOne({
        _id: new ObjectId(params.id)
    })
    
    return (
        <div className="p-20">
            <h4>글작성</h4>
            <form action="/api/edit" method="POST">
                <input type="hidden" name="contentId" defaultValue={params.id}></input>
                <input name="title" placeholder="글 제목..." defaultValue={result.title}></input>
                <input name="content" placeholder="글 내용..." defaultValue={result.content}></input>
                <button type="submit">수정완료</button>
            </form>
        </div>
    )
}
```
대부분 write 페이지에서 가져왔으며, input에 들어가는 기본 값만 변경. 그리고 DB에 이미 있는 글을 찾기 위해 게시글의 ID를 가져옴

3번을 수행하기 위해 /pages/api/edit.js 생성 후 다음과 같은 코드 작성
```
import { connectDB } from "@/util/database"
import { ObjectId } from "mongodb"

export default async function handler(req, res) {
    if (req.method == 'POST') {
        console.log(req.body)
        let newContent = {
            title: req.body.title,
            content: req.body.content
        }
        if (req.body.title == '') {
            return res.status(500).json('너 왜 제목 안씀')
        }
        const db = (await connectDB).db("forum")
        await db.collection('post').updateOne({_id: new ObjectId(req.body.contentId)}, {$set: newContent})
        return res.redirect(302, '/list')
    }
}
```
edit 페이지에서 post로 요청을 보내면 요청의 body에 contentId, title, content키와 그 값이 담겨진 채로 전달됨(form 태그 안에 있던 input들의 name)

contentId를 통해 DB에서 수정하길 원하는 게시물을 찾고, newContent라는 새로운 게시물로 DB에 있는 게시물을 덮어씌움

-> 수정기능 완성

링크에 생기는 밑줄을 제거하고 싶으면
```
a {
  text-decoration: none;
}
```
을 css에 추가하면 된다. 색상도 검은색으로 하고 싶다면 `color: black;`을 추가하자.

updateOne()에서...

`$set`은 값을 덮어씌우는 기능을 하는데, 만약 DB에 있는 값이 숫자고 그 숫자를 1만 증가시키고 싶은 경우 `$inc: 1`로 사용할 수 있다.

# 8. 네비게이션 바 만들기
layout.js에서 `{children}` 위에 다음과 같은 HTML을 작성했다.
```
<div className="navbar">
  <Link href={'/'}>Forum</Link>
  <Link href={'/list'}>📄List</Link>
</div>
```
css도 추가했다.
```
.navbar {
  padding: 20px;
  background-color: lightslategray;
}

.navbar a {
  margin: 6px;
  color: white;
  font-weight: bold;
  font-size: 20px;
}
```
이렇게 하면 사이트의 어느 페이지에서든 네비게이션 바가 보이게 된다.

# 10. 삭제 기능 만들기
JS가 필요한 부분은 클라이언트 컴포넌트로 만들어야 하는데, JS가 사용되는 페이지의 모든 부분을 'use client'로 바꾸지 말고, JS가 필요한 부분만 클라이언트 컴포넌트로 만들어서 따로 분리하는 것이 서버 컴포넌트를 더 많이 사용하는 길이 된다.

클라이언트 컴포넌트에서 DB 데이터를 얻고 싶으면 DB를 직접 조작하는 코드를 넣지 말고 useEffect()를 통해 서버에 부탁해서(GET요청 등) DB 데이터를 가져오는 식으로 작성하는 것이 보안상 바람직하다. 다만 이 경우 검색 노출이 어려울 수도 있다. 왜냐하면 useEffect()는 HTML부터 유저에게 보여주고 나서 실행되기 때문이다.

1. 페이지 방문 시 텅 빈 HTML이 보이게 된다.
2. 그 다음에 useEffect()가 실행되면서 HTML에 데이터가 삽입된다.
검색엔진 봇은 HTML만 가져가기 때문

부모 컴포넌트에서 자식 컴포넌트로 데이터를 전송할 때 props 문법을 사용하게 되는데, 이 때 보내는 데이터에 문자열이 아닌 object 자료형이 들어가 있으면 경고가 발생하기 때문에 `JSON.stringify`와 `JSON.parse`를 사용하는 것이 좋다.

props 문법을 사용할 때, 함수 파라미터에 `props` 대신 `{부모 컴포넌트에서 보낸 변수이름}`으로 입력해도 변수를 사용할 수 있다.

서버에 요청을 보낼 때는 form 태그를 통해 보낼 수도 있지만, Ajax를 활용해서 서버로 요청을 보낼 수도 있다.

# 11. Ajax
Ajax 요청은 클라이언트 컴포넌트 안에서만 사용 가능하며, fetch()라는 함수를 사용한다.
```
<span onClick={() =>
    fetch('/url')
}}>🗑️</span>
```
Ajax의 장점은 form 태그와 달리 요청 시 새로고침이 없다는 것이다.

요청 완료시 코드 실행은 `.then()`
```
fetch('/api/delete').then(() => {

})
```

POST 요청은 fetch('/URL', {method:'POST'}

POST 요청에 데이터를 포함할 때에는 fetch('/URL', {method:'POST', body:'데이터'}

만약 object나 array 데이터를 전송하려 할 때에는 반드시 JSON.stringify()작업을 수행해야 한다. 문자열이나 숫자만 보낼 수 있기 때문

DELETE 요청 시 데이터가 전송되지 않으면 POST 요청으로 해도 된다.

Ajax 요청 완료 시 서버가 res.status().json()을 통해 보낸 데이터를 출력할 경우 다음과 같이 작성한다.
```
fetch('/api/delete', {
    method:'DELETE',
    body:JSON.stringify({contentId: id})
}).then((r) => {
    return r.json()
}).then((r) => {
    console.log(r)
})
```

Ajax 에러처리는 다음과 같이 작성한다.
```
fetch('/URL')
.then((r)=>{
  if(r.status == 200) {
    return r.json()
  } else {
    //서버가 에러코드전송시 실행할코드
  }
})
.then((result)=>{ 
  //성공시 실행할코드
}).catch((error)=>{
  //인터넷문제 등으로 실패시 실행할코드
  console.log(error)
})
```

# 12. 애니메이션
어떠한 요소의 투명도를 제어하는 css 속성은 `opacity`로, 0~1의 값을 가진다.

어떠한 요소의 css가 변경될 때 몇 초에 걸쳐서 바뀌게 하고 싶다면 `transition` 속성을 사용하면 된다.
```
opacity: 1;
transition: all 1s;
```
투명도가 1이고, 모든 속성이 변화할 때 1초에 걸쳐서 변화하게 하는 css이다.

이벤트 리스너에 들어가는 익명 함수에 파라미터를 하나 넣을 수 있는데, 이 파라미터의 target은 이벤트가 발생한 HTML 요소를 가리킨다.

target.parentElement는 해당 HTML의 부모 요소를 가리키게 된다.
```
<span onClick={(e) => {
    e.target.parentElement.style.display = 'none'
}>ABC<span/>
```

# 13. query string 사용
URL 작성 시 뒤에 `?`를 붙이고 `데이터이름=값` 이렇게 적으면 서버로 데이터를 전송할 수 있다.
```
/url?a=1&b=2&c=3
```
물음표 뒤에 오는 것을 쿼리스트링이라 한다.

서버 측에서는 `요청.query`를 통해 쿼리스트링에 있는 데이터를 뽑아볼 수 있다.

query string의 장점
> 간단함, GET요청도 데이터 전송 가능
query string의 단점
> 데이터가 많으면 URL이 더러움
>
> URL에 데이터 노출됨

# 14. URL 파라미터 사용하기
페이지를 여러 개 만들듯이 서버 또한 다양한 URL로 오는 요청을 하나에서 처리하게 할 수 있다.

`/api/어쩌구` 폴더에서 js파일을 `[이름].js`로 만들게 되면 `/api/어쩌구/아무거나` URL로 요청 시 `[이름].js`에서 처리하게 된다.

`아무거나` 부분에 `데이터`를 넣게 되면 서버에서 요청.query를 출력했을 때 `{'이름' : '데이터'}`를 확인할 수 있다.

# 15. 웹 페이지 빌드 및 성능 향상
터미널에 빌드 명령어 입력
```
npm run build
```
빌드된 파일을 클라우드에 올리고, 실행하려면 실행 명령어 입력
```
npm run start
```
웹사이트를 빌드하면 어떤 페이지들을 만들었는지 로그가 나온다.

동그라미 기호(ㅇ)와 f 기호(ƒ)가 있음
- 동그라미 기호(ㅇ): static rendering
- f 기호(ƒ): dynamic rendering

static rendering
> 빌드 명령어를 입력하면 HTML 페이지를 만들어 줌
>
> 만들어진 HTML 페이지를 그대로 플레이어에게 제공
>
> 페이지 안에 기능 없음
> 
> 미리 페이지 완성본을 만들어 놨기 때문에 전송이 빠름

dynamic rendering
> 유저가 페이지 접속마다 html 새로 만들어서 보내줌
>
> fetch(), useSearchParams(), cookies(), headers() [dynamic route], 등을 사용하면 dynamic rendering 방식으로 페이지 생성, 그 외에는 자동으로 static rendering
>
> 유저가 접속할 때마다 HTML을 새로 그려야 하기 때문에 서버 및 DB 부담이 심해진다.
>
> dynamic rendering 페이지에서 서버 자원을 절약하기 위해 캐싱 기능을 사용할 수 있다.

DB에서 데이터를 받아서 유저에게 제공하는 페이지 같은 경우 매번 HTML을 새로 그려줘야 하기 때문에, dynamic rendering이 되어야 하는데, static rendering이 되는 경우가 있다.

테스트를 위해 `npm run start`를 입력해 빌드한 웹사이트를 실행해 볼 수 있다.

static rendering 페이지를 dynamic rendering으로 바꾸려면 예약된 변수 dynamic을 수정해 주면 된다.
```
export const dynamic = 'force-dynamic'
```
반대로 dynamic rendering 페이지를 static rendering으로 바꿀 수도 있다.
```
export const dynamic = 'force-static'
```
- 캐싱 : 결과를 잠깐 저장해 두고 재사용
- 페이지 캐싱 : 페이지 완성본을 잠깐 저장해 두고 재사용
- GET 요청 결과 캐싱 : GET 요청 결과를 잠깐 저장해 두고 재사용
```
await fetch('/URL', {cache: 'force-cache'}) //URL에 GET 요청한 결과를 캐싱 가능
```
사실 `await fetch('/URL')`만 써도 캐싱이 가능하다.
```
await fetch('/URL') //URL에 GET 요청한 결과를 캐싱 가능
```
반대로 실시간 데이터가 중요해서 캐시를 사용하지 않아야 할 경우
```
await fetch('/URL', {cache: 'no-store'}) //URL에 GET 요청한 결과를 캐싱하지 않음
```
일정 시간마다 캐싱된 데이터를 갱신할 수도 있다.
```
await fetch('/URL', {next: {revalidate: 60}}) //60초마다 캐싱된 데이터 갱신
```
DB 출력 결과 캐싱하기
1. DB 출력 결과를 제공하는 api를 만들고 해당 URL에 fetch() 사용
2. revalidate 예약 변수를 사용해 페이지 단위 캐싱 사용 가능
```
export const revalidate = 60 //60초 동안 페이지 캐싱
```
페이지를 캐싱해 놓으면 누군가 페이지를 다시 접속해도 HTML을 새로 그리지 않고 캐싱된 페이지를 보여 준다.

# 16. 회원기능
회원가입
1. 유저가 가입하면 아이디/비번을 DB에 저장해 둠
로그인
1. 유저가 로그인 시 아이디/비번을 서버로 보냄
2. 서버는 DB에 있는 아이디/비번과 유저가 보낸 아이디/비번이 일치하는 경우 입장권을 보냄
로그인이 필요한 서버기능:
1. 유저는 서버에 GET/POST로 요청 시 입장권도 함께 제시함
2. 서버는 입장권 확인 후 데이터나 페이지 보내줌

입장권: 유저 정보가 적혀 있는 문자열

일반적으로 브라우저 쿠키 저장소에 입장권을 숨겨 놓음

입장권 만들 때 사용하는 방식
1. session 방식
2. token 방식

1. session
입장권에 session id라는 것만 적혀 있음. 유저 정보나 언제 로그인했는지 등의 정보가 없음

유저가 로그인하면 서버는 유저 정보를 서버 메모리나 DB에 저장

유저가 입장권을 제시하면 서버는 저장되어 있는 정보들 중 session id가 같은 정보를 찾아 확인

장점: 유저의 GET/POST 요청마다 로그인상태 체크 가능

단점: DB에 부하가 심해짐

2. token(JWT) 방식
유저가 로그인 시 서버는 유저의 아이디, 로그인 날짜, 유효기간 등이 암호화되어 적혀 있는 입장권을 제공해 줌

유저가 입장권을 제시하면 서버는 유저의 입장권을 확인해서 이상이 없으면 승인

보안상 문제가 있어 보일 수 있으나 암호화 시 암호를 집어넣을 수 있어 내용이 바뀌면 위조 여부를 알 수 있게 됨

장점: GET/POST 요청마다 DB를 조회하지 않아도 됨 - 유저가 많거나 마이크로서비스 운영에 유용

단점: 서버는 이미 발급한 토큰을 무효화시키거나 막을 수 없기 때문에 도용에 취약함

# 17. OAuth
유저가 A 사이트에 로그인하면 사용 권한을 얻음. 그 사용 권한을 B 사이트를 운영하는 사람이 빌릴 수 있음

유저가 B 사이트에 A 사이트 사용 권한을 대여하면 B 사이트는 유저 대신 A 사이트 사용 가능

OAuth를 이용하면 유저의 A 사이트 회원 정보 등을 가져와서 사용할 수 있게 됨

이 정보를 회원가입 시 사용하면 소셜 로그인이라 함

NextJS는 Auth.js나 NextAuth.js라는 라이브러리가 존재하기 때문에 회원기능을 아주 쉽게 구현이 가능함
- 소셜로그인
- 아이디/비번 로그인(JWT 강제사용)
- JWT
- Session
- DB adapter
선택해서 구현 가능

# 18. Auth.js 사용한 소셜로그인
github.com에 로그인한 후 Settings -> Developer Settings를 가면 여러 가지 애플리케이션을 만들 수 있는데, 이것이 소셜로그인 허락 받는 과정 같은 것이다.

OAuth 애플리케이션을 생성해 URL에 홈페이지의 URL 혹은 개발 중이라면 `http://localhost:3000/`을 입력하고 생성한 후에 발급된 클라이언트 ID와 Secret을 저장해 둔다.

`callback url`은 로그인을 하고 나면 어느 URL로 돌아갈 것인지를 설정해 주는 url이다.

프로젝트의 터미널에서 `npm install next-auth`를 입력해 NextAuth를 설치한 후 `/pages/api/`폴더에 `auth/[...nextauth].js` 경로로 파일을 생성

이후 아래 코드를 붙여넣어 사용하면 준비 완료.
```
import NextAuth from "next-auth";
import GithubProvider from "next-auth/providers/github";

export const authOptions = {
  providers: [
    GithubProvider({
      clientId: 'Github에서 발급받은ID',
      clientSecret: 'Github에서 발급받은Secret',
    }),
  ],
  secret : 'jwt생성시쓰는암호'
};
export default NextAuth(authOptions); 
```
`GithubProvider` 부분은 깃허브 로그인을 구현하기 위한 정보로, 다른 소셜로그인을 구현할 것이라면 이 부분을 바꾸거나 추가하면 되는 것이다.

자세한 사용법은 [NextAuth 설명서](https://next-auth.js.org/getting-started/example)에 나와 있을 것이다.

소셜로그인은 JWT 방식을 사용하기 때문에 JWT를 만들 때 쓰는 암호 또한 입력해 두어야 한다.

암호는 길고 복잡하게, 규칙성 없이 아무렇게나 만드는 것이 좋다.

로그인 페이지를 만들기 위해서는 로그인 페이지로 가는 버튼을 만들면 되는데, 버튼의 콜백함수에 nextauth 라이브러리에서 제공하는 함수 `signIn()`을 사용하면 된다.
`<button onClick={ signIn() }>로그인</button>`
그러나 layout.js 바로 안에서는 서버 측 렌더링으로 작동하기 때문에, `<button onClick={ signIn() }>로그인</button>`과 같이 js를 사용할 수 없으므로 이 버튼을 포함하는 클라이언트 컴포넌트를 만들어서 불러오면 될 것이다.

클라이언트 컴포넌트:
```
'use client'

import { signIn } from 'next-auth/react'

export default function LoginBtn() {
    return (
        <button onClick={() => { signIn() }}>로그인</button>
    )
}
```
마찬가지로 `signOut()` 함수를 사용하면 로그아웃 버튼 또한 만들 수 있다.

로그인을 하고 나면 로그인이 되었다는 사실을 유저에게 보여줄 필요가 있다.

로그인된 유저 정보 출력을 하는 방법은 `getServerSession()`이라는 함수를 사용해서 서버컴포넌트, 서버기능 안에서 유저 정보를 얻을 수 있다. 이 함수는 비동기 함수이므로 await을 붙여서 사용해야 한다.

함수의 파라미터에는 `/pages/api/auth/[...nextauth].js` 에 있는 `authOptions`를 그대로 넣어 주면 된다.
```
await getServerSession(authOptions)
```
함수 사용 시 현재 로그인 된 유저이름, 이메일 등을 반환한다.

# 19. Session 방식 로그인 구현
Next-Auth.js 라이브러리는 JWT 방식을 사용하기 때문에 session 방식 로그인을 구현하기 위해서는 DB adapter를 사용해야 한다.

DB adapter 사용 시:
1. 첫 로그인 시 자동 회원 가입(DB에 보관)
2. 로그인 시 DB에 세션 정보 보관
3. 현재 로그인 된 유저 정보가 필요하면 DB에서 조회한다.

DB adapter 설치:
```
npm install @next-auth/mongodb-adapter
```
설치하다 에러가 발생하는 경우
```
npm uninstall mongodb
npm install mongodb@4
```
어댑터 사용을 위해서는 pages/api/auth/[...nextauth].js에 있는 authOptions에 다음 속성을 추가
```
adapter : MongoDBAdapter(connectDB)
```
mongodb가 아니라 다른 DB를 사용하는 경우 그것에 맞는 어댑터를 찾아서 설치하면 된다.

어댑터를 적용했다면 로그인 시 mongodb에 test 데이터베이스와 그 안에 accounts, sessions, users 컬렉션이 생길 것이다.
1. sessions: 현재 로그인 된 유저의 세션 정보를 저장
2. users: 가입된 유저 정보
3. accounts: 가입된 유저의 계정 정보
유저들끼리의 구분은 email로 한다. email이 같은 경우 같은 유저로 간주한다.

다른 데이터베이스(기본은 test)에 유저 정보를 저장하려면 데이터베이스 url을 수정하면 된다.

@/util/database.js
```
const url = mongodb+srv://admin:어쩌구@cluster0.rn1p7.mongodb.net/데이터베이스이름?retryWrites=true&w=majority&appName=Cluster0
```

# 20. 본인이 쓴 글만 삭제하는 기능 구현하기
기존 삭제 기능
> 누가 삭제 요청하면 그냥 삭제해 줌
신규 삭제 기능
> 누가 삭제 요청 하면 요청자 == 글쓴이 비교한 후 맞으면 삭제해 줌

먼저 글 발행 시 글쓴이 정보도 저장해야 한다.

유저 정보를 유저가 직접 보내게 하면 변조의 위험이 있기 때문에 서버에서 꺼내 쓰는 것이 바람직하다.

현재 로그인된 유저 정보를 꺼내 쓰는 법:
```
let session = await getServerSession(authOptions)
```
서버기능에서 getServerSession을 사용할 경우 요청과 응답도 파라미터에 넣어 줘야 한다.
```
let session = await getServerSession(req, res, authOptions)
```
유저의 이메일을 출력하고 싶으면
```
console.log(session.user.email)
```
을 입력하면 되는데, 로그인이 안 되어 있으면 session이 비어있을 것이기 때문에 에러가 발생할 수 있음. 따라서 조건문을 통해 예외 처리를 해주는 것이 좋다.
```
if (session) {
    req.body.auther = session.user.email
    
    if (req.method == 'POST') {
        console.log(req.body)
        if (req.body.title == '') {
            return res.status(500).json('너 왜 제목 안씀')
        }
        const db = (await connectDB).db("forum")
        await db.collection('post').insertOne(req.body)
        return res.redirect(302, '/list')
    }
}
```




# 21.



