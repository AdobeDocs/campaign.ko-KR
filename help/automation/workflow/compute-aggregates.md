---
product: campaign
title: 집계 계산 수행
description: 쿼리에서 집계 컴퓨팅을 수행하는 방법에 대해 알아봅니다
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 00e564b5-3c8e-45d4-b240-c872a8b8ccb6
TQID: 'https://experienceleague.adobe.com/ubtfw1irqKiD8mrRqD2L3UI-kGwhdBiSmBTjIfp-4NE'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '317'
ht-degree: 0%
---
# 집계 계산 수행 {#performing-aggregate-computing}

>[!BEGINSHADEBOX]

**이 페이지에서:** 데이터의 개수 및 그룹화를 정의하여 데이터를 추출하고 조건에 따라 필터링하고 결과를 미리 보기하여 성별과 같은 필드에 따라 수신자를 카운트하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

이 예제에서는 성별에 따라 런던에 거주하는 수신자 수를 세려고 합니다.

* 어떤 테이블을 선택해야 합니까?

  수신자 테이블(**nms:recipient**)

* 출력 열에서 어떤 필드를 선택해야 합니까?

  기본 키(개수 포함) 및 성별

* 필터링된 정보는 어떤 조건을 기반으로 합니까?

  London에 거주하는 수신자 기준

이 예제를 만들려면 다음 단계를 적용합니다.

1. **[!UICONTROL Data to extract]**&#x200B;에서 기본 키의 개수를 정의합니다(이전 예제와 같이). 출력 열에 **[!UICONTROL Gender]** 필드를 추가합니다. **[!UICONTROL Gender]** 열에서 **[!UICONTROL Group]** 옵션을 선택하십시오. 이렇게 하면 수신자를 성별에 따라 그룹화합니다.

   ![count(기본 키)와 성별 열을 사용하여 추출할 데이터 및 성별에 대해 그룹이 예로 설정된 경우](assets/query_editor_nveau_27.png)

1. **[!UICONTROL Sorting]** 창에서 **[!UICONTROL Next]**&#x200B;을(를) 클릭합니다. 여기에는 정렬이 필요하지 않습니다.
1. 데이터 필터링을 구성합니다. 여기서는 런던에 거주하는 연락처로 선택을 제한합니다.

   ![대상 요소 필터: 쿼리 요약이 강조 표시된 런던과 같은 도시(위치/@city)입니다.](assets/query_editor_22.png)

   >[!NOTE]
   >
   >값은 대/소문자를 구분합니다. 대문자가 없는 조건에 &#39;London&#39; 값을 입력하고 수신자 목록에 대문자가 있는 단어 &quot;London&quot;이 포함된 경우 쿼리가 실패합니다.

1. **[!UICONTROL Data formatting]** 창에서 **[!UICONTROL Next]**&#x200B;을(를) 클릭합니다. 이 예제는 서식이 필요하지 않습니다.
1. 미리 보기 창에서 **[!UICONTROL Launch data preview]**&#x200B;을(를) 클릭합니다.

   성별을 기준으로 정렬되는 각 값에는 세 개의 값이 있습니다. 여성의 경우 **2**, 남성의 경우 **1**, 성별을 알 수 없는 경우 **0**. 이 예에서는 여성 10명, 남성 16명, 성별이 알려지지 않은 2명의 명단이 포함되어 있다.

   ![성별 값 2, 1, 0에 대해 10, 16, 2를 보여 주는 데이터 미리 보기.](assets/query_editor_agregat_04.png)
