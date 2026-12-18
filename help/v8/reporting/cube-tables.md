---
product: campaign
title: 큐브를 사용하여 데이터에 대한 보고서 만들기
description: 큐브를 사용하여 보고서를 만드는 방법 알아보기
feature: Reporting
role: User, Developer
level: Beginner
exl-id: 7dbc66ab-a468-40ff-9db2-b33e4fd27754
TQID: 'https://experienceleague.adobe.com/fVo8tGw-kPgGgB7djOQr8tv5MoRvrPr-MF2bzYYKDgI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1314'
ht-degree: 1%
---
# 큐브로 데이터 탐색{#use-cubes-to-create-reports}

>[!BEGINSHADEBOX]

**이 페이지에서:** 큐브를 기반으로 보고서를 만들고, 보고서 셀에서 대상 모집단을 만들고, 데이터베이스에서 데이터를 식별하고 선택할 수 있도록 피벗 테이블을 삽입하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

큐브를 사용하여 보고서를 만들고 데이터베이스에서 데이터를 식별하고 선택합니다. 다음을 수행할 수 있습니다.

* 큐브를 기반으로 보고서를 만듭니다. [자세히 알아보기](#explore-the-data-in-a-report).
* 데이터베이스에서 데이터를 수집하고 목록으로 그룹화합니다(예: 타겟 및 게재를 식별하고 빌드함). [자세히 알아보기](#build-a-target-population).
* 피벗 테이블을 보고서에 삽입하고 기존 큐브를 참조합니다. [자세히 알아보기](#insert-a-pivot-table-into-a-report).

## 보고서의 데이터 탐색 {#explore-the-data-in-a-report}

### 1단계 - 큐브를 기반으로 보고서 만들기 {#step-1---create-a-report-based-on-a-cube}

[큐브가 구성](cube-indicators.md)되면 새 보고서를 만들기 위한 템플릿으로 사용할 수 있습니다.

기존 큐브를 기반으로 보고서를 만들려면 아래 단계를 수행합니다.

1. **[!UICONTROL Reports]** 탭의 **[!UICONTROL Create]** 단추를 클릭하고 방금 만든 큐브를 선택합니다.

   ![새 클라이언트 프로필 큐브 서식 파일을 선택하고 만들기 단추를 사용하여 새 보고서 페이지를 만드는 중](assets/new-report-based-on-cube.png)

1. 확인하려면 **[!UICONTROL Create]** 단추를 클릭하세요. 이렇게 하면 보고서 구성 및 보기 페이지로 이동합니다.

   기본적으로 처음 사용 가능한 두 차원은 행과 열로 제공되지만 값은 테이블에 표시되지 않습니다. 테이블을 생성하려면 기본 아이콘을 누릅니다.

   ![기간 및 생성 날짜 축과 피벗 테이블을 표시할 아이콘이 있는 새 클라이언트 프로필 보고서](assets/cube-report-config.png)

1. 차원의 축을 전환하고, 삭제하고, 새 측정값을 추가하는 등의 작업을 수행할 수 있습니다. 이렇게 하려면 적절한 아이콘을 사용합니다.

   ![새 클라이언트 프로필 보고서에서 Age 옆에 있는 왼쪽 축에서 위쪽 축으로 드래그한 만든 날짜 차원](assets/cube-switch-axis.png)

   이러한 작업은 아래에 자세히 설명되어 있습니다.

### 2단계 - 라인 및 열 선택 {#step-2---select-lines-and-columns}

기본 표시에는 큐브의 처음 두 차원(이 경우 연령 및 도시)이 표시됩니다.

각 축의 **[!UICONTROL Add]** 단추를 사용하면 차원을 추가할 수 있습니다.

![차원을 추가하기 위한 새 클라이언트 프로필 보고서의 줄 축에 있는 추가 단추](assets/cube-switch.png)

1. 테이블의 행과 열에 표시할 차원을 선택합니다. 이렇게 하려면 사용 가능한 차원을 끌어서 놓습니다.
1. 목록에서 테이블에 추가할 차원을 선택합니다.
   ![구/군/시, 국가, 마지막 구매 날짜 및 구매 금액을 나열하는 열 대화 상자에 차원 추가](assets/cube-select-dimension.png)

1. 그런 다음 이 차원의 매개 변수를 선택합니다.

   ![구/군/시에 대한 Dimension 설정: 레이블, 로드 중 확장, 데이터 정렬, 순서 및 표시된 줄 수](assets/cube-dimension-param.png)

   이러한 매개 변수는 선택한 차원의 데이터 유형에 따라 다릅니다.

   예를 들어 날짜의 경우 여러 수준을 사용할 수 있습니다. 자세한 내용은 [측정값 표시](customize-cubes.md#display-measures)를 참조하세요.

   이 경우 다음 옵션을 사용할 수 있습니다.

   ![긴 또는 짧은 형식을 포함한 수준, 연도 및 월별 날짜 차원 설정](assets/cube-config.png)

   다음 중 하나를 수행할 수 있습니다.

   * 로드하는 동안 데이터를 확장합니다. 보고서가 업데이트될 때마다 기본적으로 값이 표시됩니다(기본값: 아니요).
   * 라인 끝에 합계 표시: 데이터가 열에 표시되면 추가 옵션을 사용하여 라인 끝에 합계를 표시할 수 있습니다. 열이 테이블에 추가됩니다(기본값: 예).
   * 정렬 적용: 열의 값은 값, 레이블 또는 측정값을 기준으로 정렬할 수 있습니다(기본값: 값 기준).
   * 오름차순(a-z, 0-9) 또는 내림차순(z-a, 9-0)으로 값을 표시합니다.
   * 로드 시 표시할 열 수를 변경합니다(기본값: 200).

1. **[!UICONTROL Ok]**&#x200B;을(를) 클릭하여 확인합니다. 차원이 기존 차원에 추가됩니다.

   표 위에 있는 노란색 배너에는 변경 내용이 표시됩니다. **[!UICONTROL Save]** 단추를 클릭하여 저장하십시오.

   ![시/도가 줄 축에 추가되었으며 노란색 배너가 보고서 변경 내용을 저장하라는 메시지를 표시합니다](assets/cube-in-report.png)

### 3단계 - 표시할 측정값 구성 {#step-3---configure-the-measures-to-display}

선과 열이 정의되면 표시할 측정값을 선택합니다. 기본적으로 측정 단위는 하나만 표시됩니다.

측정값을 추가하고 구성하려면 아래 단계를 수행합니다.

1. **[!UICONTROL Measures]** 버튼을 클릭합니다.

   ![레이블, 서식 및 단위 옵션이 있는 측정값 구성 대화 상자를 여는 측정값 단추](assets/cube-measure-button.png)

1. **[!UICONTROL Use a measure]** 단추를 사용하여 기존 측정값 중 하나를 선택합니다.

   ![프랑스어, 독일어, 남녀를 나열하는 피벗 테이블 대화 상자에 기존 측정값을 추가](assets/cube-add-measure.png)

   표시할 정보와 서식 옵션을 선택합니다. 옵션 목록은 측정 유형에 따라 다릅니다.

   ![숫자 및 백분율 서식 옵션을 사용하여 측정값 대화 상자를 구성하고 동적 측정값 단추 편집](assets/cube-measure-options.png)

   헤더의 **[!UICONTROL Edit the configuration of the pivot table]** 아이콘을 통해서도 전체 측정을 구성할 수 있습니다.

   ![보고서 도구 모음에서 피벗 테이블 구성 아이콘을 편집합니다](assets/cube-pivot-table-config.png)

   그런 다음 측정값 레이블을 표시할지 여부를 선택할 수 있습니다. [자세히 알아보기](customize-cubes.md#configuring-the-display).

1. 기존 측정값을 기반으로 새 측정값을 작성할 수 있습니다. 이렇게 하려면 **[!UICONTROL Create a measure]**&#x200B;을(를) 클릭하고 구성하십시오.

   ![측정값 유형, 연산자 및 두 측정값의 조합으로 동적 측정값 대화 상자를 만드는 중](assets/cube-create-new-measure.png)

   다음 측정 유형을 사용할 수 있습니다.

   * 측정 조합: 이 측정 유형을 사용하면 기존 측정 단위를 사용하여 새 측정 단위를 작성할 수 있습니다.

     사용 가능한 연산자는 합계, 차이, 곱하기 및 비율입니다.

   * 비율: 이 측정 유형을 사용하면 지정된 차원에 대해 측정된 레코드 수를 계산할 수 있습니다. 차원 또는 하위 차원을 기반으로 비례성을 계산할 수 있습니다.
   * 변형: 이 측정값을 사용하여 레벨 값의 변형을 계산할 수 있습니다.
   * 표준 편차: 이 유형의 측정값을 사용하면 값의 평균과 비교하여 각 셀 그룹 내의 편차를 계산할 수 있습니다. 예를 들어 기존의 모든 세그먼트에 대한 구매 수량을 비교할 수 있습니다.

   생성되면 측정값이 보고서에 추가됩니다.

   ![회사별 남녀 옆에 새로운 독일어 및 영어 측정값을 표시하는 피벗 테이블](assets/cube-display-new-measure.png)

   측정값을 생성하면 해당 측정값을 편집하고 구성을 변경할 수 있습니다. 이렇게 하려면 **[!UICONTROL Measures]** 단추를 클릭한 다음 편집할 측정값의 탭으로 이동합니다.

   **[!UICONTROL Edit the dynamic measure]**&#x200B;을(를) 클릭하여 설정 메뉴에 액세스합니다.

## 대상 모집단 작성 {#build-a-target-population}

큐브를 사용하여 작성된 보고서를 사용하면 테이블에서 데이터를 수집하고 목록에 저장할 수 있습니다.

모집단을 목록으로 그룹화하려면 아래 단계를 수행합니다.

1. 수집할 모집단을 포함하는 셀을 클릭하여 선택한 다음 **[!UICONTROL Add to cart]** 아이콘을 클릭합니다.

   ![선택한 셀을 포함하는 CLIENTS 피벗 테이블의 도구 모음에 있는 장바구니에 추가 아이콘](assets/cube-add-to-cart.png)

   여러 프로필을 수집하는 데 필요한 횟수만큼 수행합니다.

1. 내보내기를 실행하기 전에 콘텐츠를 보려면 **[!UICONTROL Show cart]** 단추를 클릭하십시오.

   ![장바구니 항목 및 내보내기 단추가 있는 장바구니 세부 정보 대화 상자를 여는 장바구니 단추 표시](assets/cube-show-cart.png)

1. **[!UICONTROL Export]** 단추를 사용하여 장바구니에 있는 항목을 목록으로 그룹화합니다.

   목록의 이름을 입력하고 수행할 내보내기 유형을 선택합니다.

   ![새 목록, 레이블, 폴더 및 내보내기 형식, 시작 단추로 내보내기를 사용하여 장바구니 1/2 내보내기 대화 상자](assets/cube-export-report.png)

   내보내기를 실행하려면 **[!UICONTROL Start]**&#x200B;을(를) 클릭합니다.

1. 내보내기가 완료되면 실행 및 처리된 레코드 수를 확인하는 메시지가 표시됩니다.

   ![내보내기 확인 장바구니 2/2 대화 상자(레코드 수 및 닫기 단추로 끝남](assets/cube-export-confirm.png))

   장바구니의 컨텐츠를 저장하거나 장바구니를 비울 수 있습니다.

   새 목록은 **[!UICONTROL Profiles and targets]** 탭을 통해 사용할 수 있습니다.

   ![새 GOLD 받는 사람 목록을 표시하는 프로필 및 대상의 목록 페이지](assets/cube-list-available.png)

## 보고서에 피벗 테이블 삽입 {#insert-a-pivot-table-into-a-report}

표를 만들고 큐브의 데이터를 탐색하려면 아래 단계를 수행합니다.

1. 단일 페이지로 새 보고서를 만들고 피벗 테이블을 삽입합니다.

   ![페이지 활동 및 도구 모음 메뉴의 피벗 테이블 옵션이 있는 보고서 편집기](assets/cube-insert-in-report.png)

1. 페이지의 **[!UICONTROL Data]** 탭에서 큐브를 선택하여 포함된 차원을 처리하고 계산된 측정값을 표시합니다.

   큐브 필드에서 새 클라이언트 프로필 큐브가 선택된 피벗 테이블의 ![데이터 탭](assets/cube-selected-in-report.png)

   이렇게 하면 표시할 보고서를 작성할 수 있습니다. 자세한 내용은 [2단계 - 줄 및 열 선택](#step-2---select-lines-and-columns)을 참조하세요.
