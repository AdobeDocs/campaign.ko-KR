---
product: campaign
title: 감사 추적
description: Campaign 감사 추적을 사용하여 인스턴스를 모니터링하는 방법 알아보기
feature: Audit Trail, Monitoring, Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 6a937575-42d4-4dc5-8168-43c25bb2cde6
TQID: 'https://experienceleague.adobe.com/0a5LrtW8EomSlw-mLwLTplBpEPovWLC-sXFdoSQYhV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cebd7cfa-b9fa-4d9f-a2ab-fce31f32c4a3
    internal-label: Audit trail
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '710'
ht-degree: 1%
---
# 감사 추적{#audit-trail}

>[!BEGINSHADEBOX]

**이 페이지에서:** 감사 추적에 액세스하고 엔터티에 대해 마지막으로 수정한 내용을 확인하고 특정 작업에 대해 활성화 또는 비활성화하여 데이터베이스의 공간을 절약하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign의 **[!UICONTROL Audit trail]** 기능은 인스턴스 내의 중요한 엔터티에 대한 모든 수정 사항의 세부 레코드를 제공합니다. 이는 일반적으로 인스턴스의 원활한 작업에 상당한 영향을 줍니다. 실시간 로그로 작동하면서 작업 및 이벤트가 발생할 때의 자세한 목록을 캡처합니다.

>[!NOTE]
>
>Adobe Campaign은 사용자 권한, 템플릿, 개인화 또는 캠페인 내에서 수행된 변경 사항을 감사하지 않습니다.\
>감사 추적은 인스턴스 관리자만 관리할 수 있습니다.

+++ 감사 추적 사용 가능한 엔터티에 대해 자세히 알아보기

* **스키마 감사 추적**: 스키마에 대한 변경 내용을 살펴보고 수정한 사람과 수정한 시기를 식별할 수 있습니다.

  스키마에 대한 자세한 내용은 이 [페이지](../dev/schemas.md)를 참조하세요.

* **워크플로 감사 추적**&#x200B;은(는) 다음을 포함하여 워크플로와 관련된 모든 작업을 추적합니다.

  * 시작
  * 일시 정지
  * 정지
  * 다시 시작
  * 정리 - 작업 삭제 내역과 같음
  * 시뮬레이션 모드에서 시작 작업과 동일한 시뮬레이션
  * 지금 실행 보류 중인 작업 실행과 같은 절전 모드 해제
  * 무조건 정지

  워크플로우에 대한 자세한 내용은 이 [페이지](../../automation/workflow/about-workflows.md)를 참조하세요.

  워크플로우를 모니터링하는 방법에 대한 자세한 내용은 [전용 섹션](../../automation/workflow/monitor-workflow-execution.md)을 참조하세요.

