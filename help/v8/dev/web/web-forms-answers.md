---
product: campaign
title: 웹 양식 답변
description: 웹 양식 답변
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 5d48bb27-1884-47f1-acb7-dff5113565bc
TQID: 'https://experienceleague.adobe.com/WPVKOgF2ilspLhbrTd-s6x8MEX254boeoSzJsgZVaTE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1107'
ht-degree: 0%
---
# 웹 양식 답변{#web-forms-answers}

>[!BEGINSHADEBOX]

**이 페이지에서:** 데이터베이스 필드 또는 로컬 변수에 답변을 저장하고, 필드 및 레이블에 수집된 정보를 다시 사용하고, 페이지 간에 양식 데이터를 사용할 수 있도록 저장 상자로 답변을 저장하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

## 응답 스토리지 필드 {#response-storage-fields}

양식에 대한 답변은 데이터베이스의 필드 또는 일시적으로 로컬 변수에 저장할 수 있습니다. 답변을 위한 저장 모드는 필드 생성 중에 선택됩니다. **[!UICONTROL Edit storage...]** 링크를 통해 편집할 수 있습니다.

양식의 각 입력 필드에 대해 다음 저장소 옵션을 사용할 수 있습니다.

![저장소 편집 링크와 받는 사람 및 변수 편집 옵션을 보여 주는 저장소 대화 상자가 있는 성 입력 필드](assets/s_ncs_admin_survey_select_storage.png)

