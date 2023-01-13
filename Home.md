>7팀 컨벤션
# 🚀 공통 컨벤션 (week1-4 적용)
## 1️⃣ 컨벤션 적용 도구
- `prettier`
- `EsLint`
- `husky`

## 2️⃣ 네이밍 컨벤션

### 함수 이름
- event 관련 함수
  -  `click`, `change`, `submit` 등 이벤트 발생하는 동사 + 동작할 명사 + 동작할 동사
    ex) `clickTodoUpdate`

- API 관련 함수
  - HTTP method: get, post, delete, put + (동작할 명사) + 동작할 동사
    ex) `postSignup`

## 3️⃣ commit 컨벤션

| 커밋명 | 내용|
|--|------------|
| Feat | 새로운 기능에 대한 커밋 |
| Fix | build 빌드 관련 파일 수정에 대한 커밋
| Build | 빌드 관련 파일 수정에 대한 커밋
| Chore | 그 외 자잘한 수정에 대한 커밋(기타 변경)
| Ci | CI 관련 설정 수정에 대한 커밋
| Docs | 문서 수정에 대한 커밋
| Style | 코드 스타일 혹은 포맷 등에 관한 커밋
| Refactor |  코드 리팩토링에 대한 커밋
| Test | 테스트 코드 수정에 대한 커밋