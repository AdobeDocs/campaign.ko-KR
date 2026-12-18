---
product: campaign
title: 크로스 채널 게재
description: 크로스 채널 게재에 대해 자세히 알아보기
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fedcffcd-cf9b-4c3d-bd25-cb87dda30192
TQID: 'https://experienceleague.adobe.com/hD15kwTxO1uHeIQjrozZmONmVWI5ZrMn40ORMwrGbf8'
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
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 2%
---
# 크로스 채널 게재{#cross-channel-deliveries}

>[!BEGINSHADEBOX]

**이 페이지에서:** 수신자가 한 번에 너무 많은 게재를 받지 않도록 쿼리 활동을 사용하여 수신자를 타겟팅하고, 분할 활동으로 나누고, 대기 활동을 사용하여 게재를 선택하는 캠페인 워크플로우를 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

크로스 채널 게재는 [캠페인 워크플로우](campaign-workflows.md) 활동의 **[!UICONTROL Deliveries]** 탭에서 사용할 수 있습니다.

게재의 기반이 되는 템플릿을 선택하고 콘텐츠를 정의합니다.

다른 타겟팅 활동을 사용하여 워크플로우의 업스트림 게재를 위한 타겟을 지정할 수 있습니다.

아래 예에서는 푸시 알림 구독자를 위해 이메일 또는 SMS를 보낸 다음 1주일 후에 푸시 알림을 전송하는 워크플로우를 만드는 방법을 알아봅니다. 방법은 다음과 같습니다.

1. 캠페인을 만듭니다.
1. 캠페인의 **[!UICONTROL Targeting and workflows]** 탭에서 **[!UICONTROL Query]** 활동을 추가합니다.
1. 쿼리 구성: 푸시 알림을 구독하는 수신자를 대상 차원으로 선택합니다.

   >[!NOTE]
   >
   >푸시 알림의 경우 **구독자 애플리케이션** 대상 차원을 사용하십시오.

   ![필터링할 문서로 선택한 구독자 응용 프로그램 스키마를 사용하여 활동을 쿼리합니다.](assets/cross_channel_delivery_1.png)

1. 쿼리에 필터 조건을 추가합니다. 이 경우 휴대폰 번호 또는 이메일 주소가 있는 수신자를 선택합니다.

   ![모바일의 쿼리 필터가 비어 있지 않고 전자 메일의 Or 조건이 비어 있지 않습니다.](assets/cross_channel_delivery_2.png)

1. 워크플로우에 **[!UICONTROL Split]** 활동을 추가하여 휴대폰 번호가 있는 수신자와 이메일 주소가 있는 수신자를 나눕니다.
1. **[!UICONTROL Delivery]** 탭에서 각 대상에 대한 게재를 선택합니다.

   워크플로우에서 게재 활동을 두 번 클릭하여 클래식 게재 마법사와 동일한 방식으로 게재를 만듭니다.

   ![모바일 게재와 이메일 게재로 이어지는 쿼리와 분할이 있는 캠페인 워크플로우입니다.](assets/cross_channel_delivery_3.png)

1. 받는 사람이 한 번에 너무 많은 게재를 받지 않도록 **[!UICONTROL Wait]** 활동을 추가하고 구성하십시오.
1. **[!UICONTROL Split]** 활동을 추가하여 iOS 또는 Android 모바일 애플리케이션의 구독자를 나눕니다.

   각 운영 체제에 대한 서비스를 선택합니다.

   ![타깃팅 차원으로 구독자 응용 프로그램을 사용하고 Android 모바일 앱 구독자를 선택한 쿼리 대화 상자.](assets/cross_channel_delivery_4.png)

1. 각 운영 체제에 대한 모바일 애플리케이션 제공을 선택하고 구성합니다.

   ![대기 활동에 참여하는 전자 메일 및 SMS 게재를 포함하는 워크플로우와 iOS 푸시 및 Android 게재로 분할합니다.](assets/cross_channel_delivery_5.png)
