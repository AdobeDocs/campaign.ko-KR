---
title: Adobe Experience Cloud 솔루션으로 대상자 공유
description: Adobe Experience Cloud 솔루션으로 대상자를 공유하는 방법 알아보기
feature: Audiences
role: User
level: Beginner
hide: true
exl-id: c4d30771-db5e-40be-8af6-50f0fab9f9af
TQID: 'https://experienceleague.adobe.com/Q7eY7lPXlHWEcaj-Hx4Bbqj-hwzMvrlxGGYeN5AxzRE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 7061094293c7c6c0d43219463dd81edf76a9e3fb
workflow-type: tm+mt
source-wordcount: '346'
ht-degree: 40%
---
# [!DNL Adobe CX Enterprise] 솔루션과 대상 공유{#shared-audiences}


>[!CAUTION]
>
>Adobe CX Enterprise 솔루션으로 대상을 공유하려면 Adobe Identity Management System(IMS)을 구현해야 합니다. [Adobe ID 연결에 대해 자세히 알아보세요](connect.md).

Adobe Campaign을 사용하면 Adobe CX Enterprise 서비스와 대상자 및 세그먼트를 공유할 수 있습니다. 두 가지 옵션을 사용할 수 있습니다.

* **옵션 1: Adobe Experience Platform 소스 및 대상.** Adobe Experience Platform 세그먼트 데이터를 Adobe Campaign으로 보냅니다. 이 통합을 구현하려면 Real-Time Customer Data Platform(RTCDP)를 Campaign에 연결해야 합니다. [이 섹션에서 자세히 알아보기](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=ko){target="_blank"}
* **옵션 2: Adobe People 핵심 서비스 또는 Adobe Audience Manager.** **Adobe Campaign**&#x200B;을(를) **People 핵심 서비스** 또는 Adobe Audience Manager과 통합합니다. 그러면 다음을 수행할 수 있습니다:

  * 다른 [!DNL CX Enterprise] 솔루션의 공유 대상/세그먼트를 Adobe Campaign으로 가져옵니다. Adobe Campaign의 목록을 통해 대상자를 가져올 수 있습니다.
  * [!DNL CX Enterprise]개의 공유 대상 양식으로 목록을 내보냅니다. 이러한 대상은 사용하는 다른 [!DNL CX Enterprise] 솔루션에서 사용할 수 있습니다. 대상자는 워크플로에서 타겟팅한 후 전용 **[!UICONTROL Update shared audience]** 활동을 사용하여 내보낼 수 있습니다.

이 통합은 두 가지 유형의 Adobe Experience Cloud ID를 지원합니다:

* **방문자 ID**: 이 유형의 식별자는 Adobe Experience Cloud 방문자를 Adobe Campaign 수신자와 조정합니다.
* **선언 ID**: 이 유형의 식별자는 모든 유형의 데이터를 Adobe Campaign 데이터베이스의 요소와 조정합니다. Adobe Campaign에서는 사전 정의된 조정 키로 표시됩니다.

  >[!NOTE]
  >
  > 선언된 ID 데이터 소스는 People 핵심 서비스 통합에도 사용할 수 있습니다.
  >
  >사용자 핵심 서비스 통합을 사용 중이며 Audience Manager 통합을 추가하려는 경우 Adobe Audience Manager 컨텍스트에서 이 선언된 ID 데이터 소스를 사용함으로 전환할 때 수집된 모든 ID 동기화를 손실하지 않도록 Adobe Audience Manager 컨설턴트의 도움이 필요합니다.

보기:

[Adobe Audience Manager 설명서](https://experienceleague.adobe.com/docs/experience-cloud-kcs/kbarticles/KA-16471.html?lang=ko){target="_blank"}

[Adobe Experience Cloud 중앙 인터페이스 구성 요소 안내서](https://experienceleague.adobe.com/docs/core-services/interface/services/audiences/audience-library.html?lang=ko){target="_blank"}

