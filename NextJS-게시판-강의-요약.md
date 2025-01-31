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
2. 서버 컴포넌트 안에

> ```
> const client = await MongoClient.connect('DB접속URL~~')
> const db = client.db("데이터베이스이름")
> db.collection().어쩌구~
> ```

작성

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

9. 