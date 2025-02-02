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

# 2. 혼자서 코드짜는 방법
1. 사이트가 어떤 기능을 하는지 상세히 정리
2. 기능이 어떤 식으로 동작하는지 한글로 상세히 정리
3. 정리해 놓은 것을 코드로 번역
모르는 것이 무엇인지 모르면 질문에 대한 답도 추상적일 수밖에 없다. 정확하게 내가 모르는 것을 파악하고 그것에 대한 해답을 찾는 것이 빠르게 문제를 해결하는 길이다.

# 3. db에서 데이터 가져오기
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

# 4. 상세 페이지 만들기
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
# 5. 동적 페이지 전환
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
# 6. 글 작성 기능(서버 기능)
1. 글작성 페이지 필요
2. 버튼 누르면 작성한 글 DB에 저장 -> 유저가 공백만을 보내거나 javascript 문장을 적어서 보내면 위험할 수 있다
> 유저와 DB 사이에 프로그램을 둬서 검사하는 과정을 두어 해결(3-tier architecture) - 이 프로그램을 서버(server)라고 부른다.


