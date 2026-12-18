---
title: 워크플로 데이터 사용
description: 워크플로우 데이터 사용 방법 알아보기
feature: Workflows, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 5014c2ed-2a74-4122-b7b9-d3703db7ab12
TQID: 'https://experienceleague.adobe.com/MeXrY93e-BFOK0OdPAXrnv8baT15WZWwYhXMdFjf1vw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '919'
ht-degree: 5%
---
# 워크플로 데이터 사용{#how-to-use-workflow-data}

>[!BEGINSHADEBOX]

**이 페이지에서:** 워크플로우 임시 작업 테이블을 표시하고 분석하고, 게재에서 targetData 필드를 사용하고, 워크플로우 데이터로 메시지를 개인화할 수 있도록 목록과 데이터베이스를 업데이트하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

워크플로우 활동을 사용하여 여러 작업을 수행할 수 있습니다. 아래 사용 샘플을 찾아 목록을 만들고, 구독을 관리하고, 워크플로우를 통해 메시지를 보내거나, 게재 및 대상자를 보강하여 데이터베이스를 업데이트합니다.

[워크플로 사용 사례](workflow-use-cases.md)에서 일련의 워크플로 사용 사례를 사용할 수 있습니다.

## 데이터 수명 주기 {#data-life-cycle}

### 워크플로우 임시 작업 테이블 {#work-table}

워크플로우에서 한 활동에서 다른 활동으로 전송된 데이터는 임시 작업 표에 저장됩니다.

해당 전환을 마우스 오른쪽 버튼으로 클릭하여 이 데이터를 표시하고 분석할 수 있습니다.

![대상 표시 및 대상 분석 옵션을 표시하는 전환에 마우스 오른쪽 단추 클릭 메뉴를 사용하는 워크플로](assets/wf-right-click-analyze.png)

이렇게 하려면 관련 메뉴를 선택합니다.

