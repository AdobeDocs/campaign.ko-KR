---
product: campaign
title: 집계 업데이트
description: 업데이트 집계 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows
role: Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 9a213522-bacf-44f9-98a6-caaaf037a0f9
TQID: 'https://experienceleague.adobe.com/k0rl6aa1U0pK2z1dP7aGkDYk15ML3o8I0y-VwspH4mw'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '178'
ht-degree: 2%
---
# 집계 업데이트{#update-aggregate}

>[!BEGINSHADEBOX]

**이 페이지에서:** 업데이트할 큐브와 합계를 선택하고, 전체 또는 부분 업데이트를 구성하고, 계산 업데이트 빈도를 설정할 수 있도록 스케줄러 활동을 추가하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

보고용으로 [큐브](../../v8/reporting/gs-cubes.md)에 정의된 집계는 특정 활동으로 업데이트할 수 있습니다. 합계를 구성할 때 **[!UICONTROL Workflow]** 탭을 사용할 수 있습니다.

[큐브의 집계](../../v8/reporting/customize-cubes.md#calculate-and-use-aggregates)에서 큐브 및 집계에 대해 자세히 알아보세요.

집계를 업데이트하려면 **[!UICONTROL Update aggregate]** 활동을 편집하고 업데이트할 큐브와 집계를 선택하십시오.

**전체 업데이트** 또는 **부분 업데이트**&#x200B;를 구성할 수 있습니다.

![큐브 및 집계 필드와 전체 업데이트 또는 부분 업데이트 옵션으로 집계 활동을 업데이트합니다.](assets/update-aggregate-details.png)

기본적으로 각 계산 중에 전체 업데이트가 실행됩니다. 부분 업데이트를 활성화하려면 옵션을 선택하고 업데이트 조건을 정의합니다.

![현재 날짜에서 1개월을 뺀 이후의 만든 날짜에 필터를 사용하여 업데이트 조건 창을 편집하는 중입니다.](assets/update-aggregate-partial.png)

계산 업데이트 빈도를 설정하려면 **[!UICONTROL Scheduler]** 활동을 추가하는 것이 좋습니다.
