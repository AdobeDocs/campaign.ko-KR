---
product: campaign
title: 마케팅 캠페인 만들기
description: 마케팅 캠페인을 만들고 실행하는 방법 알아보기
feature: Campaigns, Cross Channel Orchestration, Programs
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 90dd2dad-1380-490e-b958-4a28a7d930ed
TQID: 'https://experienceleague.adobe.com/MWKNwVM6bS0V5jpaXEXZMuhgEHOWwBelpRBKyAnkY1I'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1558'
ht-degree: 2%
---
# 프로그램 및 캠페인 만들기{#create-programs-and-campaigns}

>[!BEGINSHADEBOX]

**이 페이지에서:** 마케팅 작업을 관리하고 오케스트레이션할 수 있도록 계획 및 프로그램 계층 구조를 만들고, 캠페인을 만들고, 캠페인 대시보드를 사용하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

캠페인 오케스트레이션 구성 요소는 **[!UICONTROL Campaigns]** 탭에 있습니다. 여기에서 마케팅 프로그램 및 캠페인과 관련 요소에 대한 개요를 볼 수 있습니다.

마케팅 프로그램은 게재, 리소스 등으로 구성되는 캠페인으로 구성됩니다. 게재, 예산, 검토자 및 연결된 문서에 관한 모든 정보는 캠페인에 그룹화됩니다.

![마케팅 캠페인 목록, 만들기 단추 및 캠페인 일정 메뉴가 있는 캠페인 홈 페이지](assets/campaigns-create-from-home.png)

