---
title: 기본 수신자 테이블 변경
description: 사용자 지정 수신자 테이블을 사용하는 방법을 알아봅니다
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 2%
---
# 사용자 정의 수신자 테이블 사용{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**이 페이지에서:** Campaign 데이터베이스에 대한 업데이트 스트림, 인스턴스 구성 방법, 적용되는 권장 사항 및 제한 사항을 방지할 수 있도록 사용자 지정 받는 사람 테이블을 사용하는 시기를 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign에는 **nmsRecipient**&#x200B;라는 기본 제공 프로필 테이블이 있습니다. 이 테이블에는 쉽게 확장할 수 있는 사전 정의된 필드와 테이블이 여러 개 있습니다. [기본 제공 프로필 테이블](datamodel.md#ootb-profiles)에서 이 테이블에 대해 자세히 알아보세요.

기본 제공 테이블 확장은 유연성을 제공하지만 일부 사용하지 않는 필드 또는 링크를 제거할 수는 없습니다. 따라서 데이터 모델이 Campaign 기본 제공 수신자 테이블 구조와 크게 다르거나 프로필이 많은 경우 사용자 지정 수신자 테이블을 사용하는 것이 좋습니다.  그러나 이 방법은 구현 시 특정 예방 조치가 필요합니다.

사용자 지정(또는 외부) 수신자 테이블을 사용하면 Campaign에서 외부 데이터베이스의 데이터를 게재에 대한 프로필 세트로 처리할 수 있습니다. 이를 통해 다음을 수행할 수 있습니다.

* Campaign 데이터베이스에서 업데이트 스트림을 사용하지 마십시오. 이 테이블의 데이터는 이 테이블을 호스팅하는 데이터베이스 엔진을 통해 직접 업데이트할 수 있습니다.
* 기존 데이터베이스에서 작동하는 프로세스는 변경하지 않고 그대로 둡니다.
* 비표준 구조의 프로필 데이터베이스를 사용하고 단일 인스턴스를 사용하여 다양한 구조의 다양한 테이블에 저장된 프로필에 전달합니다.
* Campaign 데이터베이스를 업데이트할 때 변경 또는 유지 관리를 피하십시오.
* 대부분의 필드가 필요하지 않거나 데이터베이스 모델이 수신자에 중점을 두지 않으면 기본 제공 수신자 테이블을 사용하지 마십시오. 프로필이 많으면 필드가 적은 표도 더 효율적입니다.

이 절에서 제시하는 자료를 이해하기 위해서는 화면과 스키마 디자인의 원리에 대한 숙지가 필요하다.

## 인스턴스 구성 {#configure-custom-recipient}

다음 페이지에서는 Campaign에서 테이블을 매핑하는 주요 사항, 테이블을 기반으로 게재를 실행하는 데 적용할 구성 및 내장 수신자 테이블에서 사용할 수 있는 것과 같은 실용적인 인터페이스를 쿼리하는 사용자에게 제공하는 방법에 대해 설명합니다.

* [스키마 특성](../configuration/schema-characteristics.md)
* [대상 매핑](../configuration/target-mapping.md)
* [인터페이스 구성](../configuration/configuring-the-interface.md)
* [시드 주소](../configuration/seed-addresses.md)
* [필터 만들기](../configuration/creating-filters.md)
* [워크플로우를 사용하여 프로필 목록 만들기](../configuration/creating-a-profile-list-with-a-workflow.md)
* [워크플로우 관리](../configuration/managing-workflows.md)
* [보고서 관리](../configuration/managing-reports.md)

## 권장 사항 및 제한 사항 {#recommendations-and-limitations}

사용자 지정 수신자 테이블을 사용하는 데에는 다음과 같은 제한 사항이 있습니다.

* Campaign은 동일한 브로드로그 및/또는 trackinglog 스키마에 연결된 타겟팅 스키마라고 하는 여러 수신자 스키마를 지원하지 않습니다. 그렇지 않으면 이후 데이터 조정에 예외 항목이 발생할 수 있습니다.

  아래 그래픽에서는 각 사용자 지정 수신자 스키마에 대한 필수 관계 구조를 자세히 설명합니다.

  ![](assets/custom_recipient_limitation.png)

  권장 사항:

  * **[!UICONTROL nms:BroadLogRcp]** 및 **[!UICONTROL nms:TrackingLogRcp]** 스키마를 기본 제공 **[!UICONTROL nms:Recipientschema]**&#x200B;에 전용으로 사용 중입니다. 이러한 두 로그 테이블은 추가 사용자 지정 수신자 테이블에 연결하면 안 됩니다.
  * 각 새 사용자 정의 수신자 스키마에 대한 전용 사용자 정의 브로드로그 및 추적 로그 스키마를 정의합니다. 대상 매핑을 설정할 때 자동으로 이 작업을 수행할 수 있습니다. [대상 매핑](../configuration/target-mapping.md)을 참조하세요.

* 제품에 제공되는 표준 **[!UICONTROL Services and Subscriptions]**&#x200B;을(를) 사용할 수 없습니다. 따라서 [이 섹션](../start/subscriptions.md)에 자세히 설명된 전체 작업은 적용할 수 없습니다.

* **[!UICONTROL visitor]** 테이블이 있는 링크가 작동하지 않습니다. **[!UICONTROL Social Marketing]** 모듈을 사용하려면 올바른 테이블을 참조하도록 저장소 단계를 구성해야 합니다. 마찬가지로 참조 함수를 사용할 때는 표준 초기 메시지 전송 템플릿을 조정해야 합니다.

* 목록에 프로필을 수동으로 추가할 수 없습니다. 따라서 [이 섹션](../audiences/create-audiences.md)에 설명된 프로시저는 추가 구성이 없으면 적용할 수 없습니다.

  >[!NOTE]
  >
  >워크플로우를 사용하여 수신자 목록을 만들 수 있습니다. [워크플로우를 사용하여 프로필 목록 만들기](../configuration/creating-a-profile-list-with-a-workflow.md)를 참조하십시오.

또한 다양한 기본 구성에서 사용되는 기본값을 확인합니다. 사용하는 기능에 따라 몇 가지 수정을 수행해야 합니다. 예제:

* 특정 표준 보고서, 특히 **상호 작용** 및 **모바일 응용 프로그램**&#x200B;에서 제공하는 보고서를 다시 개발해야 합니다. [보고서 관리](../configuration/managing-reports.md)를 참조하세요.
* 특정 워크플로우 활동의 기본 구성은 표준 수신자 테이블(**[!UICONTROL nms:recipient]**)을 참조합니다. 외부 수신자 테이블을 사용할 때 이러한 구성을 변경합니다. [워크플로 관리](../configuration/managing-workflows.md)를 참조하십시오.
* 표준 **[!UICONTROL Unsubscription link]** 개인화 블록을 조정해야 합니다.
* 표준 게재 템플릿의 대상 매핑을 수정해야 합니다.
* V4 양식은 외부 수신자 테이블과 호환되지 않습니다. 웹 애플리케이션을 사용해야 합니다.