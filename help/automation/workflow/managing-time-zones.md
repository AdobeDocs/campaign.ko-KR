---
product: campaign
title: 표준 시간대 관리
description: 표준 시간대 관리
feature: Workflows, Configuration
role: User, Admin
version: Campaign v8, Campaign Classic v7
exl-id: 04b7638d-55dd-4317-b605-5d618ef014ba
TQID: 'https://experienceleague.adobe.com/M8aAiSm2KJdcKX0VuqX4NCIecbOm6u6B7xCvgs4bW-c'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '320'
ht-degree: 3%
---
# 표준 시간대 관리{#managing-time-zones}

>[!BEGINSHADEBOX]

**이 페이지에서:** 날짜를 올바른 시간대로 연결할 수 있도록 예약된 활동의 시간대를 선택하고 데이터 가져오기와 같은 특정 활동에 대해 이 시간대를 재정의하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign을 사용하면 동일한 인스턴스로 관련된 다양한 국가 간의 시간 차이를 관리할 수 있습니다. 적용된 구성은 인스턴스 생성 중 구성됩니다.

워크플로우에서 활동 실행 일정을 조정하고 특정 시간대를 활동 또는 전체 워크플로우에 연결할 수 있습니다. 이 구성은 파일을 가져올 때 또는 배달 예약의 프레임워크 내에서 유용할 수 있습니다.

## 실행 예약 {#execution-scheduling}

스케줄러를 사용하여 작업 실행을 예약할 수 있습니다([스케줄러](scheduler.md) 참조). 이 기능을 제공하는 활동에서 사용할 수 있는 예약 옵션을 사용할 수도 있습니다. 이러한 활동은 **[!UICONTROL Schedule]** 탭을 제공합니다. **[!UICONTROL File collector]**, **[!UICONTROL File transfer]**, **[!UICONTROL Web download]**, **[!UICONTROL Email reception]** 및 **[!UICONTROL SMS]** 등

모든 예약된 작업, 즉 예약 옵션이 있는 모든 활동에 대해 적용할 시간대를 선택할 수 있습니다. 관련 활동의 **[!UICONTROL Advanced]** 탭을 통해 시간대를 선택합니다.

![표준 시간대 드롭다운이 열려 있는 [스케줄러 고급] 탭에 기본, 서버, 연산자 및 데이터베이스 표준 시간대가 나열됩니다.](assets/wf-timezone-in-a-box.png)

가능한 값:

* 서버 시간대

  Adobe Campaign 애플리케이션 서버의 시간대를 사용합니다.

* 사용자 시간대

  워크플로우를 실행하는 Adobe Campaign 연산자의 시간대를 사용합니다.

* 데이터베이스 시간대

  사용된 데이터베이스 서버의 시간대를 사용합니다.

* 특정 시간대

  선택한 시간대를 사용합니다.

**[!UICONTROL By default]** 값을 선택하면 워크플로의 시간대가 적용되거나, 그렇지 않으면 응용 프로그램 서버의 시간대가 적용됩니다.

## 활동에 시간대 연결 {#linking-a-time-zone-to-an-activity}

워크플로우 활동의 **[!UICONTROL Advanced]** 탭에서 시간대를 선택할 수 있습니다. 대부분의 시간대에서는 워크플로우의 시간대로 충분하지만, 날짜를 올바른 시간대로 연결하기 위해 데이터 가져오기와 같은 특정 활동에 대해 워크플로우를 지금부터 다시 오버로드해야 할 수 있습니다.
