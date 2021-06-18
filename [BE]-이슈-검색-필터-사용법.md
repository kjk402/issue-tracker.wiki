## 이슈 검색 필터 사용설명서
### 열린/닫힌 이슈만 검색
- is:open 
- is:close 
### 내가 작성한 이슈만 검색
- author:@me
### 나에게 할당된 이슈만 검색
- assignee:@me
### 내가 코멘트를 작성한 이슈만 검색
- comment:@me

## 예시
### ex1. 열린 이슈중에서 내가 작성한 이슈만 검색하는 경우
- is:open author:@me
### ex2. 열린 이슈중에서 나에게 할당된 이슈이고, 내가 코멘트를 작성한 이슈만 검색하는 경우
- is:open assignee:@me comment:@me

## 사용법
- 검색필터는 위와 같이 작성하고, 이슈목록조회 API에 쿼리스트링으로 붙여서 전송합니다
- 쿼리스트링의 Key값은 `searchFilter`입니다
- 예시
```
curl --location --request GET 'ec2-13-124-158-166.ap-northeast-2.compute.amazonaws.com/api/issues?searchFilter=is:open%20author:@me%20assignee:@me%20comment:@me' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJuYXMiLCJleHAiOjE2NTU0NTAxMTUsInVzZXJJZCI6MX0.ojI_j8e0TB8SKtKZ2KTvuB2c0C4UR3jsiGQ-gjCNVA8'
```

