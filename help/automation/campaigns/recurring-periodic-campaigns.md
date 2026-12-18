---
product: campaign
title: 반복 및 정기 캠페인 만들기
description: 반복 및 정기 캠페인을 만들고 실행하는 방법에 대해 알아봅니다
feature: Campaigns, Cross Channel Orchestration, Programs
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 68c5b903-5043-4e74-b3f6-90a7f2fb3b9a
TQID: 'https://experienceleague.adobe.com/KvqJgnEmIVPmL4K5bSC2t02SQoZ1xskNzrgTTeESnVA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: 6641bfdc-d19c-56e4-9045-0f6d06e8a43b
    internal-label: Programs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '924'
ht-degree: 0%
---
# 반복 및 정기 캠페인 {#recurring-and-periodic-campaigns}

>[!BEGINSHADEBOX]

**이 페이지에서:** 반복 캠페인용 템플릿을 만들고, 반복 캠페인을 만들고, 정기 캠페인을 만들어 일정에 따라 워크플로우와 캠페인 인스턴스를 자동으로 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**반복 캠페인**&#x200B;은(는) 연결된 일정에 따라 워크플로우를 실행하도록 구성된 특정 템플릿을 기반으로 하는 캠페인입니다. 타겟팅은 각 실행에 대해 복제되며, 다양한 프로세스 및 타겟 모집단을 추적합니다.  구성이 완료되면 반복 캠페인은 워크플로 템플릿을 복제하여 새 워크플로를 자동으로 만들고 실행합니다. 예를 들어 대상 세그먼트에 월별 미리 알림을 보내야 하는 경우 매년 초에 월별 하나씩 12개의 워크플로우를 만들도록 반복 캠페인을 구성합니다. [자세히 알아보기](#create-a-recurring-campaign)

**정기 캠페인**&#x200B;은(는) 실행 일정에 따라 캠페인 인스턴스를 만들 수 있는 특정 템플릿을 기반으로 하는 캠페인입니다. 캠페인 인스턴스는 템플릿 일정에 정의된 빈도에 따라 정기 캠페인 템플릿을 기반으로 자동으로 생성됩니다. [자세히 알아보기](#create-a-periodic-campaign)

## 반복 캠페인 만들기 {#create-a-recurring-campaign}

반복 캠페인은 실행할 워크플로우 템플릿 및 실행 일정을 정의하는 특정 템플릿에서 만들어집니다.

### 반복 캠페인용 템플릿 만들기 {#create-the-campaign-template}

반복 캠페인용 템플릿을 만들려면 아래 단계를 수행하십시오.

1. 캠페인 탐색기를 열고 **[!UICONTROL Resources > Templates > Campaign templates]**(으)로 이동합니다.
1. 기본 제공 **[!UICONTROL Recurring campaign]** 템플릿을 복제합니다.
   ![반복 캠페인 템플릿의 컨텍스트 메뉴에서 중복 명령을 선택한 캠페인 템플릿 목록입니다.](assets/recurring-campaign-duplicate.png)
1. 템플릿 이름과 캠페인 기간을 입력합니다.
1. 이 유형의 캠페인에는 템플릿 실행 일정을 만들기 위해 **[!UICONTROL Schedule]** 탭이 추가됩니다. 이 탭을 사용하여 이 템플릿을 기반으로 하는 캠페인의 실행 날짜를 정의합니다.
   ![시작 날짜를 설정할 일정 선택기와 실행 일정 목록이 있는 캠페인 템플릿의 일정 탭](assets/recurring-campaign-schedule.png)

   실행 예약의 구성 모드가 워크플로의 **[!UICONTROL Scheduler]** 개체와 일치합니다. [자세히 알아보기](../workflow/scheduler.md).

   >[!CAUTION]
   >
   >실행 일정 구성은 신중하게 수행해야 합니다. 반복 캠페인은 지정된 일정에 따라 템플릿의 워크플로우를 복제합니다. 이 작업을 수행하면 데이터베이스가 오버로드될 수 있습니다.

1. 표시된 기간 동안 해당 워크플로우를 만들려면 **[!UICONTROL Create in advance for]** 필드에 값을 지정하십시오.
1. **[!UICONTROL Targeting and workflows]** 탭에서 이 템플릿을 기반으로 캠페인에 사용할 워크플로 템플릿을 디자인합니다. 이 워크플로는 일반적으로 타겟팅 매개 변수와 하나 이상의 게재를 포함합니다.

   >[!NOTE]
   >
   >이 워크플로는 반복 워크플로 템플릿으로 저장해야 합니다. 이렇게 하려면 워크플로 속성을 편집하고 **[!UICONTROL Execution]** 탭에서 **[!UICONTROL Recurring workflow template]** 옵션을 선택합니다.

   ![워크플로 속성, 실행 탭(반복 워크플로 템플릿 옵션 선택)](assets/recurring-campaign-wf-properties.png)

