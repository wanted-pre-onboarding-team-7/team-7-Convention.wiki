# Week2 ) 이슈트래킹 구현프로젝트 컨벤션

## 2️⃣ 파일 및 코드작성

- 📄 파일 확장자
  - `jsx` : jsx 문법 들어가 있는 경우 
  - `js` : jsx 문법 들어가 있지 않은 파일(보통 utill폴더에 들어가 있는)

- 📄 파일명 
  - 컴포넌트 : 대문자로 시작
  - 일반파일 : camelCase 로 작성

-  ⚙️ 함수 사용
    - Arrow function 으로 통일
   
```jsx
const functionName =(()=>{})= {}  // arrow
   ```


## 2️⃣ branch 전략
- 각자의 ID값의 브랜치 생성 => `practice` 브랜치로 pr 보내기
- Best Practice 토론후 => 선정된 Best-Practice 코드를 `develop` 브랜치로 pr 보내기
<img src="https://velog.velcdn.com/images/skyu_dev/post/a272fa4d-544f-439f-867e-8a20dc073f8e/image.png" width="1000px" />


### 3️⃣ PR/merge 이름
- Pull Request 컨벤션
   - PR 내용은 템플릿 따르기 (`.github` 폴더에서 템플릿 생성)
   - PR 제목은 필요 시마다 양식 제공 예정 (@수진(임)님이 지정)
- Merge 메시지
  - merge 제목은 필요 시마다 양식 제공 예정 (@수진(임)님이 지정)

### 4️⃣ merge 기준
  - 2인 이상 approve 시
  - review conversation이 모두 해결된 경우
  - 자신이 올린 pr은 스스로 merge
  - 리뷰 2인 이상, 머지는 2인 이상 동의 시에 각자 pr 승인하기 
  - 각자 리뷰 두 개씩은 꼭 하기
