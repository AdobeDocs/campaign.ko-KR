---
product: campaign
title: 보강
description: 데이터 보강 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows, Enrichment Activity, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 23bfabac-62cc-4f86-a739-a34a0e183c31
TQID: 'https://experienceleague.adobe.com/f5zQLS5AXT8OcK4BVB0oH6qShvjmZfTgUS6uchiEsZ8'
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
  - id: a643fca8-db7d-5178-8513-7b8f51dfd239
    internal-label: Enrichment Activity
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1768'
ht-degree: 1%
---
# 보강{#enrichment}

>[!BEGINSHADEBOX]

**이 페이지에서:** 프로필 목록에 정보를 추가하고 기존 테이블에 연결할 수 있도록 데이터 추가, 링크 만들기, 데이터 조정 구성, 데이터 보강 활동으로 오퍼 제안 삽입 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL Enrichment]** 활동을 사용하면 프로필 목록에 정보를 추가하고 기존 테이블에 대한 링크를 추가할 수 있습니다(새 조인 만들기). 데이터베이스에 프로필이 있는 조정 기준도 정의할 수 있습니다.

![상위 1000개 활동을 제공하는 3개의 뉴스레터 및 레이블 서비스와 같은 데이터 보강 활동이 포함된 워크플로 다이어그램입니다.](assets/enrichment_design.png)

## 정의 {#definitions}

데이터 보강 활동을 사용하려면 데이터를 추가할 때 사용할 수 있는 다양한 옵션에 익숙해야 합니다.

![데이터 보강 활동 데이터 추가 링크를 열어 추가할 5가지 데이터 유형으로 추가 데이터 마법사를 엽니다.](assets/enrichment_edit.png)

**[!UICONTROL Data linked to the filtering dimension]** 옵션을 사용하면 다음에 액세스할 수 있습니다.

* 필터링 차원의 데이터: 작업 테이블 데이터에 액세스
* 필터링 차원에 연결된 데이터: 작업 테이블에 연결된 데이터에 액세스

![필터링 차원의 데이터 및 필터링 차원 옵션에 연결된 데이터가 있는 페이지를 추가할 필드를 선택하십시오.](assets/wf_enrich_linkoptions.png)

**[!UICONTROL A link]** 옵션을 사용하면 데이터베이스의 모든 테이블에 조인을 만들 수 있습니다.

![컬렉션 정의가 선택된 네 개의 링크 형식과 링크 대상 섹션이 나열된 링크 정의 페이지입니다.](assets/wf_enrich_linkstype.png)

링크에는 네 가지 유형이 있습니다.

* **[!UICONTROL Define a collection]**: 테이블 사이에 1-N 카디널리티가 있는 링크를 정의할 수 있습니다.
* **[!UICONTROL Define a link whose target is still available]**: 테이블 간에 1-1 카디널리티가 있는 링크를 정의할 수 있습니다. 조인 조건은 대상 테이블의 단일 레코드로 정의해야 합니다.
* **[!UICONTROL Define a link whose target does not necessarily exist in the base]**: 테이블 간에 0-1 카디널리티가 있는 링크를 정의할 수 있습니다. 조인 조건은 0 또는 1(최대)로 정의해야 합니다. 대상 테이블에 기록합니다.

  이 옵션은 **[!UICONTROL Enrichment]** 활동의 **[!UICONTROL Edit additional data]** 링크를 통해 액세스할 수 있는 **[!UICONTROL Simple Join]** 탭에서 구성되었습니다.

* **[!UICONTROL Define a link by searching for a reference among several options]**: 이 유형의 링크는 고유 레코드에 대한 조정을 정의합니다. Adobe Campaign은 고유 레코드에 대한 참조를 저장하기 위해 대상 테이블에 외래 키를 추가하여 대상 테이블에 대한 링크를 만듭니다.

  이 옵션은 **[!UICONTROL Enrichment]** 활동의 **[!UICONTROL Edit additional data]** 링크를 통해 액세스할 수 있는 **[!UICONTROL Reconciliation and deduplication]** 탭에서 구성되었습니다.

해당 컨텍스트에서 데이터 보강 활동의 운영에 대해 자세히 설명하는 사용 사례는 다음 섹션에서도 사용할 수 있습니다.

* [사용자 지정 날짜 필드를 사용한 전자 메일 강화](email-enrichment-with-custom-date-fields.md).
* [데이터 강화](enrich-data.md)
* [요약 목록 만들기](create-a-summary-list.md)

## 정보 추가 {#adding-information}

