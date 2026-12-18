---
title: 캠페인 상호 작용 오퍼
description: 오퍼를 만드는 방법 알아보기
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 4dc2008d-681c-4a79-8fc8-c270c9224ab9
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RcdMeKFZIeitseKyZb72sz6O1y7lhtwajxwAr5V9vLo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1151'
ht-degree: 2%
---
# 오퍼 만들기

>[!BEGINSHADEBOX]

**이 페이지에서:** 오퍼를 만들고, 자격 기간 및 필터를 설정하고, 가중치를 할당하여 엔진에서 여러 오퍼 간에 결정하고, 콘텐츠를 정의하고, 미리 보는 방법을 알아봅니다.

>[!ENDSHADEBOX]

오퍼를 만들려면 아래 단계를 수행하십시오.

1. **[!UICONTROL Campaigns]** 탭으로 이동하여 **[!UICONTROL Offers]** 링크를 클릭합니다.

1. **[!UICONTROL Create]** 버튼을 클릭합니다.

1. 레이블을 변경하고 오퍼가 속해야 하는 범주를 선택합니다.

1. 오퍼를 만들려면 **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

   오퍼는 플랫폼에서 사용할 수 있으며 해당 콘텐츠를 구성할 수 있습니다.

## 자격 설정

이제 **[!UICONTROL Eligibility]** 탭을 사용하여 다음을 정의할 수 있습니다.