* **[!UICONTROL Display the target...]**

  이 메뉴는 대상 모집단에서 사용 가능한 데이터를 표시합니다.

  ![모집단 보기 창, 데이터 탭에서 대상 레코드를 해당 필드와 함께 나열합니다.](assets/wf-right-click-display.png)

  **[!UICONTROL Schema]** 탭에서 작업 테이블의 구조에 액세스할 수 있습니다.

  ![모집단 보기 창, 스키마 탭, 임시 작업 테이블 구조 표시:enrich 작업 테이블 및 해당 필드 표시](assets/wf-right-click-schema.png)

  자세한 내용은 [작업 테이블 및 워크플로 스키마](monitor-workflow-execution.md#worktables-and-workflow-schema)를 참조하세요.

* **[!UICONTROL Analyze target...]**

  이 메뉴를 사용하여 전환 데이터에 대한 통계 및 보고서를 생성할 수 있는 설명 분석 마법사에 액세스할 수 있습니다.

  [이 섹션](../../v8/reporting/about-descriptive-analysis.md)에서 설명 분석 마법사를 사용하는 방법을 알아봅니다.

워크플로우가 실행되면 대상 데이터가 제거됩니다. 마지막 작업 테이블만 액세스할 수 있습니다. 모든 작업 표에 액세스할 수 있도록 워크플로를 구성할 수 있습니다. 워크플로 속성에서 **[!UICONTROL Keep the result of interim populations between two executions]** 옵션을 선택하십시오.

![두 실행 사이에 중간 모집단 결과 유지 옵션이 선택된 워크플로우 속성](assets/wf-purge-data-option.png)

>[!CAUTION]
>
>**프로덕션** 워크플로에서는 이 옵션을 체크해서는 **안 됩니다**. 이 옵션은 결과를 분석하는 데 사용되며 테스트 목적으로만 설계되었기 때문에 개발 또는 스테이징 환경에서만 사용해야 합니다.


### 대상 데이터 활용 {#target-data}

워크플로우 임시 작업 테이블에 저장된 데이터는 개인화 작업에 사용할 수 있습니다. 데이터는 [개인화 필드](../../v8/send/personalization-fields.md)에서 사용할 수 있습니다.

예를 들어 게재 시 목록을 통해 수집된 데이터를 사용할 수 있습니다. 이렇게 하려면 다음 구문을 사용합니다.

```
%= targetData.FIELD %
```

**[!UICONTROL Target extension]**(targetData) 유형 개인화 요소는 타깃팅 워크플로우에 사용할 수 없습니다. 게재 대상은 워크플로우에 빌드되고 게재의 인바운드 전환에서 지정되어야 합니다.

다음 예제에서는 개인화된 이메일에 사용할 고객에 대한 정보 목록을 수집하고 있습니다. 다음 단계를 적용합니다.

1. 정보를 수집할 워크플로우를 만들고 데이터베이스에 이미 있는 데이터와 조정한 다음 게재를 시작합니다.

   ![데이터 로드(파일), 데이터 보강 및 게재 활동이 순차적으로 연결된 워크플로우입니다.](assets/wf-targetdata-sample-1.png)

1. 이 예제에서 파일 콘텐츠는 다음과 같습니다.

   ```
   Music,First name,Last name,Account,CD/DVD,Card
   Pop,David,BLAIR,4323,CD,0
   Rock,Daniel,ARCARI,3222,DVD,1
   Disco,Uma,ALTON,0488,DVD,0
   Jazz,Paul,BOLES,6475,CD,1
   Jazz,David,BOUKHARI,0841,DVD,1
   [...]
   ```

   파일을 로드하려면 다음과 같이 **[!UICONTROL Data loading (file)]** 활동을 구성하십시오.

   ![샘플 CSV 파일, 해당 열의 미리 보기 및 로컬 컴퓨터에서 파일을 업로드하는 데이터 로드(파일) 활동.](assets/wf-targetdata-sample-2.png)

1. 수집된 데이터를 Adobe Campaign 데이터베이스에 이미 있는 데이터와 조정하도록 **[!UICONTROL Enrichment]** 활동을 구성합니다. 여기서 조정 키는 계정 번호입니다.

   ![데이터 보강 활동, 조정 탭(원본 표현식 계정이 대상 계정과 @account.](assets/wf-targetdata-sample-3.png)

1. **[!UICONTROL Delivery]**&#x200B;을(를) 구성하십시오. 템플릿으로 만들고 인바운드 전환으로 받는 사람을 지정합니다.

   ![인바운드 이벤트 및 준비 작업에 의해 지정된 수신자와 함께 템플릿에서 게재 활동을 만들었습니다.](assets/wf-targetdata-sample-4.png)

   >[!CAUTION]
   >
   >전환에 포함된 데이터만 게재를 개인화하는 데 사용할 수 있습니다. **targetData** 유형 개인화 필드는 **[!UICONTROL Delivery]** 활동의 인바운드 모집단에만 사용할 수 있습니다.

1. 게재 템플릿에서 워크플로우에서 수집된 필드를 사용합니다.

   이렇게 하려면 **[!UICONTROL Target extension]** 형식 개인화 필드를 삽입합니다.

   ![Target 확장이 열려 있는 게재 편집기 개인화 메뉴에서 음악, 계정 및 카드와 같은 필드를 나열합니다.](assets/wf-targetdata-sample-5.png)

   여기에서는 워크플로우에서 수집한 파일에 명시된 대로 고객이 좋아하는 음악 장르와 미디어 유형(CD 또는 DVD)을 삽입하려고 합니다.

   추가로, 우리는 충성도 카드 소지자, 즉 &#39;카드&#39; 값이 1인 수신자를 위한 쿠폰을 추가할 것입니다.

   ![targetData.Card가 1이고 targetData.Music 개인 설정이 있는 경우 10% 할인이 추가되는 스크립트가 있는 게재 콘텐츠.](assets/wf-targetdata-sample-6.png)

   **[!UICONTROL Target extension]**(targetData) 유형 데이터는 모든 개인화 필드와 동일한 특성을 사용하여 게재에 삽입됩니다. 제목, 링크 레이블 또는 링크 자체에서도 사용할 수 있습니다.


## 데이터베이스 업데이트 {#update-the-database}

수집된 모든 데이터는 데이터베이스 또는 게재를 업데이트하는 데 사용할 수 있습니다. 예를 들어 메시지 콘텐츠 개인화 가능성을 보강할 수 있습니다(메시지에 계약 수 포함, 지난해 평균 장바구니 지정 등). 또는 세부 모집단 타겟팅(계약 공동 소유자에게 메시지 보내기, 온라인 서비스 우수 구독자 1,000명 타겟팅 등) 이 데이터를 내보내거나 목록에 보관할 수도 있습니다.

### 목록 업데이트  {#list-updates}

두 가지 전용 활동을 사용하여 Adobe Campaign 데이터베이스 및 기존 목록의 데이터를 업데이트할 수 있습니다.

* **[!UICONTROL List update]** 활동을 통해 작업 테이블을 데이터 목록에 저장할 수 있습니다.

  기존 목록을 선택하거나 만들 수 있습니다. 이 경우 이름과 레코드 폴더가 계산됩니다.

  ![목록을 명시적으로 지정한 업데이트 활동을 나열, 고유 테이블로 타겟팅 차원 데이터베이스에 저장했습니다.](assets/s_user_create_list.png)

  [목록 업데이트](list-update.md)를 참조하세요.

* **[!UICONTROL Update data]** 활동에서는 데이터베이스의 필드에 대한 대량 업데이트를 수행합니다.

  자세한 내용은 [데이터 업데이트](update-data.md)를 참조하세요.

### 구독 관리 {#subscription-management}

워크플로우를 통해 정보 서비스에 수신자를 구독 및 구독 취소하는 방법에 대한 자세한 내용은 [구독 서비스](subscription-services.md)를 참조하세요.