**[!UICONTROL Enrichment]** 활동을 사용하여 작업 테이블에 열을 추가합니다. 이 활동은 쿼리 활동을 보완하는 데 사용할 수 있습니다.

추가 열의 구성은 [데이터 추가](query.md#adding-data)에 자세히 설명되어 있습니다.

**[!UICONTROL Primary set]** 필드를 사용하면 인바운드 전환을 선택할 수 있습니다. 이 활동의 작업 테이블 데이터가 보강됩니다.

**[!UICONTROL Add data]** 링크를 클릭하고 추가할 데이터 형식을 선택합니다. 제공되는 데이터 유형 목록은 플랫폼에 설치된 모듈 및 옵션에 따라 다릅니다. 최소 구성에서는 항상 필터링 차원에 연결된 데이터와 링크를 추가할 수 있습니다.

![데이터 보강 활동 데이터 추가 링크를 열어 추가할 5가지 데이터 유형으로 추가 데이터 마법사를 엽니다.](assets/enrichment_edit.png)

아래 예에서 아웃바운드 전환은 타겟팅된 프로필의 나이에 대한 정보로 보강됩니다.

![연령 필드가 있는 페이지를 추가할 데이터(타겟팅 차원에서 선택되었고 출력 열에 나열됨)](assets/enrichment_add_data.png)

데이터 보강 활동의 인바운드 전환을 마우스 오른쪽 단추로 클릭하여 데이터 보강 단계 전에 데이터를 조회합니다.

![대상 표시 옵션이 강조 표시된 유니온 2 이후의 전환에 대한 상황에 맞는 메뉴](assets/enrichment_content_before.png)

작업 테이블에는 다음 데이터와 관련 스키마가 포함되어 있습니다.

![데이터 보강 전에 작업 테이블 데이터가 있는 모집단과 기본 키 및 타깃팅 차원이 있는 해당 스키마를 봅니다.](assets/enrichment_content_before_a.png)

데이터 보강 단계 출력에서 이 작업을 반복합니다.

![대상 표시 옵션이 강조 표시된 데이터 보강 3 활동 이후의 전환에 대한 상황에 맞는 메뉴](assets/enrichment_content_after.png)

프로필 나이 관련 데이터가 추가되었음을 알 수 있습니다.

![추가된 사용 기간 열이 있는 모집단과 사용 기간, 기본 키 및 타깃팅 차원이 있는 보강된 스키마를 봅니다.](assets/enrichment_content_after_a.png)

일치하는 스키마도 보강되었습니다.

## 추가 데이터 관리 {#managing-additional-data}

이전에 정의한 추가 데이터를 유지하지 않으려면 **[!UICONTROL Keep all additional data from the main set]** 옵션을 선택 취소합니다. 이 경우 데이터 보강 활동에서 선택한 추가 열만 송신 작업 표에 추가됩니다. 활동 업스트림에 추가된 추가 정보는 저장되지 않습니다.

기본 집합의 모든 추가 데이터를 지우고 나이(타깃팅 차원)만 나열한 상태로 ![데이터 보강 탭.](assets/enrichment_edit_without_additional.png)

데이터 보강 단계 출력의 데이터 및 스키마는 다음과 같습니다.

![주 집합 추가 데이터 없이 데이터 보강 후 나이 열과 스키마가 있는 모집단 보기 창.](assets/enrichment_content_after_without_additional.png)

## 링크 만들기 {#creating-a-link}

데이터 보강 활동을 사용하여 작업 데이터와 Adobe Campaign 데이터베이스 간에 링크를 만들 수 있습니다. 이 링크는 인바운드 데이터 간의 워크플로우에 대한 로컬 링크입니다.

예를 들어, 계정 번호, 국가 및 수신자의 이메일이 포함된 파일의 데이터를 로드하는 경우 해당 프로필에서 이 정보를 업데이트하려면 국가 테이블에 대한 링크를 만들어야 합니다.

그렇게 하려면 다음 단계를 적용합니다.

1. 다음 유형의 파일을 수집하고 로드합니다.

   ```
   Account number;Country;Email
   18D65;FRANCE;agnes@gmail.com
   243PP;RUSSIA;paul@gmail.com
   55H87;CROATIA;dave@gmail.com
   56U81;USA;susan@gmail.com
   853PI;ITALY;anna@gmail.com
   890LP;FRANCE;robert@gmail.com
   83TY2;SWITZERLAND;mike@gmail.com
   ```

1. 데이터 보강 활동을 편집하고 **데이터 추가...** 링크를 클릭하여 Country 테이블로 조인을 만듭니다.

   ![데이터 보강 활동의 데이터 추가 링크를 사용하여 파일 수집기, 데이터 로드(파일) 및 보강이 포함된 워크플로우입니다.](assets/enrichment_edit_after_file_box.png)

1. **[!UICONTROL Link definition]** 옵션을 선택하고 **[!UICONTROL Next]** 단추를 클릭합니다. 만들 링크의 유형을 지정합니다. 이 예제에서는 파일 수신자의 국가를 데이터베이스의 전용 테이블에 있는 사용 가능한 국가 목록에 있는 국가와 조정하려고 합니다. **[!UICONTROL Define a link by searching for a reference among several options]** 옵션을 선택합니다. **[!UICONTROL Target schema]** 필드에서 국가 테이블을 선택합니다.

   ![링크 정의를 사용하여 여러 옵션 및 국가(nms) 대상 간의 참조를 검색하여 링크를 정의합니다.](assets/enrichment_add_a_link_select_option4.png)

1. 마지막으로 소스 파일 값을 데이터베이스의 값과 연결할 필드를 선택합니다.

   ![원본 국가를 국가 스키마의 영어 레이블 필드에 매핑하는 링크 정의 조인 조건](assets/enrichment_add_a_link_select_join.png)

이 데이터 보강 활동의 출력에서 임시 스키마에는 국가 테이블에 대한 링크가 포함됩니다.

![외래 키와 국가 링크 및 해당 필드가 있는 생성된 구조를 표시하는 결과 창 스키마 탭입니다.](assets/enrichment_external_link_schema.png)

## 데이터 조정 {#data-reconciliation}

데이터 보강 활동은 데이터베이스에 데이터가 로드된 후를 포함하여 데이터 조정을 구성하는 데 사용할 수 있습니다. 이 경우 **[!UICONTROL Reconciliation]** 탭에서 Adobe Campaign 데이터베이스의 데이터와 작업 테이블의 데이터 간의 연결을 정의할 수 있습니다.

**[!UICONTROL Identify the targeting document based on work data]** 옵션을 선택하고 링크를 만들 스키마를 지정하고 가입 조건을 정의합니다. 이렇게 하려면 작업 데이터(**[!UICONTROL Source expression]**)와 타겟팅 차원(**[!UICONTROL Destination expression]**)에서 조정할 필드를 선택합니다.

조정 기준을 하나 이상 사용할 수 있습니다.

![작업 데이터와 원본 및 대상 식에서 문서를 식별하는 조정 탭](assets/enrichment_reconciliations_tab_01.png)

여러 조인 조건이 지정된 경우 데이터를 함께 연결할 수 있도록 모두 를 확인해야 합니다.

## 오퍼 제안 삽입 {#inserting-an-offer-proposition}

데이터 보강 활동을 통해 게재 수신자를 위한 오퍼 또는 오퍼에 대한 링크를 추가할 수 있습니다.

데이터 보강 활동에 대한 자세한 내용은 이 [섹션](enrichment.md)을 참조하세요.

예를 들어 게재 전에 수신자 쿼리에 대한 데이터를 보강할 수 있습니다.

![쿼리 활동, 데이터 보강 활동 및 DM 게재 활동이 순차적으로 연결된 워크플로우입니다.](assets/int_enrichment_offer1.png)

쿼리를 구성한 후([섹션](query.md) 참조):

1. 데이터 보강 활동을 추가하고 엽니다.
1. **[!UICONTROL Enrichment]** 탭에서 **[!UICONTROL Add data]**&#x200B;을(를) 선택합니다.
1. 추가할 데이터 형식에서 **[!UICONTROL An offer proposition]**&#x200B;을(를) 선택하십시오.

   ![오퍼 제안이 선택된 페이지를 추가할 데이터 형식을 선택하십시오.](assets/int_enrichment_offer2.png)

1. 추가할 제안에 대한 레이블과 식별자를 지정합니다.
1. 오퍼 선택을 지정합니다. 다음과 같은 두 가지 옵션이 있습니다.

   * **[!UICONTROL Search for the best offer in a category]**: 이 옵션을 선택하고 오퍼 엔진 호출 매개 변수(오퍼 공간, 카테고리 또는 테마, 연락 날짜, 유지할 오퍼 수)를 지정하십시오. 엔진은 이러한 매개 변수에 따라 추가할 오퍼를 자동으로 계산합니다. **[!UICONTROL Category]** 또는 **[!UICONTROL Theme]** 필드를 동시에 완료하지 않는 것이 좋습니다.

     ![최상의 오퍼 검색을 위해 식별자, 레이블, 공간, 오퍼 범주 및 연락처 날짜 필드가 있는 오퍼 제안 페이지](assets/int_enrichment_offer3.png)

   * **[!UICONTROL A predefined offer]**: 이 옵션을 선택하고 오퍼 스페이스, 특정 오퍼 및 연락 날짜를 지정하여 오퍼 엔진을 호출하지 않고 추가하려는 오퍼를 직접 구성하십시오.

     ![사전 정의된 오퍼에 대한 식별자, 레이블, 공간, 특정 오퍼 및 연락 날짜가 포함된 오퍼 제안 페이지.](assets/int_enrichment_offer4.png)

1. 그런 다음 선택한 채널에 해당하는 게재 활동을 구성합니다. [크로스 채널 게재](cross-channel-deliveries.md)를 참조하세요.

   미리 보기에 사용할 수 있는 제안 수는 게재에서 직접 수행하는 가능한 구성이 아니라 데이터 보강 활동에서 수행되는 구성에 따라 다릅니다.

오퍼 제안을 지정하려면 오퍼에 대한 링크를 참조하도록 선택할 수도 있습니다. 자세한 내용은 다음 섹션 [오퍼에 대한 링크 참조](#referencing-a-link-to-an-offer)를 참조하세요.

## 오퍼에 대한 링크 참조 {#referencing-a-link-to-an-offer}

데이터 보강 활동에서 오퍼에 대한 링크를 참조할 수도 있습니다.

방법은 다음과 같습니다.

1. 활동의 **[!UICONTROL Enrichment]** 탭에서 **[!UICONTROL Add data]**&#x200B;을(를) 선택합니다.
1. 추가할 데이터 형식을 선택하는 창에서 **[!UICONTROL A link]**&#x200B;을(를) 선택합니다.
1. 설정하려는 링크 유형과 대상을 선택합니다. 이 경우 타겟은 오퍼 스키마입니다.

   ![대상을 항상 사용할 수 있고 마케팅 오퍼(nms)를 대상 스키마로 사용하는 링크가 있는 링크 정의 페이지입니다.](assets/int_enrichment_link1.png)

1. 데이터 보강 활동의 인바운드 테이블 데이터(여기서 수신자 테이블)와 오퍼 테이블 간의 조인을 지정합니다. 예를 들어 오퍼 코드를 수신자에게 연결할 수 있습니다.

   ![식별자 오퍼를 사용하여 소스 cryptedId를 오퍼 코드에 연결하는 링크 정의 조인 조건](assets/int_enrichment_link2.png)

1. 그런 다음 선택한 채널에 해당하는 게재 활동을 구성합니다. [크로스 채널 게재](cross-channel-deliveries.md)를 참조하세요.

   >[!NOTE]
   >
   >미리보기에 사용할 수 있는 제안의 수는 게재에서 수행되는 구성에 따라 달라집니다.

## 오퍼 순위 및 가중치 저장 {#storing-offer-rankings-and-weights}

기본적으로 **데이터 보강** 활동을 사용하여 오퍼를 제공하는 경우 해당 순위 및 가중치는 제안 테이블에 저장되지 않습니다.

**[!UICONTROL Offer engine]** 활동은 기본적으로 이 정보를 저장합니다.

그러나 이 정보는 다음과 같이 저장할 수 있습니다.

1. 쿼리 후 게재 활동 전에 수행한 데이터 보강 활동에서 오퍼 엔진에 대한 호출을 만듭니다.
1. 활동의 기본 창에서 **[!UICONTROL Edit additional data...]**&#x200B;을(를) 선택합니다.

   ![추가 데이터 편집 링크가 강조 표시된 오퍼 제안 열을 나열하는 데이터 보강 탭](assets/ita_enrichment_rankweight_1.png)

1. 순위에는 **[!UICONTROL @rank]** 열을 추가하고 오퍼 가중치는 **[!UICONTROL @weight]**&#x200B;을(를) 추가합니다.

   ![하위 항목 추가를 사용하여 제안에 가중치 및 순위 열이 추가된 추가 열 창을 선택하십시오.](assets/ita_enrichment_rankweight_2.png)

1. 추가를 확인하고 워크플로우를 저장합니다.

게재는 오퍼의 순위 및 가중치를 자동으로 저장합니다. 이 정보는 게재의 **[!UICONTROL Offers]** 탭에 표시됩니다.