### 반복 캠페인 만들기 {#create-the-recurring-campaign}

반복 캠페인을 만들고 템플릿에 정의된 일정에 따라 워크플로우를 실행하려면 다음을 수행해야 합니다.

1. 반복 캠페인 템플릿을 기반으로 새 캠페인을 만듭니다.
1. **[!UICONTROL Schedule]** 탭에서 워크플로우 실행 일정을 입력합니다. 캠페인 일정을 사용하면 각 라인에 대해 자동 워크플로우 생성 또는 실행 시작 날짜를 입력할 수 있습니다.

   각 행에 대해 다음과 같은 추가 옵션을 추가할 수 있습니다.

   * 워크플로우에서 게재 승인 요청을 강제 적용하려면 **[!UICONTROL To be approved]** 옵션을 활성화하십시오.
   * 시작 날짜에 도달하면 워크플로를 시작하려면 **[!UICONTROL To be started]** 옵션을 활성화하십시오.

   **[!UICONTROL Create in advance for]** 필드를 사용하면 입력한 기간을 다루는 모든 워크플로를 만들 수 있습니다.

   **[!UICONTROL Jobs on campaigns]** 워크플로우를 실행하면 캠페인 일정에 정의된 발생 횟수를 기반으로 전용 워크플로우가 만들어집니다. 따라서 워크플로우는 각 실행 날짜에 대해 생성됩니다.

1. 반복 워크플로우는 캠페인에 있는 워크플로 템플릿에서 자동으로 만들어집니다. 캠페인의 **[!UICONTROL Targeting and workflows]** 탭에 표시됩니다.

   ![기본 워크플로와 해당 반복 인스턴스 번호가 매겨진 #1 및 반복 인스턴스를 나열하는 #2 및 워크플로 탭](assets/recurring-wf-created.png)

   반복 워크플로우 인스턴스의 레이블은 템플릿 레이블과 워크플로우 번호로 구성되며 # 문자는 그 사이에 있습니다.

   일정에서 만든 워크플로는 **[!UICONTROL Schedule]** 탭의 **[!UICONTROL Workflow]** 열에서 워크플로와 자동으로 연결됩니다.

   ![만든 워크플로를 일정 선에 연결하는 워크플로 열이 있는 일정 탭. 미리 만든 기간은 15d입니다.](assets/recurring-wf-schedule-executed.png)

   이 탭에서 각 워크플로우를 편집할 수 있습니다.

   >[!NOTE]
   >
   >워크플로우와 연관된 일정 라인의 시작 일자는 다음 구문과 함께 워크플로우의 변수에서 사용할 수 있습니다.\
   >`$date(instance/vars/@startPlanningDate)`

## 정기 캠페인 만들기 {#create-a-periodic-campaign}

정기 캠페인은 실행 일정에 따라 캠페인 인스턴스를 만들 수 있는 특정 템플릿을 기반으로 하는 캠페인입니다. 캠페인 인스턴스는 템플릿 일정에 정의된 빈도에 따라 정기 캠페인 템플릿을 기반으로 자동으로 생성됩니다.

### 캠페인 템플릿 만들기 {#create-the-campaign-template-1}

1. 캠페인 탐색기를 열고 **[!UICONTROL Resources > Templates > Campaign templates]**(으)로 이동합니다.
1. 기본 제공 **[!UICONTROL Periodic campaign]** 템플릿을 복제합니다.
1. 템플릿의 속성을 입력합니다.

   >[!NOTE]
   >
   >템플릿이 할당된 운영자는 선택한 프로그램에서 캠페인을 만들 수 있는 적절한 권한이 있어야 합니다.

1. 이 템플릿과 연결된 워크플로우를 만듭니다. 이 워크플로우는 템플릿으로 만든 모든 정기 캠페인에서 복제됩니다.

   >[!NOTE]
   >
   >이 워크플로는 워크플로 템플릿입니다. 캠페인 템플릿에서 실행할 수 없습니다.

1. 반복 캠페인 템플릿에 대한 실행 일정을 완료합니다. **[!UICONTROL Add]** 단추를 클릭하고 시작 및 종료 날짜를 정의하거나 링크를 통해 실행 일정을 채웁니다.

   >[!CAUTION]
   >
   >정기 캠페인 템플릿은 위에 정의된 일정에 따라 새 캠페인을 만듭니다. 따라서 Adobe Campaign 데이터베이스를 오버로드할 수 없도록 신중하게 완료해야 합니다.

1. 실행 시작 날짜에 도달하면 일치하는 캠페인이 자동으로 만들어집니다. 템플릿의 모든 특성을 사용합니다.

   각 캠페인은 템플릿 일정을 통해 편집할 수 있습니다.

   각 정기 캠페인에는 동일한 요소가 포함되어 있습니다. 생성되면 표준 캠페인으로 관리됩니다.