* **[!UICONTROL Edit a recipient]**

  데이터베이스의 필드를 선택할 수 있습니다. 사용자의 답변은 이 필드에 저장됩니다. 각 사용자에 대해 마지막으로 입력한 값만 저장됩니다. 프로필에 추가됩니다. [데이터베이스에 데이터 저장](#storing-data-in-the-database)을 참조하세요.

* **[!UICONTROL Variable]**

  데이터베이스에 정보를 저장하지 않으려면 변수를 사용할 수 있습니다. 로컬 변수는 업스트림으로 선언할 수 있습니다. [로컬 변수에 데이터 저장](#storing-data-in-a-local-variable)을 참조하세요.

### 데이터베이스에 데이터 저장 {#storing-data-in-the-database}

데이터베이스의 기존 필드에 데이터를 저장하려면 **[!UICONTROL Edit expression]** 아이콘을 클릭하고 사용 가능한 필드 목록에서 선택합니다.

![필드 선택기를 여는 편집 식이 있는 저장소 대화 상자입니다. 여기서 성(@lastName)이 선택됩니다.](assets/s_ncs_admin_survey_storage_type1.png)

>[!NOTE]
>
>기본 참조 문서는 **nms:recipient** 스키마입니다. 이 양식을 보거나 새 양식을 선택하려면 목록에서 양식을 선택하고 **[!UICONTROL Properties]** 단추를 클릭하십시오.

### 로컬 변수에 데이터 저장 {#storing-data-in-a-local-variable}

로컬 변수를 사용하면 데이터가 데이터베이스에 저장되지 않더라도 페이지나 다른 페이지에서 다시 사용할 수 있습니다. 예를 들어 필드를 표시하거나 메시지를 개인화하는 데 조건을 사용할 수 있습니다.

즉, 저장되지 않은 필드의 값을 사용하여 페이지에 옵션 그룹을 표시하는 권한을 부여할 수 있습니다. 아래 페이지에서 차량 유형은 데이터베이스에 저장되지 않습니다.

![저장 공간이 변수 typeV 및 저장소 편집 링크로 설정된 자동차 콤보 상자의 유형입니다.](assets/s_ncs_admin_survey_no_storage_variable.png)

드롭다운 상자를 만들 때 또는 **[!UICONTROL Edit storage...]** 링크를 통해 선택해야 하는 변수에 저장됩니다.

![변수 옵션과 자동차, 이동 트럭 및 개인용 자동차의 드롭다운 목록 유형이 포함된 저장 대화 상자.](assets/s_ncs_admin_survey_no_storage_variable2.png)

**[!UICONTROL Edit variables...]** 링크를 통해 기존 변수를 표시하고 새 변수를 만들 수 있습니다. 새 변수를 만들려면 **[!UICONTROL Add]** 단추를 클릭하십시오.

![자동차 에너지 레이블 및 이름이 있는 변수 목록 및 변수 편집 대화 상자에 텍스트를 입력하여 변수를 추가합니다.](assets/s_ncs_admin_survey_add_a_variable.png)

추가된 변수는 페이지의 입력 필드가 만들어질 때 로컬 변수 목록에서 사용할 수 있습니다.

>[!NOTE]
>
>각 양식에 대해 변수를 업스트림으로 만들 수 있습니다. 이렇게 하려면 양식을 선택하고 **[!UICONTROL Properties]** 단추를 클릭하십시오. **[!UICONTROL Variables]** 탭에는 양식의 로컬 변수가 포함되어 있습니다.

**컨디셔닝이 포함된 로컬 저장소 예**

위의 예에서는 가시성 조건에 표시된 대로 드롭다운 목록에서 **[!UICONTROL Private]** 옵션을 선택한 경우에만 개인 차량 관련 데이터가 포함된 컨테이너가 표시됩니다.

![개인용 자동차 컨테이너 가시성 조건: 개인용 자동차 유형과 같은 자동차 유형](assets/s_ncs_admin_survey_add_a_condition.png)

사용자가 개인 차량을 선택하면 웹 양식에서 다음 옵션을 제공합니다.

![차량 예약 양식 페이지에서 선택, 축소, 중간 및 표준으로 차량 유형 드롭다운 목록을 표시합니다.](assets/s_ncs_admin_survey_no_storage_conda.png)

Professional 옵션을 선택하면 가시성 조건으로 표현된 대로 상용차 관련 데이터를 담는 컨테이너가 표시됩니다.

![트럭/밴 컨테이너 가시성 조건: 원본이 트럭과 같습니다.](assets/s_ncs_admin_survey_view_a_condition.png)

즉, 사용자가 상용 차량을 선택하면 양식에서 다음 옵션을 제공합니다.

![이동 트럭이 선택된 차량 예약 양식 및 클래스 드롭다운에 미니버스, 픽업, 화물차 및 20대 트럭이 나열됩니다.](assets/s_ncs_admin_survey_no_storage_condb.png)

## 수집된 정보 사용 {#using-collected-information}

각 양식에 대해 제공된 답변을 필드 또는 레이블에서 다시 사용할 수 있습니다. 다음 구문을 사용해야 합니다.

* 데이터베이스의 필드에 저장된 콘텐츠의 경우:

  ```html
  <%=ctx.recipient.@field name%
  ```

* 로컬 변수에 저장된 콘텐츠의 경우:

  ```html
  <%= ctx.vars.variable name %
  ```

* HTML 텍스트 필드에 저장된 콘텐츠의 경우:

  ```html
  <%== HTML field name %
  ```

  >[!NOTE]
  >
  >`<%=`자가 이스케이프 문자로 대체되는 다른 필드와 달리 HTML 콘텐츠는 `<%==` 구문을 사용하여 있는 그대로 저장됩니다.

## 웹 양식 답변 저장 중 {#saving-web-forms-answers}

양식의 페이지에 수집된 정보를 저장하려면 다이어그램에 저장소 상자를 배치해야 합니다.

![시작 페이지, 가입, 저장소 및 종료 활동이 있고 저장소 상자가 강조 표시된 웹 폼 다이어그램입니다.](assets/s_ncs_admin_survey_save_box.png)

이 상자를 사용하는 방법에는 두 가지가 있습니다.

* 전자 메일로 보낸 링크를 통해 웹 양식에 액세스한 경우 응용 프로그램에 액세스하는 사용자가 이미 데이터베이스에 있는 경우 **[!UICONTROL Update the preloaded record]** 옵션을 선택할 수 있습니다. 자세한 내용은 [전자 메일을 통해 양식 배달](publishing-a-web-form.md#delivering-a-form-via-email)을 참조하세요.

  이 경우 Adobe Campaign은 사용자 프로필의 암호화된 기본 키, Adobe Campaign에서 각 프로필에 할당한 고유 식별자를 사용합니다. 미리 로드 상자를 통해 미리 로드할 정보를 구성해야 합니다. 자세한 내용은 [양식 데이터 미리 로드](publishing-a-web-form.md#pre-loading-the-form-data)를 참조하세요.

  >[!CAUTION]
  >
  >이 옵션은 입력할 필드가 있는 경우 이메일 주소를 포함하여 사용자 데이터를 무시합니다. 새 프로필을 만드는 데 사용할 수 없으며 양식의 미리 로드 상자를 사용해야 합니다.

* 데이터베이스에서 수신자 데이터를 보강하려면 저장소 상자를 편집하고 조정 키를 선택합니다. 내부 사용(일반적으로 인트라넷 시스템)이나 예를 들어 새 프로필을 만드는 데 사용되는 양식의 경우 조정 필드를 선택할 수 있습니다. 이 상자는 웹 응용 프로그램의 여러 페이지에 사용되는 데이터베이스의 모든 필드를 제공합니다.

  ![받는 사람 필드와 검색 폴더 필드의 조정 옵션 트리가 있는 저장소 활동 대화 상자.](assets/s_ncs_admin_survey_save_box_edit.png)

기본적으로 데이터는 **[!UICONTROL Update or insertion]** 작업을 통해 데이터베이스로 가져옵니다. 데이터베이스에 있으면 요소가 업데이트됩니다(예: 선택한 뉴스레터 또는 입력한 전자 메일 주소). 존재하지 않는 경우 정보가 추가됩니다.

그러나 이 비헤이비어를 변경할 수 있습니다. 이렇게 하려면 요소의 루트를 선택하고 드롭다운 목록에서 수행할 작업을 선택합니다.

![저장소 활동 작업 목록: 조정만, 업데이트 또는 삽입, 삽입, 업데이트 및 삭제.](assets/s_ncs_admin_survey_save_operation.png)

조정을 위한 검색 폴더와 새 프로파일을 위한 생성 폴더를 선택할 수 있습니다. 이러한 필드가 비어 있으면 프로필이 검색되어 연산자의 기본 폴더에서 생성됩니다.

>[!NOTE]
>
>가능한 작업은 **[!UICONTROL Simple reconciliation]**, **[!UICONTROL Update or insertion]**, **[!UICONTROL Insertion]**, **[!UICONTROL Update]**, **[!UICONTROL Deletion]**&#x200B;입니다.\
>연산자의 기본 폴더는 연산자에 쓰기 권한이 있는 첫 번째 폴더입니다.\
>[이 섹션](https://experienceleague.adobe.com/ko/docs/campaign-classic/using/getting-started/permissions/access-management){target="_blank"}을 참조하십시오.