![프로그램 및 캠페인에 대한 비디오 재생 아이콘](assets/do-not-localize/how-to-video.png) [비디오에서 프로그램 및 캠페인 검색](#video)

## 프로그램 및 계획 작업{#work-with-plan-and-program}

### 계획 및 프로그램 계층 구조 만들기 {#create-plan-and-program}

각 캠페인은 프로그램에 속하며, 프로그램은 기획에 속합니다. 모든 계획, 프로그램 및 캠페인은 **캠페인** 탭의 **[!UICONTROL Campaign calendar]** 메뉴를 통해 사용할 수 있습니다.

캠페인 및 게재 빌드를 시작하기 전에 마케팅 계획 및 프로그램에 대한 폴더 계층 구조를 구성합니다.

1. 홈 페이지에서 **탐색기** 아이콘을 클릭합니다.
1. 계획을 생성할 폴더를 마우스 오른쪽 단추로 누릅니다.
1. **새 폴더 추가 > 캠페인 관리 > 플랜**&#x200B;을 선택합니다.

   ![Campaign Management > 플랜을 선택한 상태로 탐색기에서 새 폴더 메뉴 추가](assets/create-new-plan-folder.png)

1. 플랜 이름을 변경합니다.
1. 새로 만든 계획을 마우스 오른쪽 단추로 클릭하고 **속성...**&#x200B;을 선택합니다.
1. **일반** 탭에서 **내부 이름**&#x200B;을(를) 수정하여 패키지를 내보내는 동안 중복되지 않도록 합니다.

   ![폴더 속성 대화 상자, 일반 탭(레이블 및 내부 이름 필드와 저장 단추 포함)](assets/plan-properties.png)

1. **저장**&#x200B;을 클릭합니다.
1. 새로 만든 계획을 마우스 오른쪽 단추로 클릭하고 **새 &#39;프로그램&#39; 폴더 만들기**&#x200B;를 선택합니다.

   ![새 &#39;프로그램&#39; 폴더를 선택한 상태로 계획 폴더의 마우스 오른쪽 단추 클릭 메뉴](assets/program-folder.png)

1. 위의 단계를 반복하여 새 프로그램 폴더와 해당 내부 이름의 이름을 변경합니다.


### 프로그램 구성 {#edit-a-program}

프로그램을 편집할 때 아래 설명된 탭을 사용하여 프로그램을 탐색하고 구성합니다.

* **일정** 탭에는 일정 헤더에서 클릭하는 탭에 따라 한 달, 주 또는 일의 프로그램 일정이 표시됩니다. 이 페이지에서 캠페인, 프로그램 또는 작업을 만들 수 있습니다. [자세히 알아보기](#campaign-calendar)

* **편집** 탭에서는 이름, 시작 및 종료 날짜, 예산, 연결된 문서 등 프로그램을 개인화할 수 있습니다.

  ![레이블, 내부 이름, 일정 날짜, 관련 예산 및 목표가 있는 프로그램 편집 탭](assets/new-program-edit-tab.png)

## 캠페인 작업{#work-with-campaigns}

### 캠페인 만들기 {#create-a-campaign}

캠페인 목록을 통해 캠페인을 만들 수 있습니다. 이 보기를 표시하려면 **[!UICONTROL Campaigns]** 대시보드에서 **[!UICONTROL Campaigns]** 메뉴를 선택하고 **[!UICONTROL Create]**&#x200B;을(를) 클릭합니다.

**[!UICONTROL Program]** 필드를 사용하면 캠페인을 연결할 프로그램을 선택할 수 있습니다. 이 정보는 필수입니다.

![템플릿, 레이블 및 프로그램 필드와 [확인] 단추가 있는 새 마케팅 캠페인 대화 상자](assets/new-campaign-settings.png)

캠페인 또는 프로그램 달력에서 를 통해 캠페인을 만들 수도 있습니다. [자세히 알아보기](#campaign-calendar)

캠페인 생성 창에서 캠페인 템플릿을 선택하고 캠페인에 대한 이름 및 설명을 추가합니다. 캠페인 시작 및 종료 날짜를 지정할 수도 있습니다.

캠페인을 만들려면 **[!UICONTROL OK]**&#x200B;을(를) 클릭하십시오. 프로그램 일정 및 캠페인 목록에 추가됩니다.

그런 다음 방금 만든 캠페인을 편집하고 해당 매개 변수를 정의할 수 있습니다. 이 캠페인을 열고 구성하려면 다음을 수행할 수 있습니다.

1. 캠페인 일정을 검색하고 표시할 캠페인을 선택한 다음 **[!UICONTROL Open]** 링크를 클릭합니다.
1. 프로그램의 **[!UICONTROL Schedule]** 탭을 검색하고 캠페인을 선택한 다음 엽니다.
1. 캠페인 목록을 검색하고 편집할 캠페인의 이름을 클릭합니다.

이 모든 작업을 수행하면 캠페인 대시보드로 이동합니다.

![콘텐츠 승인 및 타깃팅 승인을 제공하는 게재의 승인 메뉴가 있는 Campaign 대시보드](assets/campaigns-dashboard-approve.png)

다음 섹션에 액세스하여 캠페인을 구성하는 방법을 알아보십시오.

* [게재 추가](marketing-campaign-deliveries.md)
* [에셋 및 문서 관리](marketing-campaign-assets.md)
* [타겟 대상자 작성](marketing-campaign-target.md)
* [승인 프로세스 설정](marketing-campaign-approval.md)
* [재고 및 예산 관리](providers-stocks-and-budgets.md)


### 캠페인 설정 편집 {#campaign-settings}

캠페인은 캠페인 템플릿을 통해 만들어집니다. 일부 옵션을 선택하고 다른 설정을 이미 저장한 재사용 가능한 템플릿을 구성할 수 있습니다.

각 캠페인에 대해 다음 기능을 사용할 수 있습니다.

* 참조 문서 및 리소스: 문서(개요, 보고서, 이미지 등)를 캠페인과 연결할 수 있습니다. 모든 문서 형식이 지원됩니다. [자세히 알아보기](marketing-campaign-deliveries.md).
* 비용 정의: Adobe Campaign을 사용하면 각 캠페인에 대해 마케팅 캠페인을 생성할 때 사용할 수 있는 비용 입력 및 비용 계산 구조를 정의할 수 있습니다. 인쇄 비용, 외부 에이전시 사용, 객실 대여 등을 예로 들 수 있습니다. [자세히 알아보기](providers-stocks-and-budgets.md#define-cost-categories).
* 목표 정의: 구독자 수, 거래량 등과 같은 캠페인에 대한 수량 목표를 정의할 수 있습니다. 이 정보는 나중에 캠페인 보고서에 사용됩니다.
* 시드 주소 및 컨트롤 그룹을 관리합니다. [자세히 알아보기](marketing-campaign-deliveries.md).
* 승인 관리: 승인할 처리를 선택하고 필요한 경우 검토 운영자 또는 운영자 그룹을 선택할 수 있습니다. [자세히 알아보기](marketing-campaign-approval.md#review-and-approve-deliveries).

>[!NOTE]
>
>캠페인 설정에 액세스하고 업데이트하려면 **[!UICONTROL Edit]** 탭에서 **[!UICONTROL Advanced campaign parameters...]** 링크로 이동하십시오.

### 캠페인 모니터링 {#monitor-a-campaign}

각 캠페인에 대해 작업, 리소스 및 게재는 대시보드에서 중앙 집중화됩니다. 이 인터페이스를 사용하여 마케팅 작업을 관리하고 오케스트레이션할 수 있습니다.

Adobe Campaign을 사용하면 예산, 타겟, 콘텐츠 등 캠페인의 다양한 단계를 만들고 승인하기 위한 공동 작업 프로세스를 설정할 수 있습니다. 이 오케스트레이션은 [승인 프로세스 설정 및 관리](marketing-campaign-approval.md)에 자세히 설명되어 있습니다.

![승인 메뉴, 콘텐츠 및 타겟팅 상태가 있는 캠페인 대시보드의 게재 패널](assets/campaigns-dashboard-approval-tab.png)

>[!NOTE]
>
>캠페인에서 사용할 수 있는 구성 요소는 템플릿에 따라 다릅니다. 캠페인 템플릿 구성은 [캠페인 템플릿 만들기 및 구성](marketing-campaign-templates.md#campaign-templates)에 나와 있습니다.

캠페인이 달성되면 **[!UICONTROL Reports]** 링크를 사용하여 캠페인 보고서에 액세스합니다.

![캠페인 경비 및 게재 요약과 같은 캠페인 보고서를 나열하는 캠페인 대시보드 보고서 탭](assets/campaigns-reports-dashboard.png)

## 캠페인 캘린더 {#campaign-calendar}

캠페인 캘린더에는 모든 프로그램, 계획, 캠페인 및 게재가 표시됩니다.

플랜, 프로그램, 캠페인 또는 게재를 편집하려면 일정에서 해당 이름을 찾은 다음 **[!UICONTROL Open]** 링크를 사용하세요. 그런 다음 아래와 같이 새 탭에 표시됩니다.

![열려 있는 링크, 일정 및 상태를 표시하는 캠페인용 팝업이 포함된 캠페인 일정](assets/campaign-calendar.png)

캠페인 캘린더에 표시되는 정보를 필터링할 수 있습니다. 이렇게 하려면 **[!UICONTROL Filter]** 링크를 클릭하고 필터링 기준을 선택합니다.

![캠페인 일정 필터 링크를 통해 캠페인, 게재, 작업 및 프로그램에 대한 필터 옵션을 확장합니다](assets/campaign_planning_filter.png)

>[!NOTE]
>
>날짜를 필터링하면 시작 날짜가 지정된 날짜 이후이거나 종료 날짜가 지정된 날짜 이전인 모든 캠페인이 표시됩니다. 날짜는 각 필드의 오른쪽에 있는 달력을 사용하여 선택됩니다.

**[!UICONTROL Search]** 필드를 사용하여 표시된 항목을 필터링할 수도 있습니다.

각 항목에 연결된 아이콘을 사용하면 완료, 진행 중, 편집 중 등의 해당 상태를 볼 수 있습니다.

표시할 캠페인을 필터링하려면 **[!UICONTROL Filter]** 링크를 클릭하고 표시할 캠페인의 상태를 선택하십시오.

![작업 드롭다운에 편집 중, 시작 및 완료와 같은 상태를 나열하는 캠페인 캘린더 필터](assets/calendar-filter-options.png)

달력을 검색할 때 프로그램이나 캠페인을 만들 수도 있습니다.

![프로그램 추가 및 캠페인 추가를 제공하는 추가 메뉴가 있는 프로그램 일정 탭](assets/campaign-create-from-calendar.png)

프로그램의 **[!UICONTROL Schedule]** 탭을 통해 캠페인을 만들면 해당 캠페인이 관련 프로그램에 자동으로 연결됩니다. 이 경우 **[!UICONTROL Program]** 필드가 숨겨집니다.


## 웹 인터페이스 사용 {#use-the-web-interface-}

인터넷 브라우저를 통해 Adobe Campaign 클라이언트 콘솔 화면에 액세스하여 모든 캠페인 및 게재는 물론, 데이터베이스의 프로필에 대한 보고서 및 정보를 볼 수 있습니다. 이 액세스는 레코드 생성을 활성화하지 않습니다. 운영자 권한에 따라 데이터베이스의 데이터를 보거나 작업할 수 있습니다. 예를 들어 캠페인 콘텐츠 및 타겟팅을 승인하고, 게재를 다시 시작하거나 중지할 수 있습니다.

1. 평소대로 https://`<your instance>:<port>/view/home`을(를) 통해 로그온합니다.
1. 메뉴를 사용하여 개요에 액세스합니다.

   ![웹 인터페이스의 마케팅 캠페인 목록과 캠페인 상태 및 작업 메뉴](assets/web-access-campaigns.png)

캠페인 간 탐색 및 보기 외에도 다음 유형의 작업을 수행할 수 있습니다.

* 인스턴스에서 활동 모니터링
* 게재 콘텐츠 승인 또는 거부와 같은 유효성 검사 프로세스에 참여
* 다른 빠른 작업 수행(예: 워크플로우 일시 중지)
* 모든 보고 기능에 액세스
* 포럼 토론에 참여

이 표에는 브라우저의 캠페인에 대해 수행할 수 있는 작업이 요약되어 있습니다.

| 페이지  | 작업 |
| --- | --- |
| 캠페인, 게재, 오퍼 등 목록 | 목록 항목 삭제 |
| 캠페인 | 캠페인 취소 |
| 게재 | 게재 콘텐츠 및 대상 승인<br/>게재 콘텐츠 제출<br/>게재 확인<br/>게재 일시 중지 및 중지 |
| 웹 애플리케이션 | 웹 응용 프로그램을 만듭니다<br/>응용 프로그램 콘텐츠 및 속성을 편집합니다<br/>응용 프로그램 콘텐츠를 템플릿으로 저장합니다<br/>응용 프로그램을 게시합니다. |
| 오퍼 | 오퍼 콘텐츠 및 자격 승인<br/>온라인 오퍼 사용 안 함 |
| 작업 | 작업 완료<br/>작업 취소 |
| 마케팅 리소스 | 리소스 승인<br/>리소스 잠금 및 잠금 해제 |
| 캠페인 패키지 | 승인용 패키지 제출<br/>패키지 승인 또는 거부<br/>패키지 취소 |
| 캠페인 주문 | 주문 만들기<br/>주문 수락 또는 거부 |
| 재고 | 스톡 라인 삭제 |
| 오퍼 시뮬레이션 | 시뮬레이션 시작 및 중지 |
| 타겟팅 워크플로우 | 워크플로우 시작, 일시 중지 및 중지 |
| 보고 | 보고서 내역에 현재 데이터 저장 |
| 포럼 | 토론 추가<br/>토론에서 메시지에 답글 작성<br/>토론을 팔로우하고 구독을 취소하세요 |

### 승인 관리

타겟 또는 게재 콘텐츠의 승인은 웹 액세스를 통해 수행할 수 있습니다.

![수락 및 거부 옵션과 댓글 필드가 있는 웹 인터페이스의 게재 대화 상자 작업](assets/web-access-approval.png)

알림 메시지에 포함된 링크를 사용할 수도 있습니다. 자세한 내용은 [게재 검토 및 승인](marketing-campaign-approval.md#review-and-approve-deliveries)을 참조하세요.


## 튜토리얼 비디오 {#video}

이 비디오에서는 마케팅 계획, 프로그램 및 캠페인을 만드는 방법을 보여 줍니다.

>[!VIDEO](https://video.tv.adobe.com/v/3449909?captions=kor&quality=12)
