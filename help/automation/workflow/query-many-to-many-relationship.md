---
product: campaign
title: 다대다 관계를 사용하여 쿼리
description: 다대다 관계를 사용하여 쿼리를 수행하는 방법에 대해 알아봅니다
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: c320054d-7f67-4b12-aaa7-785945bf0c18
TQID: 'https://experienceleague.adobe.com/BnWR5Pz41h-CeMuyGKXKBmhRHGcuSShWerJpOWAN7W0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '583'
ht-degree: 0%
---
# 다대다 관계를 사용하여 쿼리 {#querying-using-a-many-to-many-relationship}

>[!BEGINSHADEBOX]

**이 페이지에서:** 연산자로 존재하지 않는 컬렉션 요소를 필터링하고, 이름을 대문자로 전환하고, 정의된 기간 동안 추적 로그가 없는 프로필을 추출할 수 있도록 계산된 필드를 추가하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

이 예제에서는 지난 7일 동안 연락을 하지 않은 수신자를 복구하려고 합니다. 이 쿼리는 모든 게재와 관련이 있습니다.

이 예에서는 컬렉션 요소(또는 주황색 노드) 선택과 관련된 필터를 구성하는 방법도 보여 줍니다. 컬렉션 요소는 **[!UICONTROL Field to select]** 창에서 사용할 수 있습니다.

* 어떤 테이블을 선택해야 합니까?

  수신자 테이블(**nms:recipient**)

* 출력 열에 대해 선택할 필드

  기본 키, 성, 이름 및 이메일

* 정보가 필터링되는 기준

  오늘 7일 전까지 거슬러 올라가는 수신자의 게재 로그 기준

다음 단계를 적용합니다.

1. 제네릭 쿼리 편집기를 열고 받는 사람 테이블 **[!UICONTROL (nms:recipient)]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL Data to extract]** 창에서 **[!UICONTROL Primary key]**, **[!UICONTROL First name]**, **[!UICONTROL Last name]** 및 **[!UICONTROL Email]**&#x200B;을(를) 선택합니다.

   ![기본 키, 이름, 성 및 전자 메일이 출력 열로 나열된 추출 창에 대한 데이터](assets/query_editor_nveau_33.png)

1. 정렬 창에서 이름을 알파벳순으로 정렬합니다.

   ![성 열에 대해 정렬 옵션이 예로 설정된 정렬 창](assets/query_editor_nveau_34.png)

1. **[!UICONTROL Data filtering]** 창에서 **[!UICONTROL Filtering conditions]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL Target element]** 창에서 지난 7일 동안 추적 로그가 없는 프로필을 추출하기 위한 필터링 조건은 두 단계로 구성됩니다. 선택해야 하는 요소는 다대다 링크입니다.

   * 첫 번째 **[!UICONTROL Value]** 열에 대한 **[!UICONTROL Recipient delivery logs (broadlog)]** 컬렉션 요소(주황색 노드)를 선택하여 시작합니다.

     ![받는 사람 게재 로그(broadLog) 수집 요소가 선택된 창을 선택할 필드](assets/query_editor_nveau_67.png)

     **[!UICONTROL do not exist as]** 연산자를 선택하십시오. 이 행에서 두 번째 값을 선택할 필요는 없습니다.

   * 두 번째 필터링 조건의 콘텐츠는 첫 번째 필터링 조건에 따라 달라집니다. **[!UICONTROL Event date]** 필드는 이 테이블에 대한 링크가 있으므로 **[!UICONTROL Recipient delivery logs]** 테이블에서 직접 제공됩니다.

     ![이벤트 날짜(@eventDate)가 강조 표시된 수신자 게재 로그 필드를 나열하는 창을 선택하는 필드](assets/query_editor_nveau_36.png)

     **[!UICONTROL greater than or equal to]** 연산자로 **[!UICONTROL Event date]**&#x200B;을(를) 선택하십시오. **[!UICONTROL DaysAgo (7)]** 값을 선택합니다. 이렇게 하려면 **[!UICONTROL Value]** 필드에서 **[!UICONTROL Edit expression]**&#x200B;을(를) 클릭합니다. **[!UICONTROL Formula type]** 창에서 **[!UICONTROL Process on dates]** 및 **[!UICONTROL Current date minus n days]**&#x200B;을(를) 선택하고 &quot;7&quot;을(를) 값으로 지정합니다.

     ![날짜 및 현재 날짜에서 n일을 뺀 프로세스가 설정된 수식 유형 창](assets/query_editor_nveau_37.png)

     필터 조건이 구성되었습니다.

     ![필터가 있는 대상 요소 창: 7일 전 또는 그 이후의 이벤트 날짜와 같은 게재 로그가 없습니다](assets/query_editor_nveau_38.png)

1. **[!UICONTROL Data formatting]** 창에서 성을 대문자로 전환합니다. **[!UICONTROL Transformation]** 열에서 **[!UICONTROL Last name]** 줄을 클릭하고 드롭다운 메뉴에서 **[!UICONTROL Switch to upper case]**&#x200B;을(를) 선택합니다.

   ![성, 대문자로 전환 옵션이 강조 표시된 데이터 서식 창](assets/query_editor_nveau_39.png)

1. **[!UICONTROL Add a calculated field]** 함수를 사용하여 데이터 미리 보기 창에 열을 삽입합니다.

   이 예제에서는 수신자의 이름과 성이 포함된 계산된 필드를 단일 열에 추가합니다. **[!UICONTROL Add a calculated field]** 함수를 클릭합니다. **[!UICONTROL Export calculated field definition]** 창에서 레이블 및 내부 이름을 입력하고 **[!UICONTROL JavaScript Expression]** 유형을 선택합니다. 그런 다음 다음 다음 표현식을 입력합니다.

   ```
   var rep = source._firstName+" - "+source._lastName
   return rep
   ```

   ![두 필드를 연결하는 스크립트가 있는 이름 - 성 열에 대한 JavaScript 식 편집기](assets/query_editor_nveau_40.png)

   **[!UICONTROL OK]**&#x200B;을(를) 클릭합니다. **[!UICONTROL Data formatting]** 창이 구성되었습니다.

   계산된 필드를 추가하는 방법에 대한 자세한 내용은 이 섹션 을 참조하십시오.

1. 결과는 **[!UICONTROL Data preview]** 창에 표시됩니다. 지난 7일 동안 연락을 하지 않은 수신자는 알파벳순으로 표시됩니다. 이름은 대문자로 표시되고 이름과 성이 있는 열이 생성됩니다.

   ![이름 - 성 열이 추가된 수신자를 나열하는 데이터 미리 보기 창](assets/query_editor_nveau_41.png)
