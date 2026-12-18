---
product: campaign
title: 증분 쿼리
description: 증분 쿼리 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3e9f92c3-080f-441b-a15a-2ec9d056d1f9
TQID: 'https://experienceleague.adobe.com/tUbJMqAfHEEm-PBuyCiu4dclE-AsEUxY0nXMTJA1BBE'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 2%
---
# 증분 쿼리{#incremental-query}

>[!BEGINSHADEBOX]

**이 페이지에서:** 이미 타겟팅된 사람을 제외하면서 기준에 따라 정기적으로 대상을 선택할 수 있도록 증분 쿼리를 예약하고 해당 기록을 일 단위로 설정하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

증분 쿼리를 사용하면 이 기준에 이미 타겟팅된 사람은 제외하면서 기준에 따라 정기적으로 타겟을 선택할 수 있습니다.

이미 타겟팅된 모집단은 워크플로우 인스턴스 및 활동별로 메모리에 저장됩니다. 즉, 동일한 템플릿에서 시작된 두 개의 워크플로우가 동일한 로그를 공유하지 않습니다. 반면, 동일한 워크플로 인스턴스에 대해 동일한 증분 쿼리를 기반으로 하는 두 개의 작업은 동일한 로그를 사용합니다.

쿼리는 표준 쿼리와 동일한 방식으로 정의되지만 실행이 예약됩니다.

**관련 항목:**

* [사용 사례: 증분 쿼리를 사용한 분기별 목록 업데이트](quarterly-list-update.md)
* [쿼리 만들기](query.md#creating-a-query)

>[!CAUTION]
>
>실행 중 증분 쿼리의 결과가 **0**&#x200B;과(와) 같은 경우 쿼리가 다음에 실행될 때까지 워크플로가 일시 중지됩니다. 따라서 증분 쿼리 다음에 오는 전환 및 활동은 다음 실행 전에 처리되지 않습니다.

방법은 다음과 같습니다.

1. **[!UICONTROL Scheduling & History]** 탭에서 **[!UICONTROL Schedule execution]** 옵션을 선택합니다. 작업은 일단 생성되면 활성 상태로 유지되며, 쿼리 실행 일정에서 지정한 시간에만 트리거됩니다. 그러나 이 옵션을 사용하지 않으면 쿼리가 즉시 **한 번에**&#x200B;실행됩니다.
1. **[!UICONTROL Change]** 버튼을 클릭합니다.

   **[!UICONTROL Schedule editing wizard]** 창에서 빈도 유형, 이벤트 반복 및 이벤트 유효 기간을 구성할 수 있습니다.

   ![일정 편집 마법사: 주별 빈도, 목요일 선택, 유효 시작 및 종료 날짜가 포함된 유효 기간.](assets/s_user_segmentation_wizard_11.png)

1. **[!UICONTROL Finish]**&#x200B;을(를) 클릭하여 일정을 저장합니다.

   ![일정 설명, 시작 시간 목록 및 완료 단추가 있는 편집 예약 마법사 요약 페이지입니다.](assets/s_user_segmentation_wizard_valid.png)

1. **[!UICONTROL Scheduling & History]** 탭의 아래 섹션에서 내역에서 고려할 일수를 선택할 수 있습니다.

   ![계획 실행이 선택되어 있고 일 수 기록 필드가 10으로 설정된 증분 쿼리 예약 및 기록 탭](assets/edit_request_inc.png)

   * **[!UICONTROL History in days]**

     이미 타겟팅된 수신자는 타겟팅된 날로부터 최대 일 수를 기록할 수 있습니다. 이 값이 0이면 수신자는 로그에서 삭제되지 않습니다.

   * **[!UICONTROL Keep history when starting]**

     이 옵션을 사용하면 활동이 활성화된 경우 로그를 제거할 수 없습니다.

   * **[!UICONTROL SQL table name]**

     이 매개 변수를 사용하면 내역 데이터가 포함된 기본 SQL 테이블을 오버로드할 수 있습니다.

## 출력 매개 변수 {#output-parameters}

* tableName
* 스키마
* recCount

이 세 값 세트는 쿼리의 타겟팅된 모집단을 식별합니다. **[!UICONTROL tableName]**&#x200B;은(는) 대상 식별자를 기록하는 테이블의 이름이고, **[!UICONTROL schema]**&#x200B;은(는) 모집단의 스키마(일반적으로 nms:recipient)이며, **[!UICONTROL recCount]**&#x200B;은(는) 테이블의 요소 수입니다.
