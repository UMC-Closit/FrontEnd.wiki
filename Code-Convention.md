### 목차
> 1. [파일 네이밍](#1-파일-네이밍)
> 2. [뷰 타입 약어](#2-뷰-타입-약어)
> 3. [중괄호 배치](#3-중괄호-배치)
> 4. [코드 들여쓰기](#4-코드-들여쓰기)
> 5. [클래스 레이아웃](#5-클래스-레이아웃)
> 6. [문서 주석 (Documentation comments)](#6-문서-주석-documentation-comments)
> 7. [패키지 구조](#7-패키지-구조)
> 8. [함수](#8-함수)

# Code Convention
---
## **1. 파일 네이밍**

- **클래스 이름**: PascalCase  
  - 예: `MainActivity`, `UserProfileFragment`
- **메서드와 변수 이름**: camelCase  
  - 예: `fetchUserData()`, `userName`
- **상수**: UPPER_SNAKE_CASE  
  - 예: `MAX_USER_COUNT`, `BASE_URL`
- **XML 리소스**:
  - **레이아웃 파일**: snake_case  
    - 예: `activity_main.xml`, `item_user.xml`
  - **문자열 리소스**: snake_case  
    - 예: `error_invalid_input`, `button_submit`

## **2. 뷰 타입 약어**

| **뷰 타입**      | **약어** | **예시 (ID 이름)**       |
|------------------|----------|-------------------------|
| TextView         | `tv`     | `tv_title`, `tv_userName` |
| EditText         | `et`     | `et_email`, `et_password` |
| Button           | `btn`    | `btn_submit`, `btn_login` |
| ImageView        | `iv`     | `iv_profilePicture`     |
| RecyclerView     | `rv`     | `rv_itemList`           |
| CheckBox         | `cb`     | `cb_terms`, `cb_newsletter` |
| RadioButton      | `rb`     | `rb_male`, `rb_female`  |
| LinearLayout     | `ll`     | `ll_container`, `ll_footer` |
| ConstraintLayout | `cl`     | `cl_main`, `cl_header`  |
| ScrollView       | `sv`     | `sv_content`            |
| CardView         | `cv`     | `cv_item`, `cv_product` |
| Switch           | `sw`     | `sw_enable`, `sw_darkMode` |

## **3. 중괄호 배치**

- **K&R 스타일 사용**:
  ```kotlin
  if (condition) {
      // Do something
  } else {
      // Do something else
  }


## **4. 코드 들여쓰기**

- **4 스페이스** 사용 (Tab 금지)


## **5. 클래스 레이아웃**

- 클래스 내용은 아래 순서로 작성:
  1. **프로퍼티(속성)의 선언과 초기화 블록**
  2. **보조 생성자**
  3. **메서드 선언**
  4. **동반 객체 (Companion Object)**

    ```kotlin
    class MyClass {

        // 속성 선언
        private val property1: String
        private val property2: Int

        // 초기화 블록
        init {
            property1 = "Hello"
            property2 = 42
        }

        // 보조 생성자
        constructor(param1: String) { ... }
        constructor(param1: String, param2: Int) { ... }

        // 메소드 선언
        fun method1() { ... }
        fun method2() {
            InternalNestedClass()
            ...
        }

        // 내부에서 사용된 Nested classes
        private class InternalNestedClass { ... }

        // Companion object
        companion object { ... }

        // Nested classes
        class NestedClass { ... }
        class ExternalNestedClass { ... }
    }

## **6. 문서 주석 (Documentation comments)**

- **긴 주석**:
  ```kotlin
  /**
   * This is a documentation comment
   * on multiple lines.
   */

- **짧은 주석**:
  ```kotlin
    /** This is a short documentation comment. */

## **7. 패키지 구조**

- **안드로이드 프로젝트는 패키지를 기능 단위로 구성**:

    ```plaintext
    com.example.app
    ├── data          # 데이터 소스 (API, 데이터베이스, 리포지토리)
    ├── di            # 의존성 주입 (Dagger/Hilt 등)
    ├── ui            # UI 관련 클래스 (Activity, Fragment)
    │   ├── main      # 메인 화면
    │   ├── ...       # 기타 화면
    ├── utils         # 유틸리티 클래스 (공용 함수)
    ├── model         # 데이터 모델 클래스
## **8. 함수**

### **이름**

- 함수 이름은 **카멜케이스(camelCase)**로 작성되며, 일반적으로 동사 또는 동사구로 작성:
  - 예: `sendMessage()`, `stop()`

- `@Composable` 함수는 **파스칼케이스(PascalCase)**로 작성되며 명사처럼 작명:
  ```kotlin
  @Composable
  fun NameTag(name: String) {
      // …
  }

- 테스트 함수에는 **밑줄**을 표시할 수 있다:
  ```kotlin
  @Test fun pop_emptyStack() {
      // …
  }

### **복합적인 행동**

- 여러 작업을 수행하는 함수는 작업의 순서를 이름에 반영:
  - 예: `fetchAndUpdateUserData()` → 데이터를 가져오고 갱신

### **비동기 함수**

- **Coroutine** 또는 비동기 호출을 사용하는 경우 `suspend` 키워드를 사용하여 명확히 표현:
  - 예: `fetchUserListAsync()`, `uploadImage()`

### **서버 통신 함수**

- **HTTP Method 기반 네이밍**:
  - **GET**: 데이터를 가져오는 API 호출
    - 예: `getUserList()`, `getProductDetails()`
  - **POST**: 서버에 데이터를 전송
    - 예: `postOrder()`, `postFeedback()`
  - **PUT**: 기존 데이터를 수정
    - 예: `putProfile()` → 사용자 프로필 수정
  - **DELETE**: 데이터를 삭제
    - 예: `deleteAccount()`, `deletePost()`

