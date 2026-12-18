---
title: Campaign 및 Adobe Analytics 작업
description: Campaign과 Analytics를 통합하는 방법을 알아봅니다
feature: Analytics Integration, Reporting
role: Admin, User
level: Beginner
exl-id: 11370fb6-e192-4626-944e-b80a7496e50d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/AdMAot4jNWYNIbQVxEYvvodsffQ-kc405Dk8D5FwHFk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1873'
ht-degree: 43%
---
# Campaign 및 Adobe Analytics 작업 {#ac-aa}

>[!BEGINSHADEBOX]

**이 페이지에서:** 보고서 세트, 전환 변수, 성공 이벤트 및 Adobe Analytics의 분류 세트를 만든 다음 이메일 캠페인 지표와 특성을 Adobe Analytics에 보낼 수 있도록 Campaign 외부 계정을 구성하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Campaign과 Analytics를 통합하도록 Adobe Analytics을 구성할 수 있습니다.

이 통합을 통해 Adobe Campaign과 Adobe Analytics은 **Web Analytics 커넥터** 추가 기능을 통해 상호 작용할 수 있습니다. 이 통합은 Adobe Campaign에서 게재한 이메일 캠페인의 지표와 특성을 Adobe Analytics으로 보냅니다.

>[!NOTE]
>
>Managed Cloud Services 사용자는 [Adobe에 문의](../start/campaign-faq-comprehensive.md#support)하여 [!DNL Adobe CX Enterprise] 서비스 및 솔루션에 Campaign을 연결합니다. Web Analytics 커넥터 추가 기능은 전용 패키지를 통해 환경에 설치해야 합니다.

Adobe Campaign에는 Adobe Analytics 커넥터를 사용하여 인터넷 대상자를 측정하는 방법(웹 분석)이 있습니다. Adobe Campaign은 웹 분석 도구를 통해 지표와 캠페인 속성을 Analytics에 전달할 수 있습니다.

각 도구의 동작 둘레는 다음과 같습니다.

* **Adobe Analytics**&#x200B;은(는) Adobe Campaign으로 시작한 이메일 캠페인을 표시합니다.

* **Adobe Campaign**&#x200B;에서 지표 및 캠페인 특성을 커넥터로 보내면 커넥터가 이 특성을 웹 분석 도구에 전달합니다


>[!CAUTION]
>
>Adobe Analytics 커넥터는 트랜잭션 메시지(메시지 센터)와 호환되지 않습니다.

Campaign-Analytics 연결을 설정하려면 다음 작업을 수행해야 합니다.

1. [Adobe Analytics에서 보고서 세트 만들기](#report-suite-analytics)
1. [전환 변수 및 성공 이벤트 구성](#configure-conversion-success)
1. [분류 세트 만들기](#create-classification-set)
1. [Adobe Campaign에서 외부 계정 구성](#external-account-ac)

## Analytics 보고서 세트 만들기 {#report-suite-analytics}

[!DNL Adobe Analytics]에서 **[!UICONTROL Report suite]**&#x200B;을(를) 만들려면 아래 단계를 수행하십시오.

1. [!DNL Adobe Analytics]에서 **[!UICONTROL Admin tab]**&#x200B;을 선택한 다음 **[!UICONTROL All admin]**&#x200B;를 클릭합니다.

   ![모든 관리자가 강조 표시된 Adobe Analytics 관리 메뉴](assets/analytics_connnector_1.png)

1. **[!UICONTROL Report suites]**&#x200B;을(를) 클릭합니다.

   보고서 세트 링크가 강조 표시된 Adobe Analytics의 ![관리 페이지](assets/analytics_connnector_2.png)

1. **[!UICONTROL Report suite manager]** 페이지에서 **[!UICONTROL Create new]**&#x200B;를 클릭한 다음 **[!UICONTROL Report suite]**&#x200B;를 클릭합니다.

   **[!UICONTROL Report suite]** 만들기에 대한 자세한 절차는 [Adobe Analytics 설명서](https://experienceleague.adobe.com/ko/docs/analytics/admin/admin-tools/manage-report-suites/c-new-report-suite/t-create-a-report-suite#prerequisites){target="_blank"}를 참조하세요.

   ![새 메뉴 만들기 및 보고서 세트 옵션이 열려 있는 보고서 세트 관리자](assets/analytics_connnector_3.png)

1. 템플릿을 선택합니다.

1. 다음 정보로 새 보고서 세트를 구성합니다.

   * **[!UICONTROL Report Suite ID]**
   * **[!UICONTROL Site Title]**
   * **[!UICONTROL Time Zone]**
   * **[!UICONTROL Go Live Date]**
   * **[!UICONTROL Estimated Page Views Per Day]**

   ![ID, 사이트 제목, 표준 시간대, 라이브 날짜 및 페이지 보기로 새 보고서 세트 양식을 구성하세요](assets/analytics_connnector_4.png)

1. 구성된 경우 **[!UICONTROL Create report suite]**&#x200B;를 클릭합니다.

## 전환 변수 및 성공 이벤트 구성 {#configure-conversion-success}

**[!UICONTROL Report suite]**&#x200B;를 작성한 후 다음과 같이 **[!UICONTROL Conversion variables]** 및 **[!UICONTROL Success events]**&#x200B;를 구성해야 합니다.

1. 이전에 구성한 **[!UICONTROL Report suite]**&#x200B;를 선택합니다.

1. **[!UICONTROL Edit settings]** 버튼에서, **[!UICONTROL Conversion]** > **[!UICONTROL Conversion variables]**&#x200B;를 선택합니다.

   ![전환 > 전환 변수가 강조 표시된 설정 편집 메뉴](assets/analytics_connnector_5.png)

1. 이메일 캠페인의 영향을 측정하는 데 필요한 식별자, 즉, 내부 캠페인 이름(cid) 및 iNmsBroadlog(bid) 테이블 ID를 만들려면 **[!UICONTROL Add new]**&#x200B;를 클릭합니다.

   **[!UICONTROL Conversion variables]**&#x200B;을(를) 편집하는 방법에 대해 알아보려면 이 [Adobe Analytics 설명서](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/t-conversion-variables-admin.html?lang=ko#admin-tools){target="_blank"}를 참조하세요.

   ![Campaign ID가 지정된 eVar 5와 Broadlog ID가 지정된 eVar 6이 있는 전환 변수 목록](assets/analytics_connnector_6.png)

1. 완료하면 **[!UICONTROL Save]**&#x200B;을 클릭합니다.

1. 그런 다음 **[!UICONTROL Success events]**&#x200B;을(를) 만들려면 **[!UICONTROL Edit settings]** 버튼에서 **[!UICONTROL Conversion]** > **[!UICONTROL Success events]**&#x200B;을(를) 선택합니다.

   ![전환 > 성공 이벤트가 강조 표시된 설정 편집 메뉴](assets/analytics_connnector_7.png)

1. **[!UICONTROL Add new]**&#x200B;을(를) 클릭하여 다음 **[!UICONTROL Success events]**&#x200B;을(를) 구성합니다.

   * **[!UICONTROL Clicked]**
   * **[!UICONTROL Opened]**
   * **[!UICONTROL Person clicks]**
   * **[!UICONTROL Processed]**
   * **[!UICONTROL Scheduled]**
   * **[!UICONTROL Sent]**
   * **[!UICONTROL Total bounces]**
   * **[!UICONTROL Unique Clicks]**
   * **[!UICONTROL Unique Opens]**
   * **[!UICONTROL Unsubscribed]**

   **[!UICONTROL Success events]**&#x200B;을(를) 구성하는 방법에 대해 알아보려면 이 [Adobe Analytics 설명서](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/conversion-variables/success-event.html?lang=ko)를 참조하세요.

   ![이벤트 7~16이 활성화된 사용자 지정 성공 이벤트 목록: 클릭됨, 열림, 전송됨, 가입 해지됨](assets/analytics_connnector_8.png)

1. 완료하면 **[!UICONTROL Save]**&#x200B;을 클릭합니다.

## 분류 세트 만들기 {#create-classification-set}

Adobe Analytics 2.0 API로 마이그레이션했으므로 Campaign에서 외부 계정을 구성하기 전에 Adobe Analytics에서 **[!UICONTROL Classification set]**&#x200B;을(를) 만들어야 합니다. 이 분류 세트는 방금 만든 전환 변수(내부 캠페인 이름)를 보고서 세트에 연결하므로 다음 단계에서 외부 계정을 구성할 때 Campaign에서 자동으로 검색하여 사용할 수 있습니다.

분류 세트를 만들려면:

1. [!DNL Adobe Analytics] 상단 메뉴 모음에서 **[!UICONTROL Components]** > **[!UICONTROL Classification sets]**&#x200B;을(를) 선택한 다음 **[!UICONTROL New]**&#x200B;을(를) 클릭합니다.

   분류 집합이 강조 표시된 ![Adobe Analytics 구성 요소 메뉴](assets/analytics_connnector_16.png)

1. **[!UICONTROL Add New Classification Set]** 대화 상자에서:

   ![이름, 기본 유형, 알림 및 보고서 세트 구독이 포함된 새 분류 세트 추가 대화 상자](assets/analytics_connnector_17.png)

   * 분류 집합에 대한 **[!UICONTROL Name]**&#x200B;을(를) 입력하십시오.
   * **[!UICONTROL Type]**&#x200B;을(를) **[!UICONTROL Primary]**(으)로 설정합니다.
   * **[!UICONTROL Job notifications]**&#x200B;에서 분류 세트 작업의 성공 또는 실패에 대한 알림을 받을 사용자를 선택하고 해당 전자 메일 주소를 제공합니다.
   * **[!UICONTROL Subscriptions]**&#x200B;에서 이전 단계에서 내부 캠페인 이름에 대해 만든 보고서 세트와 전환 변수를 선택합니다.

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

분류 세트에 대한 자세한 내용은 [Adobe Analytics 설명서](https://experienceleague.adobe.com/ko/docs/analytics/components/classifications/sets/create-set){target="_blank"}를 참조하세요.

보고서 세트, 전환 변수, 성공 이벤트 및 분류 세트가 구성되면 Adobe Campaign에서 **[!UICONTROL External accounts]**&#x200B;을(를) 구성해야 합니다.

## Campaign 외부 계정 구성 {#external-account-ac}

이제 두 솔루션 간에 동기화를 활성화하려면 Adobe Campaign에서 **[!UICONTROL Web Analytics]** 외부 계정을 구성해야 합니다.

외부 계정을 구성할 때 **[!UICONTROL Report suite]**, **[!UICONTROL Conversion variables]** 또는 **[!UICONTROL Success events]** 중 하나가 표시되지 않으면 사용자와 연결된 **[!UICONTROL Product profile]**&#x200B;에서 새로 만든 이 구성 요소에 대한 권한이 누락되었음을 의미합니다.

자세한 내용은 [Adobe Analytics용 제품 프로필](https://experienceleague.adobe.com/docs/analytics/admin/admin-console/permissions/product-profile.html?lang=ko#product-profile-admins){target="_blank"} 페이지를 참조하십시오.

1. Adobe Campaign 탐색기 트리의 **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External accounts]** 폴더로 이동한 다음 **[!UICONTROL New]**&#x200B;을(를) 클릭합니다.

   ![Campaign Explorer의 새 단추가 표시된 외부 계정 목록](assets/analytics_connnector_9.png)

1. 드롭다운 목록을 사용하여 **[!UICONTROL Web Analytics]** 유형과 **[!UICONTROL Adobe Analytics]**&#x200B;을(를) **[!UICONTROL Integration]** 드롭다운에서 선택합니다.

   ![웹 분석 유형 및 Adobe Analytics 통합을 사용하는 새 외부 계정, 링크 구성](assets/analytics_connnector_10.png)

1. **[!UICONTROL Integration]** 드롭다운 옆에 있는 **[!UICONTROL Configure]** 을(를) 클릭합니다.

1. **[!UICONTROL Configure Analytics integration]** 창에서 앞서 만든 보고서 세트 중 다음 정보를 제공하는 세트와 외부 계정을 매핑합니다.

   * **[!UICONTROL E-Mail]**
   * **[!UICONTROL IMS Org]**
   * **[!UICONTROL Analytics Company]**
   * **[!UICONTROL Report Suite]**


1. **[!UICONTROL eVars]** 카테고리에서 [!DNL Adobe Analytics]에 구성된 두 **[!UICONTROL Conversion variables]**&#x200B;을(를) 매핑합니다.

   >[!NOTE]
   >
   >캠페인 ID 및 Broadlog ID 필드는 랜딩 페이지의 JavaScript 또는 처리 규칙을 통해 수집됩니다. [처리 규칙에 대해 자세히 알아보기](https://experienceleague.adobe.com/ko/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)

   ![Adobe Analytics 탭 매핑 보고서 세트, eVar 및 성공 이벤트와 통합 구성](assets/analytics_connnector_11.png)

1. **[!UICONTROL Events]** 카테고리에서 [!DNL Adobe Analytics]에 구성된 10개의 **[!UICONTROL Success events]**&#x200B;을(를) 매핑합니다.

1. 구성을 완료하면 **[!UICONTROL Submit]** 을(를) 클릭합니다. Adobe Campaign은 매핑된 Analytics **[!UICONTROL Report Suite]**&#x200B;에 **[!UICONTROL Data source]**, **[!UICONTROL Calculated metrics]**, **[!UICONTROL Remarketing segments]** 및 **[!UICONTROL Classifications]**&#x200B;을(를) 만듭니다.

   [!DNL Adobe Analytics]와(과) Adobe Campaign 간의 동기화가 완료되면 창을 닫을 수 있습니다.

1. 설정은 **[!UICONTROL Configure Analytics integration]** 창의 **[!UICONTROL Data Settings]** 탭에서 볼 수 있습니다.

   **[!UICONTROL Sync]** 버튼을 사용하면 [!DNL Adobe Campaign]이(가) [!DNL Adobe Analytics]에서 수행한 이름 변경 사항을 동기화합니다. 구성 요소가 [!DNL Adobe Analytics]에서 삭제되면 구성 요소는 [!DNL Adobe Campaign]에서 취소되거나 **을 찾을 수 없음** 메시지와 함께 표시됩니다.

   ![통합 eVar, 이벤트 및 분류를 나열하는 데이터 설정 탭(동기화 단추 포함)](assets/analytics_connnector_12.png)

   >[!NOTE]
   >
   > 이 Campaign v8 버전에서는 세그먼트를 추가하거나 제거할 수 없습니다.

1. **[!UICONTROL External account]**&#x200B;에서 **[!UICONTROL Enrich the formula...]** 링크를 클릭하여 URL 계산 공식을 변경해서 웹 분석 도구 통합 정보(캠페인 ID)와 활동을 추적해야 하는 사이트의 도메인을 지정합니다.

   ![수식 강화 링크가 강조 표시된 외부 계정](assets/analytics_connnector_13.png)

1. 사이트의 도메인 이름을 지정합니다.

   ![도메인 필드가 있는 추적된 URL 대화 상자에 대한 계산 수식 보강](assets/analytics_connnector_14.png)

1. **[!UICONTROL Next]**&#x200B;을(를) 클릭하고 도메인 이름이 저장되었는지 확인합니다.

   ![수식 옵션 오버로드 및 추적 스크립트가 있는 계산 수식 편집기](assets/analytics_connnector_15.png)

1. 필요한 경우 계산 공식에 과부하를 걸 수 있습니다. 이렇게 하려면 상자를 선택하고 창에서 바로 공식을 편집합니다.

   >[!IMPORTANT]
   >
   >이 구성 모드는 전문가 사용자용으로 예약되어 있습니다. 이 수식에 오류가 발생하면 이메일 게재가 중지될 수 있습니다.

1. **[!UICONTROL Advanced]** 탭에서는 더 많은 기술 설정을 구성하거나 수정할 수 있습니다.

   * **[!UICONTROL Lifespan]**: 기술 워크플로우로 Adobe Campaign에서 웹 이벤트가 복구되는 지연 시간(일)을 지정할 수 있도록 해줍니다. 기본값: 180일.
   * **[!UICONTROL Persistence]**: 모든 웹 이벤트(예: 구매)가 리마케팅 캠페인에 귀속될 수 있는 기간을 지정할 수 있도록 해줍니다. 기본값: 7일.

>[!NOTE]
>
>여러 대상자 측정 도구를 사용하는 경우 외부 계정을 만들 때 **[!UICONTROL Partners]** 드롭다운 목록에서 **[!UICONTROL Other]**&#x200B;을(를) 선택할 수 있습니다. 게재 속성에서 하나의 외부 계정만 참조할 수 있습니다.따라서 Adobe에서 기대하는 매개 변수와 사용된 다른 모든 측정 도구를 추가하여 추적된 URL의 공식을 조정해야 합니다.

## 웹 분석 프로세스의 기술 워크플로우 {#technical-workflows-of-web-analytics-processes}

Adobe Campaign과 Adobe Analytics 간의 데이터 교환은 백그라운드 작업으로 실행되는 기술 워크플로우에서 처리합니다.

이 워크플로는 **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** > **[!UICONTROL Web analytics process]** 폴더 아래의 Campaign 탐색기 트리에서 사용할 수 있습니다.

![신호, 델타 계산 및 표시기 전송 단계를 사용하는 웹 분석 프로세스 기술 워크플로우](assets/webanalytics_workflows.png)

**[!UICONTROL Sending of indicators and campaign attributes]** 워크플로를 사용하면 Adobe Analytics Connector를 사용하여 Adobe Campaign을 통해 [!DNL CX Enterprise]&#x200B;(으)로 이메일 캠페인 지표를 보낼 수 있습니다. 이 워크플로는 매일 오전 4시에 트리거되며 데이터를 Analytics에 전송하는 데 24시간이 걸릴 수 있습니다.

이 워크플로를 다시 시작하지 않아야 합니다. 그렇지 않으면 Analytics 결과를 왜곡할 수 있는 모든 이전 데이터가 다시 전송됩니다.

관련 지표는 다음과 같습니다.

* **[!UICONTROL Messages to deliver]** (@toDeliver)
* **[!UICONTROL Processed]** (@processed)
* **[!UICONTROL Success]** (@success)
* **[!UICONTROL Total count of opens]** (@totalRecipientOpen)
* **[!UICONTROL Recipients who have opened]** (@recipientOpen)
* **[!UICONTROL Total number of recipients who clicked]** (@totalRecipientClick)
* **[!UICONTROL People who clicked]** (@personClick)
* **[!UICONTROL Number of distinct clicks]** (@recipientClick)
* **[!UICONTROL Opt-Out]** (@optOut)
* **[!UICONTROL Errors]** (@error)

>[!NOTE]
>
>전송된 데이터는 지표 데이터에서 음수 값을 초래할 수 있는 마지막 스냅샷을 기반으로 하는 델타입니다.

전송된 속성은 다음과 같습니다.

* **[!UICONTROL Internal name]** (@internalName)
* **[!UICONTROL Label]** (@label)
* **[!UICONTROL Label]** (operation/@label): **Campaign** 패키지가 설치된 경우에만
* **[!UICONTROL Nature]** (operation/@nature): **Campaign** 패키지가 설치된 경우에만
* **[!UICONTROL Tag 1]** (webAnalytics/@tag1)
* **[!UICONTROL Tag 2]** (webAnalytics/@tag2)
* **[!UICONTROL Tag 3]** (webAnalytics/@tag3)
* **[!UICONTROL Contact date]** (scheduling/@contactDate)

## 게재 추적 {#tracking-deliveries-in-adobe-campaign}

Adobe Campaign에서 게재를 보낸 후 [!DNL CX Enterprise]에서 사이트에서 활동을 추적할 수 있게 하려면 게재 속성에서 일치하는 커넥터를 참조해야 합니다. 그렇게 하려면 다음 단계를 적용합니다.

1. 추적할 캠페인 게재를 엽니다.

   ![게재 속성 단추에 대한 화살표가 있는 캠페인 워크플로우의 전자 메일 게재](assets/webanalytics_delivery_properties_003.png)

1. 게재 속성을 엽니다.
1. **[!UICONTROL Web Analytics]** 탭으로 이동하여 이전에 만든 외부 계정을 선택합니다. [Adobe Campaign에서 외부 계정 구성](#external-account-ac)을 참조하세요.

   ![Adobe Analytics 통합을 보여 주는 Web Analytics 계정 목록이 있는 게재 속성 Web Analytics 탭](assets/webanalytics_delivery_properties_002.png)

1. 이제 Adobe Analytics에서 게재를 보내고 보고서에 액세스할 수 있습니다.


## 리마케팅 캠페인 만들기 {#create-a-re-marketing-campaign}

리마케팅 캠페인을 준비하려면 리마케팅 유형 캠페인에 사용할 게재 템플릿을 만들면 됩니다. 그런 다음 리마케팅 캠페인을 구성하고 세그먼트에 연결합니다. 각 세그먼트에는 다른 리마케팅 캠페인이 있어야 합니다.

Adobe Campaign이 초기 캠페인으로 타겟팅된 사람의 동작을 분석하는 세그먼트 복구를 완료하면 리마케팅 캠페인이 자동으로 시작됩니다. 구매하지 않고 장바구니 포기 또는 제품 보기를 하는 경우, 사이트 탐색으로 구매를 완료할 수 있도록 관련 수신자에게 게재가 전송됩니다.

Adobe Campaign은 캠페인을 준비하기 위해 사용하거나 기반으로 사용할 수 있는 개인화된 게재 템플릿을 제공합니다.

1. **[!UICONTROL Explorer]**&#x200B;에서, Adobe Campaign 트리의 **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]** 폴더로 이동합니다.
1. **[!UICONTROL Email delivery (re-marketing)]** 템플릿 또는 Adobe Campaign에서 제공하는 리마케팅 템플릿 예제를 복제합니다.
1. 필요에 따라 템플릿을 개인화하고 저장합니다.
1. 새 캠페인을 만들고 드롭다운 목록에서 **[!UICONTROL Re-marketing campaign]** 템플릿을 선택합니다.
1. **[!UICONTROL Configure...]** 링크를 클릭하여 캠페인에 연결된 세그먼트 및 게재 템플릿을 지정합니다.
1. Analytics e[외부 계정](#external-account-ac) 및 관련 세그먼트를 선택하십시오.
1. 이 리마케팅 캠페인에 사용할 게재 템플릿을 선택한 다음 **[!UICONTROL Finish]**&#x200B;을(를) 클릭하여 창을 닫습니다.
1. **[!UICONTROL OK]**&#x200B;을 클릭하여 캠페인 창을 닫습니다.

**[!UICONTROL Re-marketing efficiency]** 보고서는 글로벌 보고서 페이지를 통해 액세스합니다. 이 보고서는 Adobe Campaign 리마케팅 캠페인 이후 장바구니 포기 수와 관련하여 전환된(즉, 어떤 것을 구매한) 연락처 수를 볼 수 있도록 해줍니다. 전환율은 주, 월 또는 Adobe Campaign과 Adobe Analytics 간의 동기화 시작 이후별로 계산됩니다.

**관련 항목**

* [Campaign - Experience Cloud 트리거 통합](ac-triggers.md)
