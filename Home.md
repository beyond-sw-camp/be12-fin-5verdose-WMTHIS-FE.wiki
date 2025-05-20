## 재고 관리시스템 WMTHIS


## WMTHIS 사이트 바로가기
https://www.wmthis.n-e.kr

## WMTHIS서비스 소개

### 프로젝트 배경

* 외식업계에서는 여전히 수기로 재고조사를 권장하는 경우가 많아, 정확한 재고 파악과 체계적인 관리에 한계점.
* 메뉴 판매 시, 레시피에 명시된 정량을 기준으로 재료 소비량을 자동 계산하여,
남은 재고를 실시간으로 업데이트하고 효율적으로 관리할 수 있는 시스템이 필요해 자동화된 재고 관리 시스템을 구축하였습니다. 

### 핵심 기능

<details>
  <summary>📦 <strong>1. 재고 자동 관리</strong></summary>

주문 시 자동으로 재고 사용량을 계산 및 차감하는 기능을 제공합니다.

![gif14](https://github.com/user-attachments/assets/ac803e85-d403-40fd-af80-62030fbdf4a2)

</details>

<details>
  <summary>📦 <strong>2. 매장간 거래</strong></summary>

단순히 재고를 관리하는 데 그치지 않고, 남는 재고를 다른 매장에 판매할 수 있는 ‘거래 기능’을 제공합니다.

![제목을-입력해주세요_ (12)](https://github.com/user-attachments/assets/e40e8553-08ba-4c90-987f-78af8d5e2943)

</details>

<details>
  <summary>📦 <strong>3. 매장 현황 분석</strong></summary>

기간 및 일자별 매출 현황, 메뉴별 판매 데이터 분석, 재고 관점에서 다층적 분석을 제공합니다.

![2025_05_19_16_05_17_197-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/92d80f87-29a5-4618-9de1-d9b2cdadb1f7)


</details>

### 기본 기능
<details>
  <summary>📦 <strong>재고 표준 정보 </strong></summary>
관리할 재고의 표준정보를 등록하는 기능을 제공합니다.

![제목을-입력해주세요_ (8)](https://github.com/user-attachments/assets/a36306a4-ed1f-4ebc-873b-9681419767f3)

</details>

<details>
  <summary>📦 <strong> 실재고 입고 </strong></summary>

등록된 표준정보를 활용해 입고 수량, 입고 가격만 입력하면 해당 재고가 등록하는 기능 제공합니다.

![제목을-입력해주세요_ (11)](https://github.com/user-attachments/assets/dc1545a8-7a1f-412e-b6c9-c450a4ba5252)

</details>

<details>
  <summary>📦 <strong> 메뉴 관리 </strong></summary>

사용자의 가게에서 제공하는 메뉴를 등록할 수 있는 기능을 제공합니다.

![image11](https://github.com/user-attachments/assets/3be8e29e-e3bb-4df5-a6ae-9ddc020d9448)


</details>

<details>
  <summary>📦 <strong> 옵션 관리 </strong></summary>

옵션에 대한 이름, 재고 소요량, 가격을 지정하여 관리하는 기능을 제공합니다.

![image10](https://github.com/user-attachments/assets/fd37e455-61f7-4241-9eaf-76249df1f5b1)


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
