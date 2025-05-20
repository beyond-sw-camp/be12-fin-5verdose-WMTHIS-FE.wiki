## 재고 관리시스템 WMTHIS


## WMTHIS 사이트 바로가기
https://www.wmthis.n-e.kr/account/login

## WMTHIS서비스 소개

### 프로젝트 배경

* 외식업계에서는 여전히 수기로 재고조사를 권장하는 경우가 많아, 정확한 재고 파악과 체계적인 관리에 한계점.
* 메뉴 판매 시, 레시피에 명시된 정량을 기준으로 재료 소비량을 자동 계산하여,
남은 재고를 실시간으로 업데이트하고 효율적으로 관리할 수 있는 시스템이 필요해 자동화된 재고 관리 시스템을 구축하였습니다. 

### 핵심 기능

<details>
  <summary>📦 <strong>1. 재고 자동 관리</strong></summary>

주문 시 자동으로 재고 사용량을 계산 및 차감하는 기능을 제공합니다.

![image01](https://github.com/user-attachments/assets/03f84fc8-7930-48b5-8bca-824e8bf8eb6a)

</details>

<details>
  <summary>📦 <strong>2. 매장간 거래</strong></summary>

단순히 재고를 관리하는 데 그치지 않고, 남는 재고를 다른 매장에 판매할 수 있는 ‘거래 기능’을 제공합니다.

![image02](https://github.com/user-attachments/assets/5a00d42f-6677-4c04-92b1-f553519efb1b)

</details>

<details>
  <summary>📦 <strong>3. 매장 현황 분석</strong></summary>

기간 및 일자별 매출 현황, 메뉴별 판매 데이터 분석, 재고 관점에서 다층적 분석을 제공합니다.

![image03](https://github.com/user-attachments/assets/b868c4b2-073c-463f-ae67-7c43db204eef)

</details>

### 기본 기능
<details>
  <summary>📦 <strong>재고 표준 정보 </strong></summary>
관리할 재고의 표준정보를 등록하는 기능을 제공합니다.

![image04](https://github.com/user-attachments/assets/3a6c12ae-77fd-4ce7-8f7d-9c4109993341)

</details>

<details>
  <summary>📦 <strong> 실재고 입고 </strong></summary>

등록된 표준정보를 활용해 입고 수량, 입고 가격만 입력하면 해당 재고가 등록하는 기능 제공합니다.

![image05](https://github.com/user-attachments/assets/6175ce5a-b77b-48c2-9818-f31d8056d10e)


</details>

<details>
  <summary>📦 <strong> 메뉴 관리 </strong></summary>

사용자의 가게에서 제공하는 메뉴를 등록할 수 있는 기능을 제공합니다.

![image06](https://github.com/user-attachments/assets/ffa98b10-1448-4497-95d0-289ab1b86b4a)


</details>

<details>
  <summary>📦 <strong> 옵션 관리 </strong></summary>

옵션에 대한 이름, 재고 소요량, 가격을 지정하여 관리하는 기능을 제공합니다.

![image07](https://github.com/user-attachments/assets/5f1ed271-ed8c-4b2b-a770-71cf9c135a42)


</details>

## 📁 디렉토리 구조

```
└─src
    ├─api                     # API 호출 관련 디렉토리
    ├─assets
    │  ├─fonts                # 폰트 파일 디렉토리
    │  └─image                # 이미지 파일 디렉토리
    ├─components              # 페이지 공통으로 사용하는 디렉토리
    │  ├─account_management   # 로그인 관련 디렉토리
    │  ├─alerts               # 삭제, 성공 모달창 관련 디렉토리
    │  ├─common               # 헤더 관련 디렉토리
    │  ├─inventory_management # 재고관리 관련 디렉토리
    │  ├─market_management    # 장터 관련 디렉토리
    │  ├─menu_management      # 메뉴 관련 최상위 디렉토리
    │  │  ├─category          # 카테고리 관련 디렉토리
    │  │  ├─menu              # 메뉴 관련 디렉토리
    │  │  └─option            # 옵션 관련 디렉토리
    │  ├─pos_management       # 포스기 관련 디렉토리
    │  └─sales_management     # 판매페이지 관련 디렉토리
    ├─plugins                 # 플러그인 관리 디렉토리
    ├─router                  # 라우팅 관리 디렉토리
    └─stores                  # Pinia/Vuex 등 상태관리 디렉토리
```
