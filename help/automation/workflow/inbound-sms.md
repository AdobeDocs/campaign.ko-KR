---
product: campaign
title: 인바운드 SMS
description: 인바운드 SMS 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2c12c45b-4429-4e60-bc96-ff70a95d4c9e
TQID: 'https://experienceleague.adobe.com/ZZcWkqyokq5qWLAHGLW7TNJimNc5a9MUEQkSr0fgKgc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '180'
ht-degree: 3%
---
# 인바운드 SMS{#inbound-sms}

>[!BEGINSHADEBOX]

**이 페이지에서:** SMS 라우팅에 사용할 외부 계정을 선택하고, 외부 계정에서 문자 메시지를 다운로드하고 처리할 수 있도록 스크립트, 일정 및 만료 탭을 설정하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

**인바운드 SMS** 활동을 통해 외부 계정에서 문자 메시지를 다운로드하고 처리할 수 있습니다.

## 속성 {#properties}

![외부 계정 필드, 처리할 필터 메시지 및 스크립트 영역을 사용하는 인바운드 SMS 활동.](assets/sms_rec_edit.png)

**인바운드 SMS** 활동의 첫 번째 탭에서는 SMS 메시지의 라우팅 매개 변수를 입력하고 각 메시지를 받을 때 실행할 스크립트를 입력할 수 있습니다. 두 번째 탭에서는 활동에 일정을 할당할 수 있고 세 번째 탭에서는 활동의 만료 조건을 정의할 수 있습니다.

1. **[!UICONTROL SMS routing]**: SMS 복구에 사용할 외부 계정을 선택하십시오. 외부 계정은 트리의 **[!UICONTROL Administration > Platform > External accounts]** 노드를 통해 구성됩니다. [자세히 알아보기](../../v8/config/external-accounts.md)
1. **[!UICONTROL Script]**
1. **[!UICONTROL Schedule]**

   ![플랜 실행이 확인된 인바운드 SMS 일정 탭과 SMS를 받는 즉시 일정 중지](assets/sms_rec_edit_2.png)

1. **[!UICONTROL Expiration]**

**[!UICONTROL Script]**, **[!UICONTROL Schedule]** 및 **[!UICONTROL Expiry]** 탭은 [인바운드 전자 메일](inbound-emails.md)에 자세히 설명되어 있습니다.
