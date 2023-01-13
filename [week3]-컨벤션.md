> 기본적으로 공통 컨벤션을 따른 후 3주차 과제에 맞는 별도의 컨벤션입니다.
[공통 컨벤션](https://github.com/wanted-pre-onboarding-team-7/team-7-Convention-/wiki)

## 1️⃣ 파일 및 코드작성

- 📄 파일 확장자
  - `tsx` : tsx 문법 들어가 있는 경우 
  - `ts` : tsx 문법 들어가 있지 않은 파일(보통 utill, type..폴더에 들어가 있는)

- 📄 파일명 
  - 컴포넌트 : 대문자로 시작
  - 일반파일 : camelCase 로 작성

-  ⚙️ 함수 사용
    - 컴포넌트는 `function`키워드로 함수선언
    - 그외의 함수는 Arrow function 으로 통일 
   
## 2️⃣ git branch 전략
- 각자의 ID값의 브랜치 생성 => `develop` 브랜치로 pr 보내기 => pr close 하기 
- Best Practice 토론후 => `develop` 브랜치로 pr 후 merge
<img src="https://velog.velcdn.com/images/skyu_dev/post/a272fa4d-544f-439f-867e-8a20dc073f8e/image.png" width="1000px" />

### merge 기준
  - review conversation이 모두 해결된 경우
  - 자신이 올린 pr은 스스로 merge