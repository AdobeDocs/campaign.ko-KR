---
product: campaign
title: 시작 및 종료
description: 워크플로우 시작 및 종료 활동에 대해 자세히 알아보기
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 1de622bc-967b-403b-86e0-2ad32cb432e3
TQID: 'https://experienceleague.adobe.com/Y6nuELN3qjtuXhruC9MgmyqxzptNTJgfZ0XLGleQ3A4'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '208'
ht-degree: 2%
---
# 시작 및 종료{#start-and-end}

>[!BEGINSHADEBOX]

**이 페이지에서:** 워크플로우의 시작 및 끝을 시작 및 종료 활동으로 표시하고 진행 중인 작업을 중단하며 불필요한 로드를 방지하기 위해 마지막 전환을 사용하지 않도록 설정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL Start]** 및 **[!UICONTROL End]** 활동을 사용하면 워크플로우의 시작과 끝을 그래픽으로 표시할 수 있습니다. 이러한 활동은 기능에 영향을 주지 않으므로 선택 사항입니다.

* **[!UICONTROL Start]**

  워크플로우 실행은 인바운드 전환 및 시작 유형 활동 없이 활동으로 시작합니다.

  ![시작 활동, 게재, 승인, 게재 제어 및 두 개의 종료 활동이 있는 워크플로(승인 결과당 하나)](assets/s_user_segmentation_start_stop.png)

* **[!UICONTROL End]**

  진행 중인 모든 작업을 중단하도록 **[!UICONTROL End]** 활동을 구성할 수 있습니다. 이렇게 하려면 활동을 두 번 클릭하여 속성을 표시한 다음 적절한 옵션을 선택합니다.

  ![진행 중인 모든 작업 중지 옵션이 선택된 상태로 활동 속성을 종료합니다.](assets/s_user_segmentation_end.png)

  종료 활동이 활성화되면 작업 테이블의 데이터가 자동으로 삭제됩니다. 필요하지 않고 불필요한 로드를 방지하기 위해 마지막 활동 출력에서 전환을 비활성화하도록 선택할 수 있습니다. 예를 들어 게재 출력에서 프로세스가 예약되지 않은 경우 다음과 같이 관련 옵션의 선택을 취소합니다.

  ![아웃바운드 전환 생성 옵션이 있는 게재 활동 속성이 지워졌습니다.](assets/s_advuser_delivery_option_no_output.png)
