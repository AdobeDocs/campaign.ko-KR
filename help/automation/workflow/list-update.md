---
product: campaign
title: 목록 업데이트
description: 목록 업데이트
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: abb7f777-0b4a-4bf2-bcb6-32264f340a58
TQID: 'https://experienceleague.adobe.com/jUe51eJ7c3SJn-Lggdn4mmMzpdzsfckpY1FwpbswcxI'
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
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '573'
ht-degree: 1%
---
# 목록 업데이트{#list-update}

>[!BEGINSHADEBOX]

**이 페이지에서:** 받는 사람 목록에 모집단을 저장하고, 계산된 이름을 사용하여 목록을 만들고, 삭제할 수 있도록 제거하거나 목록에 추가하여 업데이트할 때마다 목록의 내용을 제어하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**목록 업데이트** 활동은 전환에 지정된 모집단을 받는 사람 목록에 저장합니다.

![목록 업데이트 활동 편집기(명시적으로 선택됨, 목록 폴더 및 저장 유형 옵션)를 선택합니다.](assets/s_user_segmentation_update_group.png)

기존 그룹 목록에서 목록을 선택할 수 있습니다.

**[!UICONTROL Create the list if necessary (Computed name)]** 및 **[!UICONTROL Create the list if necessary (Computed Folder and Name)]** 옵션을 사용하여 만들 수도 있습니다. 이러한 옵션을 사용하면 목록에서 원하는 레이블을 선택하고 나중에 저장할 폴더를 선택할 수 있습니다. 동적 필드 또는 스크립트를 삽입하여 레이블을 자동으로 생성할 수도 있습니다. 레이블 오른쪽에 있는 팝업 메뉴에서 다양한 동적 필드를 사용할 수 있습니다.

![목록 업데이트 활동을 필요에 따라 목록 만들기(계산된 이름)를 선택하고 계산된 레이블 스크립트를 사용합니다.](assets/s_user_segmentation_update_list_calc.png)

목록이 이미 있으면 **[!UICONTROL Purge the list if it exists (otherwise add to the list)]** 옵션을 선택하지 않으면 수신자가 기존 콘텐츠에 추가됩니다. 이 경우 업데이트 전에 목록의 콘텐츠가 삭제됩니다.

만들거나 업데이트한 목록에서 받는 사람 테이블 이외의 테이블을 사용하려면 **[!UICONTROL Create or use a list with its own table]** 옵션을 선택하십시오.

이 옵션을 사용하려면 관련 특정 테이블이 Adobe Campaign 인스턴스에 구성되어 있어야 합니다.

일반적으로 대상을 목록에 저장하면 워크플로우의 끝이 표시됩니다. 따라서 기본적으로 **[!UICONTROL List update]** 활동에는 아웃바운드 전환이 없습니다. 옵션을 추가하려면 **[!UICONTROL Generate an outbound transition]** 옵션을 선택하십시오.

![비디오 링크에 대한 재생 단추 아이콘](assets/do-not-localize/how-to-video.png) [비디오에서 탐색기의 받는 사람 목록을 만드는 방법을 알아봅니다](#video)

## 예: 목록 업데이트 {#example--list-update}

다음 예에서 목록 업데이트 활동은 프랑스에 거주하는 30세 이상 남성을 타겟으로 하는 쿼리를 따릅니다. 처음에는 쿼리 결과에서 목록이 만들어집니다. 그런 다음 워크플로우에서 실행될 때마다 업데이트됩니다. 예를 들어 캠페인을 위한 타겟팅된 프로모션 오퍼에 정기적으로 사용할 수 있습니다.

1. 쿼리 바로 뒤에 **[!UICONTROL list update activity]**&#x200B;을(를) 추가한 다음 열어 편집합니다.

   워크플로우에서 쿼리를 만드는 방법에 대한 자세한 내용은 [쿼리](query.md)를 참조하세요.

1. 활동에 대한 레이블을 선택할 수 있습니다.
1. **[!UICONTROL Create the list if necessary (Calculated name)]** 옵션을 선택하면 첫 번째 워크플로우가 실행되면 목록이 만들어지고 다음 실행으로 업데이트됩니다.
1. 목록을 저장할 폴더를 선택합니다.
1. 목록에 대한 레이블을 입력합니다. 동적 필드를 삽입하여 목록에서 이름을 자동으로 생성할 수 있습니다. 이 예제에서 목록은 콘텐츠를 쉽게 식별할 수 있도록 쿼리와 동일한 이름을 갖습니다.
1. 타겟팅 기준과 일치하지 않는 수신자를 삭제하고 새 수신자를 목록에 삽입하려면 **[!UICONTROL Purge the list if it exists (otherwise add to the list)]** 옵션을 선택된 상태로 두십시오.
1. **[!UICONTROL Create or use a list with its own table]** 옵션도 선택된 상태로 두십시오.
1. **[!UICONTROL Generate an outbound transition]** 옵션을 선택하지 않은 상태로 둡니다.
1. **[!UICONTROL Ok]**&#x200B;을(를) 클릭한 다음 워크플로를 시작합니다.

   ![목록 폴더에 목록 M_WestUS_18-30을 만들기 위한 목록 업데이트 활동 집합입니다. 비우기 및 재사용이 확인되었습니다.](assets/s_user_segmentation_update_list_calc_example.png)

   그러면 일치하는 수신자 목록이 생성되거나 업데이트됩니다.

## 입력 매개 변수 {#input-parameters}

* tableName
* 스키마

그룹에 저장할 모집단을 식별합니다.

## 출력 매개 변수 {#output-parameters}

* groupId: 그룹 식별자.

## 튜토리얼 비디오 {#video}

이 비디오는 Explorer에서 수신자 목록을 만드는 방법을 보여 줍니다.

>[!VIDEO](https://video.tv.adobe.com/v/31902?captions=kor)

추가 캠페인 사용 방법 비디오를 [여기](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=ko){target="_blank"}에서 사용할 수 있습니다.