---
product: campaign
title: 필터링 규칙 구성
description: 필터링 규칙을 구성하는 방법 알아보기
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 17507cdf-211f-4fa2-abb9-33d4f6dc47bb
TQID: 'https://experienceleague.adobe.com/4dOJKJq9bGT93592ugAfrbQU27OBBpUp25QRpzDqtW0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aac46a68179f8261bd6a985beee8eb9853e5ebca
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 0%
---
# 필터링 규칙{#filtering-rules}

>[!BEGINSHADEBOX]

**이 페이지에서:** 쿼리에 정의된 기준을 기반으로 메시지를 제외하는 필터링 규칙을 만들고, 연결된 게재 또는 게재 개요에 따라 조건을 지정하고, 필터링 유형화를 사용하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

쿼리에 정의된 기준을 기반으로 제외할 메시지를 선택하려면 필터링 규칙을 사용합니다. 이러한 규칙은 타겟팅 차원에 연결됩니다.

필터링 규칙은 다른 유형의 규칙(제어, 압력 등)에 연결할 수 있습니다. 유형화에서 또는 전용 **필터링** 유형화로 그룹화되었습니다. [자세히 알아보기](#create-and-use-a-filtering-typology).

## 필터링 규칙 만들기 {#create-a-filtering-rule}

예를 들어 뉴스레터 구독자를 필터링하여 미성년자인 수신자에게 커뮤니케이션이 전송되지 않도록 할 수 있습니다.

이 필터를 정의하려면 다음 단계를 적용합니다.

1. Campaign 노출자의 **[!UICONTROL Administration > Campaign management > Typology management > Typology rules]** 폴더를 찾은 다음 **새로 만들기** 아이콘을 클릭하여 유형화 규칙을 만듭니다.
1. 모든 채널에 적용할 수 있는 **[!UICONTROL Filtering]** 유형화 규칙을 만듭니다.

   ![규칙 유형으로 필터링을 사용하고 채널 목록에서 모든 채널 옵션을 선택한 새 유형화 규칙입니다.](assets/campaign_opt_create_filter_01.png)

1. **필터** 탭에서 기본 타겟팅 차원을 **구독**(**nms:subscription**)으로 변경합니다.

   ![구독(nms) 스키마가 타겟팅 차원으로 선택된 필터 탭.](assets/campaign_opt_create_filter_02.png)

1. **[!UICONTROL Edit the query from the targeting dimension...]** 링크를 사용하여 필터를 만듭니다.

   ![필터링 쿼리 편집 대화 상자, 대상 유형 단계(필터링 조건 선택)](assets/campaign_opt_create_filter_03.png)

1. 수신자 날짜를 필터링하고 필터링 조건을 저장합니다.

   ![Age(받는 사람/@age) 조건이 18세 이상인 필터링 쿼리 편집 대화 상자.](assets/campaign_opt_create_filter_03b.png)

1. **유형화** 탭에서 이 규칙을 캠페인 유형화에 연결하고 저장합니다.

   ![유형화 추가 대화 상자 및 뉴스레터 유형화가 선택된 필터링 규칙의 유형화 탭](assets/campaign_opt_create_filter_04.png)

게재에서 이 규칙을 사용하면 미성년자 구독자는 자동으로 제외됩니다. 특정 메시지는 규칙이 적용되는 시기를 나타냅니다.

![주소 제외 및 도메인 제외 규칙을 적용하는 줄에 화살표가 있는 게재 분석 로그입니다.](assets/campaign_opt_create_filter_05.png)

## 필터링 규칙 조건 {#condition-a-filtering-rule}

연결된 게재 또는 게재 개요를 기반으로 필터링 규칙의 적용 필드를 제한할 수 있습니다.

이렇게 하려면 유형화 규칙의 **[!UICONTROL General]** 탭으로 이동하여 적용할 제한 유형을 선택하고 필터를 만듭니다.
<!--
![](assets/campaign_opt_create_filter_06.png)
-->


이 경우 규칙이 모든 게재에 연결되어 있더라도 정의된 필터의 기준과 일치하는 게재에만 적용됩니다.

>[!NOTE]
>
>**[!UICONTROL Delivery outline]** 활동에서 워크플로우에 유형화 및 필터링 규칙을 사용할 수 있습니다. [자세히 알아보기](../workflow/delivery-outline.md).

## 필터링 유형화 만들기 및 사용 {#create-and-use-a-filtering-typology}

**[!UICONTROL Filtering]** 유형화를 만들 수 있습니다. 유형화에는 필터링 규칙만 포함됩니다.

![유형 목록이 필터링으로 설정된 유형화와 적용할 필터링 규칙이 나열된 규칙 탭](assets/campaign_opt_create_typo_filtering.png)

이러한 특정 유형화는 대상이 선택될 때 게재에 연결할 수 있습니다. 게재 마법사에서 **[!UICONTROL To]** 링크를 클릭한 다음 **[!UICONTROL Exclusions]** 탭을 클릭합니다.

![필터링 규칙 아래의 필터링 규칙 추가 링크가 있는 대상 선택 대화 상자, 제외 탭](assets/campaign_opt_apply_typo_filtering.png)

그런 다음 게재에 적용할 필터링 유형화를 선택합니다. 이렇게 하려면 **[!UICONTROL Add]** 단추를 클릭하고 적용할 유형화를 선택하십시오.

유형화로 그룹화하지 않고 이 탭을 통해 필터링 규칙을 직접 연결할 수도 있습니다. 이렇게 하려면 창의 아래 섹션을 사용합니다.

![필터링 유형화와 두 개의 추가 단추를 통해 추가된 필터링 규칙이 있는 제외 탭](assets/campaign_opt_select_typo_filtering.png)

>[!NOTE]
>
>선택 창에서는 유형화와 필터링 규칙만 사용할 수 있습니다.
>
>이러한 구성은 템플릿을 사용하여 만든 모든 새 게재에 자동으로 적용되도록 게재 템플릿에서 정의할 수 있습니다.
>

## 기본 게재 가능성 제외 규칙 {#default-deliverability-exclusion-rules}

기본적으로 두 가지 필터링 규칙을 사용할 수 있습니다. **[!UICONTROL Exclude addresses]**( **[!UICONTROL addressExclusions]** ) 및 **[!UICONTROL Exclude domains]**( **[!UICONTROL domainExclusions]** ). 전자 메일 분석 중에 이러한 규칙은 수신자 전자 메일 주소를 게재 가능성 인스턴스에서 관리되는 암호화된 전역 제외 목록에 포함된 금지된 주소 또는 도메인 이름과 비교합니다. 일치하는 항목이 있으면 메시지가 해당 수신자에게 전송되지 않습니다.

이는 악성 활동, 특히 Spamtrap 사용으로 인해 차단 목록에 추가하다에 추가되는 것을 피하기 위한 것입니다. 예를 들어 웹 양식 중 하나를 통해 구독하는 데 Spamtrap을 사용하는 경우 확인 이메일이 해당 Spamtrap으로 자동 전송되며, 이렇게 되면 주소가 자동으로 차단 목록에 추가하다에 추가됩니다.

>[!NOTE]
>
>전역 제외 목록에 포함된 주소 및 도메인 이름은 숨겨집니다. 제외된 수신자 수만 게재 분석 로그에 표시됩니다.
