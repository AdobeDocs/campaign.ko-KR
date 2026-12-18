---
product: campaign
title: 오퍼 엔진
description: 오퍼 엔진
feature: Workflows, Interaction
role: User, Admin
version: Campaign v8, Campaign Classic v7
exl-id: d77858e1-3cd5-4372-b1bc-ea4b518c958d
TQID: 'https://experienceleague.adobe.com/1ZdqlgFBd-cmAQ-B--443wvLhmUXZ9YD4l-A9enANhY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '213'
ht-degree: 2%
---
# 오퍼 엔진{#offer-engine}

>[!BEGINSHADEBOX]

**이 페이지에서:** 배달 전에 엔진에서 계산한 오퍼로 인바운드 모집단 데이터를 보강할 수 있도록 유지할 오퍼 공간, 연락 날짜 및 오퍼 수를 사용하여 오퍼 엔진에 대한 호출을 정의하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL Offer engine]** 활동을 사용하면 게재 전에 오퍼 엔진에 대한 호출을 정의할 수 있습니다.

이 활동은 게재 전에 엔진에서 계산한 오퍼로 인바운드 모집단 데이터를 보강하여 엔진 호출을 사용한 보강 활동과 동일한 원리로 작동합니다.

![쿼리와 DM 게재 사이에 오퍼 엔진 활동이 있는 워크플로 다이어그램입니다.](assets/int_offerengine_activity2.png)

쿼리를 구성한 후([섹션](query.md) 참조):

1. **[!UICONTROL Offer engine]** 활동을 추가하고 엽니다.
1. 사용 가능한 다양한 필드를 완료하여 오퍼 엔진 매개 변수(오퍼 공간, 카테고리 또는 테마, 연락 날짜, 유지할 오퍼 수)에 대한 호출을 지정합니다. 엔진은 이러한 매개 변수에 따라 추가할 오퍼를 자동으로 계산합니다.

   >[!CAUTION]
   >
   >이 활동을 사용하는 경우 게재에 사용된 오퍼 제안만 저장됩니다.

   ![오퍼 공간, 오퍼 범주, 테마, 계산할 제안 수 및 연락 날짜가 포함된 오퍼 엔진 활동.](assets/int_offerengine_activity1.png)

1. 그런 다음 선택한 채널에 해당하는 게재 활동을 구성합니다. [크로스 채널 게재](cross-channel-deliveries.md)를 참조하세요.