* 오퍼의 자격 기간. [자세히 알아보기](#eligibility-period)
* 오퍼 대상 모집단을 필터링합니다. [자세히 알아보기](#filters-on-the-target)
* 오퍼 가중치. [자세히 알아보기](#offer-weight)

### 오퍼 자격 기간{#eligibility-period}

오퍼의 **[!UICONTROL Eligibility]** 탭에서 오퍼의 자격 기간을 정의합니다. 드롭다운 목록을 사용하여 달력에서 시작 날짜와 종료 날짜를 선택합니다.

![오퍼 자격 기간에 대한 시작 및 종료 날짜 드롭다운 달력이 있는 자격 탭](assets/offer_eligibility_create_002.png)

이 기간이 지나면 오퍼가 선택되지 않습니다. 오퍼 범주에 대한 자격 날짜를 구성한 경우 가장 제한적인 기간이 적용됩니다.

### 대상에 필터 추가 {#filters-on-the-target}

오퍼의 **[!UICONTROL Eligibility]** 탭에서 필터를 오퍼 대상에 적용합니다.

이렇게 하려면 **[!UICONTROL Edit query]** 링크를 클릭하고 적용할 필터를 선택합니다.

![자격 탭의 쿼리 편집 링크에서 열려 있는 타깃팅 필터링 조건 선택 마법사입니다.](assets/offer_eligibility_create_003.png)

미리 정의된 필터가 이미 만들어진 경우 사용자 필터 목록에서 해당 필터를 선택할 수 있습니다. [자세히 알아보기](interaction-predefined-filters.md)

![선택한 필터가 적용된 타겟팅 마법사의 사용자 필터 목록과 일치하는 수신자의 미리 보기를 표시합니다.](assets/offer_eligibility_create_004.png)

### 오퍼 가중치 설정 {#offer-weight}

엔진이 대상이 적합한 여러 오퍼 중에서 결정할 수 있도록 하려면 오퍼에 하나 이상의 가중치를 할당해야 합니다. 필요한 경우 대상에 필터를 적용하거나 가중치가 적용될 오퍼 공간을 제한할 수도 있습니다. 가중치가 더 낮은 오퍼보다 가중치가 더 큰 오퍼가 선호될 것입니다.

동일한 오퍼에 대해 여러 개의 가중치를 구성할 수 있습니다. 예를 들어 하위 기간, 특정 타겟 또는 오퍼 공간을 구분할 수 있습니다.

예를 들어, 오퍼는 18~25세의 연락처에 대해 A의 가중치를 가질 수 있고, 해당 범위 이상의 연락처에 대해 B의 가중치를 가질 수 있다. 여름 내내 오퍼를 받을 수 있다면 7월에 A의 가중치를, 8월에 B의 가중치를 가질 수도 있다.

>[!NOTE]
>
>할당된 가중치는 오퍼가 속한 카테고리의 매개 변수에 따라 일시적으로 수정할 수 있습니다. [자세히 알아보기](interaction-offer-catalog.md#creating-offer-categories)

오퍼에 가중치를 만들려면 다음 단계를 적용합니다.

1. 오퍼의 **[!UICONTROL Eligibility]** 탭에서 **[!UICONTROL Add]**&#x200B;을(를) 클릭합니다.

   ![자격 탭과 [추가] 단추를 사용하여 [가중치] 대화 상자를 열어 오퍼 가중치를 만듭니다.](assets/offer_weight_create_001.png)

1. 레이블을 변경하고 가중치를 할당합니다. 기본값은 1입니다.

   ![레이블 필드와 중재 섹션의 가중치 값이 있는 가중치 대화 상자.](assets/offer_weight_create_006.png)

   >[!CAUTION]
   >
   >가중치를 입력하지 않으면(0) 타겟은 오퍼에 적합한 것으로 간주되지 않습니다.

1. 주어진 기간에 가중치를 적용하려면 자격 일자를 정의합니다.

   ![자격 날짜 섹션에서 시작 날짜 및 종료 날짜가 설정된 가중치 대화 상자.](assets/offer_weight_create_002.png)

1. 필요한 경우 가중치를 특정 오퍼 공간으로 제한합니다.

   ![가중치를 제한할 수 있는 공간을 나열하는 오퍼 공간 드롭다운이 있는 가중치 대화 상자.](assets/offer_weight_create_003.png)

1. 대상에 필터를 적용합니다.

   ![강조 표시된 대상에 있는 필터의 쿼리 편집 링크가 있는 가중치 대화 상자.](assets/offer_weight_create_004.png)

1. **[!UICONTROL OK]**&#x200B;을(를) 클릭하여 가중치를 저장합니다.

   ![날짜 및 필터를 포함하여 새 Premium 가중치를 나열하는 자격 조건 탭 가중치 테이블입니다.](assets/offer_weight_create_005.png)

   >[!NOTE]
   >
   >타겟이 선택한 오퍼에 대해 여러 가중치에 적격인 경우, 엔진은 최상의(가장 높은) 가중치를 유지합니다. 오퍼 엔진을 호출할 때 오퍼는 연락처당 최대 한 번만 선택됩니다.

### 오퍼 자격 규칙 요약 {#a-summary-of-offer-eligibility-rules}

구성이 완료되면 자격 규칙에 대한 요약을 오퍼 대시보드에서 사용할 수 있습니다.

보려면 **[!UICONTROL Schedule and eligibility rules]** 링크를 클릭하십시오.

![일정 및 자격 규칙 링크가 강조 표시된 오퍼 대시보드입니다.](assets/offer_eligibility_create_005.png)

## 오퍼 콘텐츠 만들기 {#creating-the-offer-content}

**[!UICONTROL Content]** 탭을 사용하여 오퍼 콘텐츠를 정의합니다.

제목, 대상 URL, 이미지 URL 필드 및 HTML 콘텐츠 편집기가 있는 오퍼의 ![콘텐츠 탭.](assets/offer_content_create_001.png)

1. 오퍼 컨텐츠의 다양한 매개 변수를 정의합니다.

   * **[!UICONTROL Title]**: 오퍼에 표시할 제목을 지정합니다. 경고: 이는 **[!UICONTROL General]** 탭에 정의된 오퍼의 레이블을 참조하지 않습니다.
   * **[!UICONTROL Destination URL]**: 오퍼의 URL을 지정하십시오. &quot;http://&quot; 또는 &quot;https://&quot;로 시작해야 합니다.
   * **[!UICONTROL Image URL]**: 오퍼 이미지에 대한 URL 또는 액세스 경로를 지정하십시오.
   * **[!UICONTROL HTML content]** / **[!UICONTROL Text content]**: 원하는 탭에 오퍼의 본문을 입력합니다. 추적을 생성하려면 **[!UICONTROL HTML content]**&#x200B;을(를) `<div>` 형식 요소로 묶을 수 있는 HTML 요소로 구성해야 합니다. 예를 들어 HTML 페이지에서 `<table>` 요소의 결과는 다음과 같습니다.

   ```xml
      <div> 
       <table>
        <tr>
         <th>Month</th>
         <th>Savings</th>   
        </tr>   
        <tr>    
         <td>January</td>
         <td>$100</td>   
        </tr> 
       </table> 
      </div>
   ```

   제안이 수락될 때 [오퍼 상태에서 수락 URL을 정의하는 방법](interaction-offer-spaces.md#configuring-the-status-when-the-proposition-is-accepted)을 알아보세요.

   ![제목, 대상 URL, 이미지 URL과 콘텐츠 정의 링크로 채워진 콘텐츠 탭.](assets/offer_content_create_002.png)

   오퍼 공간을 구성하는 동안 정의된 필수 필드를 찾으려면 **[!UICONTROL Content definitions]** 링크를 클릭하여 목록을 표시합니다. [자세히 알아보기](interaction-offer-spaces.md)

   ![각 오퍼 공간에 대한 콘텐츠 정의 대화 상자에 필수 콘텐츠 필드가 나열됩니다.](assets/offer_content_create_003.png)

   이 예에서 오퍼는 제목, 이미지, HTML 컨텐츠 및 대상 URL을 포함해야 합니다.

## 오퍼 미리 보기 {#previewing-the-offer}

오퍼 콘텐츠가 구성되면 수신자에게 표시되는 오퍼를 미리 볼 수 있습니다.

방법은 다음과 같습니다.

1. **[!UICONTROL Preview]** 탭을 클릭합니다.

   ![오퍼의 미리 보기 탭에서 각 오퍼 공간에 대해 미리 볼 표시를 나열합니다.](assets/offer_preview_create_001.png)

1. 보려는 오퍼의 표현을 선택합니다.

   ![렌더링된 오퍼 콘텐츠를 표시하도록 확장된 전자 메일/클라이언트 표시를 사용하는 미리 보기 탭.](assets/offer_preview_create_002.png)

1. 오퍼 콘텐츠를 개인화한 경우 오퍼 타겟을 선택하여 개인화를 확인하십시오.

<!--
## Create a hypothesis on an offer {#creating-a-hypothesis-on-an-offer}

You can create hypotheses on your offer propositions. This lets you determine the impact of your offers on purchases carried out for the product concerned.

>[!NOTE]
>
>These hypotheses are carried out via Response Manager. Please check your license agreement.

Hypotheses carried out on an offer proposition are referenced in their **[!UICONTROL Measure]** tab.

Creating hypotheses is detailed in [this page](../../automation/response/about-response-manager.md).
-->

## 오퍼 승인 및 활성화{#approve-offers}

이제 **Live** 환경에서 사용할 수 있도록 오퍼를 승인하고 활성화할 수 있습니다.

자세한 내용은 [오퍼 콘텐츠 승인](approving-and-activating-an-offer.md#approving-offer-content)을 참조하세요.

## 오퍼 프레젠테이션 관리{#offer-presentation}

Campaign을 사용하면 프레젠테이션 규칙을 사용하여 오퍼 제안의 흐름을 제어할 수 있습니다. Campaign Interaction에 해당하는 이러한 규칙은 **유형화 규칙**&#x200B;입니다. 수신자에게 이미 제안된 이력을 기반으로 오퍼를 제외할 수 있습니다. 환경에서 참조됩니다.

자세한 내용은 [오퍼 프레젠테이션 관리](managing-offer-presentation.md)를 참조하세요.

## 오퍼 시뮬레이션

**시뮬레이션** 모듈을 사용하면 제안을 수신자에게 보내기 전에 카테고리 또는 환경에 속한 오퍼의 배포를 테스트할 수 있습니다.

시뮬레이션은 오퍼에 이전에 적용된 컨텍스트 및 자격 규칙과 해당 프레젠테이션 규칙을 고려합니다. 시뮬레이션은 타겟팅된 수신자에게 영향을 주지 않으므로 실제로 오퍼를 사용하지 않거나 대상을 초과/요청하지 않고 오퍼 제안의 다양한 버전을 테스트하고 세분화할 수 있습니다.

오퍼 시뮬레이션에 대한 자세한 정보는 [오퍼 시뮬레이션 정보](about-offers-simulation.md)를 참조하세요.
