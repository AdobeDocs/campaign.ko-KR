---
product: campaign
title: 최종 게재 정의
description: 전용 사용 사례를 통해 A/B 테스트를 수행하는 방법에 대해 알아봅니다
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: bc23a444-a872-48fb-8bba-64b301541089
TQID: 'https://experienceleague.adobe.com/P0oI4PhLZB-iBFDrEJ2Qy7eIOPYWSWYu5s6j3yCN6j0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '144'
ht-degree: 4%
---
# AB 테스트: 최종 게재 정의 {#step-6--defining-the-final-delivery}

>[!BEGINSHADEBOX]

**이 페이지에서:** JavaScript 코드 활동을 나머지 배달 활동에 연결하고 준비된 배달을 승인하고 전송을 시작할 수 있도록 워크플로를 완료하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

A/B 테스트 승자를 선택하는 스크립트가 만들어지면 최종 게재의 매개 변수를 정의할 수 있습니다.

1. **[!UICONTROL JavaScript code]** 활동을 나머지 **[!UICONTROL Delivery]** 활동에 연결합니다.
1. **[!UICONTROL Delivery]** 활동을 엽니다.
1. 이 활동으로 워크플로우를 완료하려면 **[!UICONTROL Generate an outbound transition]** 옵션을 선택 취소하십시오.
1. 다른 옵션은 기본값으로 둡니다.

   ![](assets/ab_test_final_delivery.png)

**[!UICONTROL Javascript Code]** 활동을 통해 정의된 전환에 지정된 게재를 준비하면 다음 단계에 설명된 대로 이를 승인하고 전송을 시작할 수 있습니다.

이제 워크플로우를 시작할 수 있습니다. [자세히 알아보기](a-b-testing-uc-start-workflow.md).
