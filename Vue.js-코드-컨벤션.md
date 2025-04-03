# Vue.js 코드 컨벤션

## 📂 폴더 및 파일명

### ✅ 파일명 (Vue 컴포넌트)
- 파스칼케이스(PascalCase) 사용
- 예시: `UserProfile.vue`, `OrderHistory.vue`

### ✅ 폴더명
- 기능 이름을 간결하게 작성
- 예시: ``` user/ order/ dashboard/ ```


### ✅ 파일 위치
- `assets` 폴더 밑의 세부 폴더에 저장
- 예시: ``` assets/ ├─ components/ │ ├─ UserProfile.vue │ ├─ OrderList.vue ├─ styles/ ├─ images/ ```


---

## 📌 Vue 파일 구조

### ✅ 파일 구성 순서
1. `<script>`
2. `<template>`
3. `<style>`

### ✅ 코드 스타일
- Prettier 기본 스타일 적용

### 🔹 예시:
```vue
<script>
export default {
name: "UserProfile",
data() {
  return {
    userName: "홍길동",
  };
},
methods: {
  fetchUserData() {
    // 사용자 데이터 가져오기
  },
},
};
</script>

<template>
<div class="user_profile_container">
  <h1>{{ userName }}</h1>
</div>
</template>

<style scoped>
.user_profile_container {
padding: 20px;
}
</style>
```

## 🏷 CSS 스타일링 규칙

### ✅ 클래스 이름

- 스네이크케이스 (snake_case) 사용

### ✅ 최상위 div의 클래스 이름

- `{기능}_container` 형식으로 작성

### 🔹 예시:

```html
<div class="user_profile_container">
  <p class="user_info_text">사용자 정보</p>
</div>
```

## 💡 네이밍 규칙

### ✅ 변수 및 함수

- 카멜케이스 (CamelCase) 사용

### ✅ 여러 단어 조합 시 간결하게 작성

### ✅ 함수, 변수는 용도가 명확하게 보이도록 작성

### 🔹 변수 예시:

```js
let userName = "홍길동"; 
let loginStatus = true;
```

### 🔹 함수 예시:

```js
function fetchUserData() {} // 사용자 데이터 가져오기
function updateUserProfile() {} // 프로필 업데이트
```
