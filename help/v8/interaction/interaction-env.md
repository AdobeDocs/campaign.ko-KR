---
title: Campaign 상호 작용 환경 작업
description: Campaign 상호 작용을 위한 환경을 만드는 방법 알아보기
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 31f38870-1781-4185-9022-d4fd6a31c94a
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/SQgbIgxLE5Ef10i6wI07XBeEgBsTpxpMrFIMjgv5Lwo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '516'
ht-degree: 1%
---
# 환경 작업{#work-with-environments}

>[!BEGINSHADEBOX]

**이 페이지에서:** 디자인 및 라이브 환경의 작동 방식과 익명의 상호 작용을 위한 환경을 만들어 연락처의 식별 여부에 따라 연락처에서 다양한 오퍼를 사용할 수 있도록 하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

## 라이브 및 디자인 환경{#live-design-environments}

상호 작용은 두 가지 유형의 오퍼 환경에서 작동합니다.

* 편집 중이며 변경할 수 있는 오퍼가 포함된 **[!UICONTROL Design]** 오퍼 환경입니다. 이러한 오퍼는 승인 주기를 거치지 않았으므로 연락처에 전달되지 않습니다.
* **[!UICONTROL Live]**&#x200B;개의 오퍼 환경에 승인된 오퍼가 연락처에 표시될 때 포함됩니다. 이 환경의 오퍼는 읽기 전용입니다.

![디자인 및 라이브 오퍼 환경이 있으며 각각 오퍼 공간과 관리 폴더가 있는 탐색기 트리](assets/offer_environments_overview_001.png)

각 **[!UICONTROL Design]** 환경은 **[!UICONTROL Live]** 환경에 연결되어 있습니다. 오퍼가 완료되면 해당 콘텐츠 및 자격 규칙이 승인 주기에 영향을 받습니다. 이 주기가 완료되면 관련 오퍼가 **[!UICONTROL Live]** 환경에 자동으로 배포됩니다. 지금부터는 배달이 가능할 겁니다.

기본적으로 Campaign에는 **[!UICONTROL Design]** 환경 및 **[!UICONTROL Live]** 환경이 연결되어 있습니다. 두 환경 모두 [기본 제공 받는 사람 테이블](../dev/datamodel.md#ootb-profiles)을(를) 대상으로 하도록 미리 구성되어 있습니다.

>[!NOTE]
>
>수신자 테이블을 타겟팅하려면 타겟 매핑 도우미를 사용하여 환경을 만들어야 합니다. [자세히 알아보기](#creating-an-offer-environment).

![디자인 유형 및 연결된 라이브 환경 필드가 강조 표시된 디자인 환경 일반 탭.](assets/offer_environments_overview_002.png)

게재 관리자는 **[!UICONTROL Live]** 환경만 보고 오퍼를 활용하여 게재할 수 있습니다. 오퍼 관리자는 **[!UICONTROL Design]** 환경을 보고 사용할 수 있으며 **[!UICONTROL Live]** 환경을 볼 수 있습니다. [자세히 알아보기](interaction-operators.md)

## 익명 상호 작용을 위한 환경 만들기{#create-an-offer-environment}

기본적으로 Campaign에는 수신자 테이블(식별된 오퍼)을 타겟팅하기 위한 기본 제공 환경이 제공됩니다. 인바운드 상호 작용을 위해 웹 사이트를 방문하는 익명 프로필과 같은 다른 테이블을 타겟팅하려면 구성을 업데이트해야 합니다.

아래의 단계를 수행하십시오.

1. **[!UICONTROL Administration]** > **[!UICONTROL Campaign management]** > **[!UICONTROL Target mappings]**(으)로 이동한 다음 사용할 대상 매핑을 마우스 오른쪽 단추로 클릭하고 **[!UICONTROL Actions]** > **[!UICONTROL Modify the options of the targeting dimension]**&#x200B;을(를) 선택합니다.

   ![작업 메뉴가 있는 대상 매핑 목록 및 선택한 대상 차원의 옵션을 수정합니다.](assets/offer_env_anonymous_001.png)

1. **[!UICONTROL Next]**&#x200B;을(를) 클릭하고 **[!UICONTROL Generate a storage schema for propositions]** 옵션을 선택한 다음 **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

   ![선택한 제안에 대한 저장소 스키마 생성과 함께 마법사의 확장 단계입니다.](assets/offer_env_anonymous_002.png)

   >[!NOTE]
   >
   >옵션이 이미 선택되어 있다면 선택을 취소한 다음 다시 선택합니다.

1. Adobe Campaign은 이전에 활성화된 대상 매핑의 타깃팅 정보를 사용하여 **[!UICONTROL Design]**&#x200B;과(와) **[!UICONTROL Live]**&#x200B;의 두 가지 환경을 만듭니다. 환경은 타겟팅 정보로 사전 구성되어 있습니다.

**[!UICONTROL Visitor]** 매핑을 활성화한 경우 환경의 **[!UICONTROL General]** 탭에서 **[!UICONTROL Environment dedicated to incoming anonymous interactions]** 상자를 자동으로 선택합니다.

이 옵션을 사용하면 특히 환경 오퍼 공간을 구성할 때 익명 상호 작용 특정 함수를 활성화할 수 있습니다. &quot;식별된&quot; 환경에서 &quot;익명&quot; 환경으로 전환할 수 있는 옵션을 구성할 수도 있습니다.

예를 들어 수신자 환경 오퍼 공간(확인된 연락처)을 방문자 환경(미확인된 연락처)과 일치하는 오퍼 공간과 연결할 수 있습니다. 이러한 방식으로, 이 연락처가 식별되는지 여부에 따라 연락처가 다른 오퍼를 사용할 수 있게 됩니다. 자세한 내용은 [오퍼 공간 만들기](interaction-offer-spaces.md)를 참조하세요.

![방문자는 들어오는 익명 상호 작용 전용 옵션을 선택하여 라이브 환경을 디자인합니다.](assets/offer_env_anonymous_003.png)

>[!NOTE]
>
>인바운드 채널에 대한 익명 상호 작용에 대한 자세한 내용은 [익명 상호 작용](anonymous-interactions.md)을 참조하세요.
