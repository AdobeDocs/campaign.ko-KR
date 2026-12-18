---
product: campaign
title: 게재 제어
description: 게재 제어 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 09fe638d-5e1c-49d1-9196-6300c1e56703
TQID: 'https://experienceleague.adobe.com/C-BZfQ-iFGx5GJu1iEfUci-IJa6zBHQYkQe0Rii4agw'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '215'
ht-degree: 1%
---
# 게재 제어{#delivery-control}

>[!BEGINSHADEBOX]

**이 페이지에서:** 게재를 시작할 때 이전 워크플로우 활동에서 이미 수행한 단계를 반복하지 않도록 게재를 시작, 일시 중지 또는 중지하고 아웃바운드 전환을 생성하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**게재 제어** 유형 작업을 사용하면 게재를 시작, 일시 중지 또는 중지할 수 있습니다.

전환에 지정된 게재, 명시적으로 선택한 게재 또는 스크립트로 계산된 게재가 될 수 있습니다. 자세한 내용은 [배달](delivery.md)을 참조하세요.

![게재를 사용한 게재 제어 활동 전환, 작업 시작 및 아웃바운드 전환 생성에 지정됨](assets/edit_diffusion_act.png)

**[!UICONTROL Start]**&#x200B;을(를) 선택하면 활동이 게재를 시작하는 데 필요한 모든 단계(대상 계산, 콘텐츠 준비, 게재)를 수행합니다. 이전 워크플로우 활동에서 이러한 단계 중 일부를 이미 수행한 경우에는 다시 수행되지 않습니다. 예를 들어 **[!UICONTROL Delivery]** 유형 활동([게재](delivery.md) 참조)에 의해 대상 추정이 이미 수행된 경우 **[!UICONTROL Act on the delivery]** 활동에서 나머지 단계(콘텐츠 준비 및 게재)를 시작합니다.

다음 옵션을 사용할 수 있습니다.

* **[!UICONTROL Generate an outbound transition]**

  실행 종료 시 활성화될 아웃바운드 전환을 만듭니다. 아웃바운드 게재의 타겟을 검색할지 여부를 선택할 수 있습니다.

* **[!UICONTROL Processing errors]**

  [처리 오류](monitor-workflow-execution.md#processing-errors)를 참조하세요.

## 입력 매개 변수 {#input-parameters}

* deliveryId

  선택한 작업이 **[!UICONTROL Specified in the transition]**&#x200B;인 경우 게재 식별자.
