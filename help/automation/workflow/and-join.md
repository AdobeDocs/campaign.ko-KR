---
product: campaign
title: AND-결합
description: AND-결합
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: c70a106d-3518-4eac-9944-6f7c93d85bac
TQID: 'https://experienceleague.adobe.com/1ChXl3Rlm93ftFFaD7Z-PcoO7CwUcxRHm2JdCFzIOZs'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '250'
ht-degree: 14%
---
# AND-결합{#and-join}

>[!BEGINSHADEBOX]

**이 페이지에서:** 워크플로우를 계속하기 전에 특정 활동이 완료되었음을 확인할 수 있도록 모든 인바운드 전환이 활성화될 때 AND-join이 아웃바운드 전환을 트리거하는 방법과 기본 집합을 선택하는 방법을 이해합니다.

>[!ENDSHADEBOX]

가입은 모든 인바운드 전환이 활성화된 경우, 즉 모든 이전 활동이 완료된 경우에만 아웃바운드 전환을 트리거합니다. 이렇게 하면 워크플로를 계속 실행하기 전에 특정 활동이 완료되었는지 확인할 수 있습니다.

예를 들어 콘텐츠 작성 및 게재 전송 자동화 컨텍스트에서 AND-join 활동을 사용하여 타겟 쿼리 및 콘텐츠 업데이트 단계가 완료된 후에만 게재가 시작되도록 할 수 있습니다. 전용 사용 사례는에서 사용할 수 있습니다.

![포크가 쿼리 및 콘텐츠 관리를 게재 전에 AND-join으로 동시에 실행하는 워크플로우입니다.](assets/and-join-usage.png)

>[!NOTE]
>
>다른 타겟팅 차원으로 구성된 인바운드 전환은 **[!UICONTROL AND-join]** 활동을 사용하여 함께 결합할 수 없습니다.

활동의 아웃바운드 전송 모집단은 활동의 인바운드 전환 중에서 기본 세트를 선택하여 결정됩니다.

아웃바운드 전환에는 인바운드 전환 모집단 중 하나만 포함될 수 있습니다. 활동이 구성되지 않은 경우 아웃바운드 전환은 인바운드 모집단 중 하나를 임의로 선택합니다.

>[!CAUTION]
>
>**AND-join** 형식 활동의 경우 이벤트 변수가 병합되지만 동일한 변수가 두 번 정의되어 있으면 충돌이 발생하고 값이 확인되지 않습니다. 자세한 내용은 [이벤트 변수](javascript-scripts-and-templates.md#event-variables)를 참조하세요.
