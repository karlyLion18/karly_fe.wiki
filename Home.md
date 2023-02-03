Market Karly 프로젝트 18조의 wiki페이지에 오신걸 환영합니다 🤗

팀 그라운드 룰, 스프린트 과정의 기록을 남기는 공간입니다 :)

# 🐱‍👤 Market Karly 프로젝트의 구성원
|[😛김세원](https://github.com/KMSWN)|[🥰김수호](https://github.com/ssuho)|[🤩신정민](https://github.com/MIINII)|[😛이유진](https://github.com/jenny7732)|[😎장도윤](https://github.com/luckydoyun)  |
 |:--:|:--:|:--:|:--:|:--:|
|![image](https://user-images.githubusercontent.com/119389695/215040093-8751d0fc-9e36-439e-ada1-e41b44f095b8.png)|![image](https://user-images.githubusercontent.com/119389695/215040150-fc0fe6ba-b6e5-4c40-9759-1fc6df2583a5.png)|![image](https://user-images.githubusercontent.com/119389695/215042041-08c5f464-663d-4b70-922b-52144d3f512d.png)|![image](https://user-images.githubusercontent.com/119389695/215039983-f2075553-4872-4e67-84c9-622e6260dbb7.png)|![image](https://user-images.githubusercontent.com/119389695/215040221-967367db-b795-45b5-93de-8b55c41214a9.png)|

# ‼ PR시 알아야할 것!
저희는 `upstream > develop`에 Pull Request를 요청합니다! <i>`main`</i>브랜치는 프로젝트 최종에 합칠것이므로 막아놨습니다!

# 💫 Convention 
## 📛 **Naming Convention**

✅ **20자 미만 최대한 직관적** 지어주세요.  
✅ **약칭 사용을 지양**해주세요 ( ex) let idx; → no! , let index; → yes)

* 변수, 함수, 인스턴스 → **Camel Case(카멜 케이스)**

* Class, Constructor →   **Camel Case(카멜 케이스)**

* 상수 →  **Scream Snake Case (스크림 스네이크 케이스)** (모두 대문자로 표기하고 단어 사이에 (_) 사용 *ex) SCREAM_SNAKE_CASE_EXAMPLE)*


✅ 함수의 이름은 **동사+명사의 구조**로 지어주세요! 플래그로 사용되는 변수 또한 포함입니다.

```jsx
//예시

hasNotLoginUserData()
getUserData()
setUserDate()
hasNumber()
isNumber()
```

## 💬 커밋 컨벤션 (Commit Convention)

→ 결과 :  **[feat] A기능 추가 #10**

**[type] 종류**

- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `test` : 테스트 코드 작성 및 수정
- `design` : 컴포넌트 스타일 및 테마 변경 등의 수정 사항
- `chore` : 화면 및 로직의 변화가 없는 작업(ex: 파일 구조 변경, 리팩토링)
- `setting` : Eslint, dependency, config 파일 등의 수정 사항
- `docs` : README 파일 수정

 **Description**

- 커밋 메시지가 너무 길지 않아야합니다.
- 짧고 직관적이되, 나머지 사항은 슬랙 또는 깃 이슈를 이용합시다.

## 🌿 브렌치 네이밍 (Branch Naming)
`현재진행중타입_페이지명 or 기능`  
ex) `feature_ACCOUNT`, `design_LOGIN`