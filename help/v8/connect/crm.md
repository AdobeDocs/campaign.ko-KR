---
title: Campaign 및 CRM을 사용한 작업
description: Campaign 및 CRM으로 작업하는 방법을 알아봅니다
feature: Salesforce Integration, Microsoft CRM Integration
role: Admin, User
level: Beginner
exl-id: c2d34ee9-4427-48e7-a8cf-0ae02a801d50
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/gYGdySWZC1j2VkvAkL9rVBes7iQvRkRjNjm-dvFsHBM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '383'
ht-degree: 10%
---
# CRM을 Campaign과 연결 {#gs-crm}

>[!BEGINSHADEBOX]

**이 페이지에서:** 모든 채널에서 CRM 데이터를 활성화할 수 있도록 커넥터를 사용하여 Adobe Campaign을 CRM에 연결하고 데이터를 전용 워크플로우 활동과 동기화하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign은 Adobe Campaign 플랫폼을 타사 시스템에 연결하는 다양한 CRM 커넥터를 제공합니다. 이러한 CRM 커넥터를 사용하면 연락처, 계정, 구매 등을 동기화할 수 있습니다. 또한 다양한 타사 및 비즈니스 애플리케이션과 사용자의 애플리케이션을 손쉽게 통합할 수 있습니다.

이러한 커넥터를 사용하면 빠르고 간편하게 데이터를 통합할 수 있습니다. Adobe Campaign에서는 CRM에서 사용할 수 있는 테이블을 수집하고 선택하는 전용 도우미를 제공합니다. 이렇게 하면 시스템 전체에서 항상 데이터가 최신 상태로 유지되도록 양방향 동기화를 보장합니다.

주요 이점은 다음과 같습니다.

* 영업 및 마케팅 간의 일관된 메시징: CRM과 Adobe Campaign의 통합을 통해 고객 insight에 대한 액세스 권한과 이메일 마케팅 내역을 모두 활용하여 고객에게 동일한 일관된 메시지를 공유할 수 있습니다.

* 모든 잠재 고객 및 고객 데이터에 대한 전체적인 보기: Adobe Campaign을 CRM과 통합하여 CRM 시스템 내에서 각 연락처의 이메일 마케팅 내역을 공유하고 액세스할 수 있습니다.

* 모든 채널에서 CRM 데이터 활성화: Adobe Campaign에 동기화된 연락처 데이터를 사용하여 모바일 푸시, 인앱, 이메일 또는 DM을 포함하여 Campaign을 사용하는 모든 온라인 또는 오프라인 채널에서 커뮤니케이션을 보낼 수 있습니다.


>[!NOTE]
>
>이 기능은 **CRM 커넥터** 전용 패키지를 통해 Adobe Campaign에서 사용할 수 있습니다.

## 호환 시스템 {#compatible-crm-systems-and-limitations}

지원되는 CRM 및 버전은 Campaign [호환성 매트릭스](../start/compatibility-matrix.md)에 자세히 설명되어 있습니다.

>[!CAUTION]
>
> Campaign CRM 커넥터는 보안 URL(https)에서만 작동합니다.

## 구현 단계 {#crm-implementation-steps}

[Campaign 및 Microsoft Dynamics과 작업](ac-ms-dyn.md)에서 Campaign과 Microsoft Dynamics을 연결하는 단계별 절차에 대해 알아봅니다.

[Campaign 및 SFDC 작업](ac-sfdc.md)에서 Campaign 및 Salesforce.com을 연결하는 단계별 절차에 대해 알아봅니다.

Adobe Campaign과 CRM 간의 데이터 동기화는 전용 워크플로우 활동을 통해 수행됩니다. 워크플로우를 빌드하여 Campaign과 CRM 간의 동기화를 자동화합니다. Microsoft Dynamics을 통해 연락처를 가져오고, 기존 Adobe Campaign 데이터와 동기화하고, 중복된 연락처를 삭제한 다음 Adobe Campaign 데이터베이스를 업데이트하는 워크플로우를 만들 수 있습니다. [CRM 커넥터 데이터 동기화](crm-data-sync.md)에서 자세히 알아보세요.
