---
product: campaign
title: 워크플로 구축
description: 워크플로우 구축 방법 알아보기
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: a6003fdb-1035-4b80-8831-73f30a0b4fb2
TQID: https://experienceleague.adobe.com/EzHUErLy7-OcfF0lxH4UHXm1N1HYGt6kP9Io1LIyJi4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1041'
ht-degree: 4%
---
# 워크플로 구축 {#build-a-workflow}

>[!BEGINSHADEBOX]

**이 페이지에서:** 워크플로우를 만들고, 활동을 추가 및 연결하고, 댓글이 있는 활동을 구성하고, 워크플로우를 복제하여 여러 워크플로우에서 활동을 복사하고 붙여넣으면 발생할 수 있는 충돌 및 오류를 방지하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

## 새 워크플로우 만들기 {#create-a-new-workflow}

워크플로 생성 흐름은 워크플로 유형에 따라 다릅니다. 다음을 수행할 수 있습니다.

* 탐색기의 **[!UICONTROL Profiles and Targets]** > **[!UICONTROL Jobs]** > **[!UICONTROL Targeting workflows]** 노드 또는 홈 페이지의 **[!UICONTROL Profiles and Targets]** 탭에서 **[!UICONTROL Targeting workflows]** 하위 탭을 통해 [타깃팅 워크플로](#targeting-workflows)를 만듭니다.

  ![프로필 및 대상 탭의 타겟팅 워크플로 목록 및 [만들기] 버튼이 강조 표시됨](assets/create-targeting-wf.png)

* 캠페인의 **[!UICONTROL Targeting and workflows]** 탭에서 [캠페인 워크플로](#campaign-workflows) 만들기

* 탐색기의 **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** 노드에서 [기술 워크플로우](#technical-workflows)를 만듭니다. 가장 좋은 방법은 기술 워크플로우를 저장할 특정 워크플로우 폴더를 만드는 것입니다.

워크플로 목록 위에 있는 **[!UICONTROL New]** 단추를 클릭합니다.

![목록 위에 새 단추가 강조 표시된 워크플로 목록 타깃팅](assets/create_a_wf_icon.png)

레이블을 입력하고 **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

## 활동 추가 및 연결 {#add-and-link-activities}

이제 다양한 활동을 정의하고 이를 다이어그램에서 서로 연결해야 합니다. 이 구성 단계에서는 다이어그램 레이블 및 워크플로 상태(편집 진행 중)를 볼 수 있습니다. 창의 아래 섹션은 다이어그램을 편집하는 데만 사용됩니다. 여기에는 도구 모음, 활동 팔레트(왼쪽) 및 다이어그램 자체(오른쪽)가 포함되어 있습니다.

![레이블이 있는 워크플로우 편집기, 편집 중 상태, 도구 모음, 활동 팔레트 및 빈 다이어그램 영역](assets/new-workflow-2.png)

>[!NOTE]
>
>팔레트가 표시되지 않으면 워크플로 도구 모음의 첫 번째 버튼을 클릭하여 표시합니다.

활동은 팔레트의 다른 탭에서 카테고리별로 그룹화됩니다. 사용 가능한 탭 및 활동은 워크플로우 유형(기술, 타겟팅 또는 캠페인 워크플로우)에 따라 달라질 수 있습니다.

* 첫 번째 탭에는 타겟팅 및 데이터 조작 활동이 포함되어 있습니다. 이러한 활동은 [타기팅 활동](targeting-activities.md)에 자세히 설명되어 있습니다.
* 두 번째 탭에는 주로 다른 활동을 조정하는 데 사용되는 예약 활동이 포함되어 있습니다. 이러한 활동은 [흐름 제어 활동](flow-control-activities.md)에 자세히 설명되어 있습니다.
* 세 번째 탭에는 워크플로우에서 사용할 수 있는 도구와 작업이 포함되어 있습니다. 이러한 활동은 [작업 활동](action-activities.md)에 자세히 설명되어 있습니다.
* 네 번째 탭에는 전자 메일 수신 또는 서버에서의 파일 도착과 같이 주어진 이벤트에 의존하는 활동이 포함되어 있습니다. 이러한 활동은 [이벤트 활동](event-activities.md)에 자세히 설명되어 있습니다.

다이어그램을 만들려면

1. 팔레트에서 활동을 선택하고 끌어서 놓기 작업을 사용하여 다이어그램으로 이동하여 활동을 추가합니다.

   **시작** 활동을 추가한 다음 다이어그램에 **배달** 활동을 추가하십시오.

   ![시작 활동 및 게재 활동이 있는 다이어그램에 끌어 놓기](assets/new-workflow-3.png)

1. **시작** 활동 전환을 끌어서 **게재** 활동에 놓아 활동을 함께 연결합니다.

   ![게재 활동으로 전환하여 연결된 활동 시작](assets/new-workflow-4.png)

   전환 끝에 새 활동을 배치하여 활동을 이전 활동에 자동으로 연결할 수 있습니다.

1. 아래 다이어그램에 표시된 대로 필요한 활동을 추가하고 함께 연결합니다.

   ![시작, 게재, 승인, 게재 제어 및 예/아니요 전환으로 끝을 연결하는 워크플로 다이어그램](assets/new-workflow-5.png)

>[!CAUTION]
>
>동일한 워크플로우 내에서 활동을 복사하여 붙여넣을 수 있습니다. 하지만 다른 워크플로우에서는 붙여넣기 활동을 복사하지 않는 것이 좋습니다. 게재 및 스케줄러와 같은 활동에 첨부된 일부 설정은 대상 워크플로우를 실행하는 동안 충돌 및 오류를 초래할 수 있습니다. 대신 워크플로우를 **복제**&#x200B;하는 것이 좋습니다. 자세한 내용은 [워크플로 복제](#duplicate-workflows)를 참조하십시오.

다음 요소를 사용하여 차트의 표시 및 레이아웃을 변경할 수 있습니다.

* **도구 모음 사용**

  다이어그램 편집 도구 모음을 사용하면 워크플로우의 레이아웃 및 실행 기능에 액세스할 수 있습니다.

  ![쿼리, 통합, 중복 제거, 분할 및 게재를 사용하는 워크플로 위에 강조 표시된 다이어그램 편집 도구 모음](assets/wf-toolbar.png)

  이렇게 하면 팔레트 표시와 그래픽 객체의 개요, 크기 및 정렬과 같은 편집 도구의 레이아웃을 조정할 수 있습니다.

  ![도구 모음 그룹: 표시 및 레이아웃, 추적 및 실행과 속성 단추](assets/s_user_segmentation_toolbar.png)

  진행률 및 로그 표시와 관련된 아이콘은 다음 섹션에 자세히 설명되어 있습니다.

  * [진행 상황 표시](monitor-workflow-execution.md#displaying-progress)
  * [로그 표시](monitor-workflow-execution.md#displaying-logs)

* **개체 정렬**

  아이콘을 정렬하려면 해당 아이콘을 선택하고 **[!UICONTROL Align vertically]** 또는 **[!UICONTROL Align horizontally]** 아이콘을 클릭합니다.

  **CTRL** 키를 사용하여 흩어져 있는 여러 활동을 선택하거나 하나 이상의 활동을 선택 취소하십시오. 다이어그램 배경을 클릭하여 모든 항목을 선택 취소합니다.

* **이미지 관리**

  다이어그램의 배경 이미지와 다양한 활동과 관련된 배경 이미지를 사용자 지정할 수 있습니다. [활동 이미지 변경](change-activity-images.md)을 참조하세요.

## 활동 구성 {#configure-activities}

활동을 두 번 클릭하여 구성하거나 마우스 오른쪽 단추를 클릭하고 **[!UICONTROL Open...]**&#x200B;을(를) 선택합니다.

>[!NOTE]
>
>캠페인 워크플로우 활동에 대한 자세한 내용은 [워크플로우 활동 정보](activities.md)를 참조하세요.

첫 번째 탭에는 기본 구성이 포함되어 있습니다. **[!UICONTROL Advanced]** 탭에는 추가 매개 변수가 포함되어 있습니다. 이 매개 변수는 특히 오류가 발생할 때 동작을 정의하고, 활동의 실행 기간을 지정하고, 초기화 스크립트를 입력하는 데 사용됩니다.

활동을 더 잘 이해하고 워크플로우 가독성을 높이기 위해 활동에 주석을 입력할 수 있습니다.

![댓글 필드에 입력한 댓글이 있는 쿼리 활동 고급 탭](assets/example1-comment.png)

이러한 주석은 운영자가 활동을 스크롤할 때 자동으로 표시됩니다.

![포인터가 다이어그램의 분할 작업 위에 있을 때 도구 설명에 표시되는 주석 텍스트입니다](assets/example2-comment.png)


## 워크플로 템플릿 {#workflow-templates}

워크플로우 템플릿에는 속성의 전체 구성과 다이어그램 내에서 연결되는 다양한 활동이 포함됩니다. 이 구성은 특정 수의 사전 구성된 요소를 포함하는 새 워크플로를 만드는 데 재사용할 수 있습니다

기존 템플릿을 기반으로 새 워크플로우 템플릿을 만들거나 워크플로우를 템플릿으로 직접 변경할 수 있습니다.

워크플로 템플릿은 탐색기의 **[!UICONTROL Resources > Templates > Workflow templates]** 노드에 저장됩니다.

일반적인 워크플로우 속성 외에도 템플릿 속성을 사용하여 이 템플릿을 기반으로 만든 워크플로우의 실행 파일을 지정할 수 있습니다.

![워크플로우 폴더에서 실행 폴더 선택기가 열려 있는 워크플로우 속성 일반 탭](assets/wf-template-properties.png)

## 중복 워크플로우 {#duplicate-workflows}

다양한 유형의 워크플로우를 복제할 수 있습니다. 복제되고 나면 워크플로의 수정 사항이 워크플로의 복사본으로 옮겨지지 않습니다.

Adobe에서는 활동의 복사/붙여넣기를 수행하지 않고 워크플로우를 복제하는 것을 권장합니다. 활동을 복사하면 해당 설정이 모두 유지됩니다. 채널 활동의 경우 활동과 연관된 게재 개체도 복사되므로 주요 문제가 발생할 수 있습니다.

1. 워크플로우를 마우스 오른쪽 버튼으로 클릭합니다.
1. **복제**&#x200B;를 클릭합니다.

   마우스 오른쪽 단추 클릭 메뉴가 열리고 복제 옵션이 강조 표시된 ![워크플로 목록](assets/duplicate-workflows.png)

1. 워크플로우 창에서 워크플로우 레이블을 변경합니다.
1. **저장**&#x200B;을 클릭합니다.

