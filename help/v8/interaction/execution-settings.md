---
product: campaign
title: 실행 설정
description: 실행 설정
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: simulating-offers
exl-id: e2dea4a0-9ed8-47b6-a16b-eeee653d2290
TQID: 'https://experienceleague.adobe.com/k2-e-laXDXtVyBJnoiyKAdNHKiS3nB-t1X1cEaqeudM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '190'
ht-degree: 3%
---
# 실행 설정{#execution-settings}

>[!BEGINSHADEBOX]

**이 페이지에서:** 우선 순위를 기준으로 활동이 적은 시간 동안 시뮬레이션을 예약하고 저널에 SQL 쿼리를 기록하여 Adobe Campaign 성능을 최적화하고 가능한 오작동을 감지하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

시뮬레이션을 만들 때 필요한 경우 실행 설정을 지정할 수 있습니다. 이러한 설정을 사용하면 우선 순위에 따라 활동이 적은 시간에 시뮬레이션을 실행하거나 로그에 SQL 쿼리를 기록할 수 있습니다. 이 단계는 선택 사항입니다.

이러한 설정은 나중에 시뮬레이션 창의 **[!UICONTROL General]** 탭에서 변경할 수 있습니다.

![실행 설정이 있는 시뮬레이션의 일반 탭: 낮은 작업 예약, SQL 로깅 및 우선 순위 목록.](assets/offer_simulation_008.png)

* **[!UICONTROL Schedule execution for a time of low activity]** : Adobe Campaign 성능을 최적화하기 위해 선택한 우선 순위(낮음, 평균 또는 높음)에 따라 시뮬레이션을 예약할 수 있습니다.
* **[!UICONTROL Priority]** : 시뮬레이션을 예약하기 위해 시뮬레이션에 적용되는 수준입니다. **[!UICONTROL Schedule execution for a time of low activity]** 옵션을 선택하면 캠페인 처리 워크플로우가 활동이 적은 시간을 선택하여 캠페인을 시작합니다.
* **[!UICONTROL Log SQL queries in the journal]** : 이 기능은 전문가 사용자에게만 제공됩니다. 이 옵션을 사용하면 SQL 쿼리를 표시하는 로그에 탭을 추가하여 시뮬레이션이 오류와 함께 완료될 경우 가능한 오작동을 감지할 수 있습니다.
