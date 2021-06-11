## 로그인 플로우
#### 1. Client ID 및 스코프 획득 API를 호출한다
```
http://ec2-13-124-158-166.ap-northeast-2.compute.amazonaws.com/api/users/github
```
- 그러면 아래와 같은 정보를 획득할 수 있다
```
Response 예시
{
  "clientId": "3agh932898a23t332",
  "scope": "user"
}
```
- User-Agent 예시 (Header 에 담아주세요.)
![image](https://user-images.githubusercontent.com/59398492/121648585-a085d380-cad2-11eb-82cf-ba2faf32b8be.png)

#### 2. 깃헙 인증서버를 통해 `Authorization Code`를 획득한다
- IOS의 경우, Callback URL의 `Scheme`은 다음과 같다
```
issuetracker://auth
```
#### 3. API서버의 callback url로 `Authorization Code`를 담아 로그인을 요청한다
```
http://ec2-13-124-158-166.ap-northeast-2.compute.amazonaws.com/api/users/github/callback?code=codeawefwef
```
```
로그인 성공시 아래와 같은 정보를 획득할 수 있다
Response 예시
{
id: 1,
nickname: "Malloc72P",
name: "SeungChulNa",
profileImage: "https://avatars.githubusercontent.com/u/41663269?v=4",
accessToken: "awenjgioawehgioaq2huy89578902awtu9237689tq2a358uvqj234n7y589q2346tai893y78ta3480iua3-049yh49"
}
```
#### 4. 획득한 jwt토큰(위의 accessToken)을 가지고 api를 요청한다
- jwt토큰은 Request Header의 Authorization에 첨부한다
- 첨부할때, 토큰 앞에 "bearer"를 붙여준다
```
예시
Authorization : "bearer awenjgioawehgioaq2huy89578902awtu9237689tq2a358uvqj234n7y589q2346tai893y78ta3480iua3-049yh49"
```