* **옵션 감사 추적**&#x200B;을 통해 활동 및 옵션에 대한 마지막 수정 사항을 확인할 수 있습니다.

  옵션에 대한 자세한 내용은 이 [페이지](https://experienceleague.adobe.com/en/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options)를 참조하세요.

* **게재 감사 추적**&#x200B;을 통해 활동 및 게재에 대한 마지막 수정 사항을 확인할 수 있습니다.

  게재에 대한 자세한 내용은 이 [페이지](../start/create-message.md)를 참조하세요.

* **외부 계정**&#x200B;을(를) 사용하면 기술 워크플로우 또는 캠페인 워크플로우와 같은 기술 프로세스에서 사용하는 외부 계정에 대한 수정 사항을 확인할 수 있습니다.

  외부 계정에 대한 자세한 내용은 이 [페이지](../config/external-accounts.md)를 참조하세요.

* **게재 매핑**&#x200B;을(를) 사용하면 활동 및 게재 매핑에 대한 최근 수정 사항을 모니터링할 수 있습니다.

  게재 매핑에 대한 자세한 내용은 이 [페이지](../audiences/target-mappings.md)를 참조하세요.

* **웹 응용 프로그램**&#x200B;을(를) 사용하면 입력 및 선택 필드가 있는 페이지를 만드는 데 사용되는 Campaign V8의 웹 폼에 대한 수정 사항을 확인할 수 있으며, 여기에는 데이터베이스의 데이터가 포함될 수 있습니다.

  웹 응용 프로그램에 대한 자세한 내용은 이 [페이지](../dev/webapps.md)를 참조하세요.

* **오퍼**&#x200B;를 사용하면 활동 및 오퍼에 대한 마지막 수정 사항을 확인할 수 있습니다.

  오퍼에 대한 자세한 내용은 이 [페이지](../interaction/interaction.md)를 참조하세요.

* **연산자**&#x200B;을(를) 사용하면 연산자의 활동 및 최근 수정 사항을 모니터링할 수 있습니다.

  연산자에 대한 자세한 내용은 이 [페이지](../interaction/interaction-operators.md)를 참조하세요.

+++

## 감사 추적 액세스 {#accessing-audit-trail}

인스턴스의 **[!UICONTROL Audit trail]**&#x200B;에 액세스하려면:

1. 인스턴스의 **[!UICONTROL Explorer]** 메뉴에 액세스합니다.

1. **[!UICONTROL Administration]** 메뉴에서 **[!UICONTROL Audit]**&#x200B;을(를) 선택한 다음 **[!UICONTROL Audit Trail]**&#x200B;을(를) 선택합니다.

   ![관리, 감사, 감사 추적이 선택된 탐색기 트리 및 감사된 엔터티 목록](assets/audit-trail-1.png)

1. 엔터티 목록과 함께 **[!UICONTROL Audit trail]** 창이 열립니다. Adobe Campaign은 다른 엔티티에 대한 만들기, 편집 및 삭제 작업을 감사합니다.

   마지막 수정 사항에 대해 자세히 알아보려면 엔티티 중 하나를 선택합니다.

1. **[!UICONTROL Audit entity]** 창은 다음과 같이 선택한 엔터티에 대한 자세한 정보를 제공합니다.

   * **[!UICONTROL Type]**: 워크플로, 옵션, 게재 또는 스키마.
   * **[!UICONTROL Entity]**: 활동의 내부 이름입니다.
   * **[!UICONTROL Modified by]**: 이 엔터티를 마지막으로 수정한 사람의 사용자 이름입니다.
   * **[!UICONTROL Action]**: 이 엔터티에서 마지막으로 수행한 작업(생성됨, 수정됨 또는 삭제됨)입니다.
   * **[!UICONTROL Modification date]**: 이 엔터티에서 마지막으로 수행한 작업의 날짜입니다.

   ![유형, 엔티티, 수정자, 작업 및 수정 날짜를 표시하는 감사 엔티티 세부 정보](assets/audit-trail-2.png)

>[!NOTE]
>
>기본적으로 **[!UICONTROL Audit logs]**&#x200B;에 대한 보존 기간은 180일로 설정됩니다. 이 값은 배포 마법사에서 수정할 수 있습니다.

## 감사 추적 활성화/비활성화 {#enable-disable-audit-trail}

감사 추적은 예를 들어 데이터베이스에 일부 공간을 저장하려는 경우 특정 활동에 대해 쉽게 활성화하거나 비활성화할 수 있습니다.

방법은 다음과 같습니다.

1. 인스턴스의 **[!UICONTROL Explorer]** 메뉴에 액세스합니다.

1. **[!UICONTROL Administration]** 메뉴에서 **[!UICONTROL Platform]**&#x200B;을(를) 선택한 다음 **[!UICONTROL Options]**&#x200B;을(를) 선택합니다.

1. 활성화/비활성화하려는 엔티티에 따라 다음 옵션 중 하나를 선택합니다.

   * 워크플로우의 경우: **[!UICONTROL XtkAudit_Workflows]**
   * 스키마의 경우: **[!UICONTROL XtkAudit_DataSchema]**
   * 옵션: **[!UICONTROL XtkAudit_Option]**
   * 게재용: **[!UICONTROL XtkAudit_Delivery]**
   * 외부 계정: **[!UICONTROL XtkAudit_ExtAccount]**
   * 게재 매핑용: **[!UICONTROL XtkAudit_DeliveryMapping]**
   * 웹 응용 프로그램: **[!UICONTROL XtkAudit_WebApp]**
   * 오퍼: **[!UICONTROL XtkAudit_Offer]**
   * 연산자: **[!UICONTROL XtkAudit_Operator]**
   * 모든 엔터티: **[!UICONTROL XtkAudit_Enable_All]**

   ![관리 아래의 옵션 목록, XtkAudit_Delivery 옵션이 선택된 XtkAudit_에서 플랫폼이 필터링됨](assets/audit-trail-3.png)

1. 엔터티를 활성화하려면 **[!UICONTROL Value]**&#x200B;을(를) 1로 변경하고, 비활성화하려면 0으로 변경합니다.

   ![값(정수) 필드가 1로 설정된 XtkAudit_Delivery 옵션을 사용하여 감사 추적을 사용하도록 설정합니다](assets/audit-trail-4.png)

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.
