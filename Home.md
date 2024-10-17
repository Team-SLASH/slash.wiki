# 코드 스타일 통일
```
intellij -> google java style guide 이용, Tab size,indent size -> 4로 고정
vsCode -> Prettier,ESLint 설정 적용, Tab size -> 2 
```
# 커밋 컨벤션

* 커밋은 다음 아래와 같은 규약을 기준으로 작성합니다.

```
🎉 Build: (프로젝트 초기 생성)
🔨 Chore: (그 외 자잘한 수정)
✨ Feat: (새로운 기능 추가)
♻️ Refactor: (기존 코드 개선)
🚨 Fix: (버그 수정)
📝 Docs: (문서 관련)
🎨 Style: (코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우 -> 스타일 변경)
✅ Test: (테스트 관련 코드)
📦️ Build: (빌드 관련 파일 수정)
👷 CI: (CI 설정 파일 수정)

```

# 브랜치명 작성법

전략은 github flow 전략을 사용합니다. main에서 브랜치 분기하여 작성
이슈에 따른 브랜치 명은 다음을 따릅니다.
> [feat]/[이슈번호]-[프론트/백엔드]-[간략한 작업 내용]
> ex) feat/1-front-myProfile


## issue, PR

> 자유롭게 해당 요청에 맞게 작성해주시면됩니다. 템플릿을 통해 작성합니다.
> 각각의 기능별로 대문자로 수정해서 작성해주시면 감사하겠습니다.
> ex) [Feature], [Chore], [Refactor]

