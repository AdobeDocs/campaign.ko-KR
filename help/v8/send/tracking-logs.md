---
title: 추적 로그 액세스
description: 추적 로그에 액세스하고 해석하는 방법을 알아봅니다
feature: Monitoring
role: User
level: Beginner
exl-id: df494786-5950-4646-aa9c-4dde45845057
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/yiuHvMtsmTULvX9X0ZjlMexNMsXpyGhkosOyMc-VoTs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a39dbcf0-89cb-4765-9bcb-cf9dfbe2875f
    internal-label: Troubleshooting
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '403'
ht-degree: 0%
---
# 추적 로그 액세스 {#accessing-the-tracking-logs}

>[!BEGINSHADEBOX]

**이 페이지에서:** 받는 사람 프로필 및 게재에서 추적을 보고 받는 사람 동작을 분석하고 참여 패턴을 식별할 수 있도록 추적 기술 워크플로우를 확인하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

게재를 보내고 추적이 활성화되면 **[!UICONTROL Tracking]** 기술 워크플로우에서 추적 데이터를 검색합니다. 기본적으로 시간별로 실행됩니다.

## 수신자 프로필에서 추적 보기 {#recipient-tracking}

이 정보는 다음 예제와 같이 게재 대상의 받는 사람 프로필의 **[!UICONTROL Tracking]** 탭에 나타납니다.

![추적된 클릭 수를 나열하는 받는 사람 프로필의 추적 탭과 날짜, 레이블, 유형 및 게재를 표시하는 열기](assets/s_ncs_user_select_tracking_tab_from_recipient.png)

이 탭에는 다음을 포함하여 수신자가 추적하고 클릭한 모든 URL이 표시됩니다.

* 클릭한 URL
* 클릭 날짜 및 시간
* URL이 발견된 게재
* 기타 관련 추적 정보

이 정보를 필터링하고 정렬하여 수신자 행동을 분석하고 참여 패턴을 식별할 수 있습니다.

## 게재에서 추적 보기 {#delivery-tracking}

게재의 **[!UICONTROL Tracking]** 탭을 통해 추적 정보에 액세스할 수도 있습니다.

![날짜, 레이블, 유형 및 받는 사람이 포함된 게재 추적 로그를 나열하는 추적 탭](assets/s_ncs_user_select_tracking_tab_from_del.png)

이 탭에서 다음을 볼 수 있습니다.

* **[!UICONTROL Tracking statistics]**: 열기, 클릭 수 및 기타 추적 이벤트에 대한 개요를 제공합니다.
* **[!UICONTROL URLs and click streams]**: 클릭한 링크와 횟수를 표시합니다.
* **[!UICONTROL Hot clicks]**: 받는 사람이 메시지에서 클릭한 위치를 시각적으로 표시합니다.
* **[!UICONTROL Tracking logs]**: 상세한 개별 추적 레코드를 제공합니다.

## 추적 문제 해결 {#troubleshooting}

>[!NOTE]
>
>게재의 **[!UICONTROL Tracking]** 탭이 표시되지 않으면 추적이 활성화되지 않은 것입니다. 추적을 구성하는 방법에 대해 알아보려면 [추적된 링크 구성](tracked-links.md)을 참조하세요.

### 추적 기술 워크플로우 확인 {#check-tracking-workflow}

추적 데이터를 수집하려면 추적 기술 워크플로우가 실행 중이어야 합니다. **[!UICONTROL Administration > Production > Technical workflows]** 폴더에서 추적 기술 워크플로우를 찾을 수 있습니다.

워크플로우를 확인하려면:

1. **[!UICONTROL Tracking]** 워크플로 열기
1. 마지막 실행 날짜 확인
1. 워크플로우 로그에 오류가 없는지 확인합니다

워크플로우가 실행 중이 아니거나 오류가 있는 경우 시스템 관리자에게 문의하십시오.

## 추적 데이터 수집 확인

추적이 활성화된 게재를 보낸 후:

1. 추적 워크플로우가 실행될 때까지 기다립니다(기본적으로 매 시간).
1. 게재를 열고 **[!UICONTROL Tracking]** 탭으로 이동합니다.
1. 추적 데이터가 나타나는지 확인
1. 데이터가 표시되지 않으면 다음을 확인하십시오.
   * 게재 설정에서 추적이 활성화되었습니다.
   * 추적 기술 워크플로우가 실행 중입니다.
   * 수신자가 이메일을 열고 링크를 클릭함

## 관련 항목 {#related-topics}

* [추적된 링크를 구성하는 방법 알아보기](tracked-links.md)
* [추적 테스트 방법 알아보기](testing-tracking.md)
* [추적 보고서 이해](../reporting/delivery-reports.md#tracking-indicators)

