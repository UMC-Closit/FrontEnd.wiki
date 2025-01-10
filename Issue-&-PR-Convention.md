### 목차
> 1. [Label Usage](#label-usage)
>     - [카테고리 라벨](#1-카테고리-라벨)
>     - [상태 라벨](#2-상태-라벨)
> 2. [Issue Convention](#issue-convention)
>     - [Issue 제목 규칙](#1-이슈-제목-규칙)
>     - [Issue 템플릿](#2-이슈-템플릿)
> 3. [PR Convention](#pr-convention)
>     - [PR 제목 규칙](#1-pr-제목-규칙)
>     - [PR 템플릿](#2-pr-템플릿)
---
# Label Usage

## 1. 카테고리 라벨
<img height="40" alt="image" src="https://github.com/user-attachments/assets/041d008b-0bd9-4b35-b26b-d9af00238472" />
<img height="40" alt="image" src="https://github.com/user-attachments/assets/cd3ef573-6082-4595-95f8-7bc4719df480" />
<img height="40" alt="image" src="https://github.com/user-attachments/assets/5a435d91-4aad-47c1-a436-90a4923d7794" />
<img height="40" alt="image" src="https://github.com/user-attachments/assets/40f38e1b-e340-4402-8fd1-0713d313fe6a" />

- **Bug**
- **Feature**
- **Refactor**
- **Docs**

## 2. 상태 라벨

<img height="40" alt="image" src="https://github.com/user-attachments/assets/4c26cbca-67c5-429f-979a-7b33fe0e2119" />
<img height="40" alt="image" src="https://github.com/user-attachments/assets/b8937b61-f610-4649-b41b-185c6d380178" />
<img height="40" alt="image" src="https://github.com/user-attachments/assets/d2844b1b-852a-441c-8b4a-6c786b71a307" />
<img height="40" alt="image" src="https://github.com/user-attachments/assets/5f46d6f3-5fe7-4607-86b1-1bc63ef3d485" />

- **In Progress**: 현재 작업 중인 이슈에 표시
- **Help Wanted**: 도움 요청할 때 표시, 필요시 본문에 팀원 멘션
- **Review Needed**: 리뷰나 코멘트 요청할 때 표시, 필요시 본문에 팀원 멘션
- **Done**: 작업 완료 시 표시

---
# Issue Convention

## 1. Issue 제목 규칙
이슈 제목은 다음과 같은 형식을 따릅니다:
```
**[카테고리] #<이슈 번호> <내용 요약>**
```
### 카테고리:
- **Bug**: 버그
- **Feature**: 새로운 기능
- **Refactor**: 코드 개선
- **Docs**: 문서 관련

### 예시:
- [Bug] #1 로그인 실패시 오류 메세지를 띄우지 않음



## 2. Issue 템플릿

### [Bug] 템플릿
```markdown
## 버그 설명
<어떤 문제가 발생했는지 간결한 설명>

## 재현 방법
1. <어떤 상황에서 문제가 발생하는지 단계별 작성>
2. …

## 기대 결과
<원래 기대했던 동작 설명>

## 실제 결과
<실제 발생한 결과를 작성, 필요시 스크린샷 첨부>

## 참고 자료
```

### [Feature] 템플릿
```markdown
## 배경 및 필요성
<해당 기능이 필요한 이유 작성>

## 구현 요구사항
- [ ]  <어떤 기능이 구현되어야 하는지 체크리스트 형태로 작성>
- [x]  ...

## 참고 자료
<레퍼런스, API 등 참고자료 필요시 작성>
```

### [Refactor] 템플릿
```markdown
## 문제 설명
<Refactor가 필요한 이유 설명>

## 개선 방향
<현재 코드를 어떻게 개선해야 하는지 항목별로 작성>
예시: 
- 불필요한 반복문 제거
- 메소드 이름 직관적으로 변경

## 참고 자료
<코드 스타일 가이드 등 첨부>
```

### [Docs] 템플릿
```markdown
## 문서 내용
예시:
- 로그인 기능 주석 추가 요청
- 코드 스타일 설명
- 특정 함수 설명

## 참고 자료
```

---
# PR Convention


## 1. PR 제목 규칙
PR 제목은 다음과 같은 형식을 따릅니다:
```
**[태그] 해당 작업 내용**
```
- 예: [Fix] 로그인 버그 수정, [Feature] 회원가입 화면 구현

## 2. PR 템플릿

```markdown
### PR 작성 전 체크리스트
PR을 생성하기 전에 **Merge 브랜치 확인**: **main으로 보내면 안 됨 :x:**

### 📌 이슈 번호
- 해결된 이슈나 관련된 이슈 번호를 태그합니다.
    - 예) #1 (1번 이슈 관련)

### 💻 작업 내용
- 이번 PR에서 작업한 내용을 간략히 설명해주세요 (이미지 첨부 가능)
    - 예) - [x] 게시글 작성 기능 구현

### 📢 기타 사항
- 리뷰어가 특별히 봐주었으면 하는 부분이나 기타 적고 싶은 사항이 있으면 작성해주세요.
    - 예) 값이 null일 경우에 예외 처리를 더 쉽게 할 수 있는 방법이 있을까요?
```