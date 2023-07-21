# Git 전략

<br>

- **커밋 메시지 컨벤션**
- **브랜치 전략**
- **PR 템플릿**
- **Merge 템플릿**
- **Issue 템플릿**

<br>
<br>


<h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">커밋 메시지 컨벤션</h2><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>[tag]/#[이슈번호]: [메시지]

예시)
✨feat/#1: 초기 프로젝트 세팅
</code></pre>

이모지 + 태그 | 설명
-- | --
✨feat | 새로운 기능 추가
🔀merge | merge
🐛fix | 버그 수정
♻️refactor | 코드 리팩토링
✅test | 테스트 코드
📝docs | 문서 수정
🎨style | 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
💄design | CSS 등 사용자 UI 디자인 변경
🚚rename | 디렉토리 및 파일명 변경
🌱comment | 주석 추가 혹은 오타 수정
➕add | 의존성 추가
🔧chore | 빌드 업무 수정, 패키지 매니저 수정 (패키지 설치, 개발 환경 세팅)

<br>

## 브랜치 전략

- 머지가 되면 feature 브랜치는 삭제

```
- main(배포용)
  - dev
    - dev-be
        - be-feat
    - dev-fe
        - fe-feat
```

```
[브랜치이름]/#[이슈번호]-[기능서명]

예시)
be-feat/#22-로그인기능
```

<br>

## PR 템플릿

```
## What is this PR? 👓

## Key changes 🔑

## To reviewers 👋

예시)
## What is this PR? 👓
로그인 기능 개발

## Key changes 🔑
- [ ] 비밀번호 암호화

## To reviewers 👋
- 로그인 인증 로직에서 놓친 부분이 있는지 봐주세요
```

<br>

## Merge 템플릿

### PR Review

- fe
    - 드래프트 PR → 코드 리뷰 → 리뷰 적용 → PR 오픈 → 머지
- be
    - PR한 사람을 제외한 나머지 사람들이 리뷰 해 준다.
    - PR한 사람을 제외한 2인 이상이 승인한 후 Merge한다.
    - 리뷰 시간에 같이 - 충돌 해결, 변경 사항 적용

### 머지 방식

- 브랜치별 머지
    - https://hudi.blog/git-merge-squash-rebase/
- `feature` → 각각 `dev-be`, `dev-fe`에 머지(Squash)
- `dev-be`, `dev-fe` → `dev`에 머지 (일반 Merge)
- `dev` → `main`에 머지(Squash)

> ⚠️ 주의:
1️⃣ 머지하고 꼭 pull or rebase 하기
2️⃣ Merge 후 Slack에 알려주기


<br>

## 이슈 템플릿

```markdown
[클래스] [제목]
```

```jsx
## 만들고자 하는 기능이 무엇인가요?
JWT 토큰 발급

## 해당 기능을 구현하기 위해 할 일이 무엇인가요?
- [ ] JWT 토큰 생성
- [ ] AccessToken, RefreshToken
- [ ] 필터 토큰 인증 처리
```
