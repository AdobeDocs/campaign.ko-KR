---
title: Campaign 및 Adobe Experience Cloud 트리거를 사용한 작업
description: Campaign 및 Adobe Experience Cloud 트리거를 사용하여 작업하는 방법을 알아봅니다
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 6%
---
# Campaign 및 Experience Cloud 트리거 작업

>[!BEGINSHADEBOX]

**이 페이지에서:** 트리거 아키텍처 및 필수 구성 요소를 검토한 다음 OAuth 프로젝트를 만들고, 해당 자격 증명을 Adobe Campaign에 추가하고, 사용자 작업 직후 마케팅 작업을 실행할 수 있도록 파이프라인을 구성하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

>[!NOTE]
>
>Managed Cloud Services 사용자는 Campaign을 사용하여 Experience Cloud 트리거를 구현하려면 [Adobe에 문의](../start/campaign-faq-comprehensive.md#support)하십시오. 이 기능은 제품의 일부로 기본 제공되지 않습니다.

Experience Cloud 트리거 를 사용하여 파이프라인을 사용하여 Adobe Campaign과 Adobe Analytics 간에 데이터를 연결할 수 있습니다. 파이프라인은 사용자의 작업 또는 트리거를 웹 사이트에서 검색합니다. 장바구니 포기는 트리거의 예입니다. 트리거는 거의 실시간으로 이메일을 보내기 위해 Adobe Campaign에서 처리됩니다.

트리거는 사용자 작업 후 짧은 시간 내에 마케팅 작업을 실행합니다. 일반적인 응답 시간은 1시간 미만입니다. 트리거는 구성이 최소한이고 서드파티가 관련이 없기 때문에 더 애자일 통합을 허용합니다. 또한 마케팅 활동의 성능에 영향을 주지 않고 대량 트래픽을 지원합니다. 예를 들어 통합은 시간당 백만 개의 트리거를 처리할 수 있습니다.

[Experience Cloud 트리거 만들기](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html?lang=ko){target="_blank"}와(과) 중요한 소비자 행동을 식별, 정의 및 모니터링하는 방법을 알아봅니다.

## 트리거 아키텍처 {#triggers-architecture}

파이프라인된 프로세스는 항상 Adobe Campaign 마케팅 서버에서 실행됩니다. 파이프라인에 연결하고 이벤트를 검색한 다음 즉시 처리합니다.

![](assets/triggers_2.png)

파이프라인된 프로세스는 인증 서비스를 사용하여 Adobe CX Enterprise에 로그인하고 개인 키를 전송합니다. 인증 서비스가 토큰을 반환합니다. 토큰을 사용하여 이벤트를 검색할 때 인증합니다.

## 필수 구성 요소 {#adobe-io-prerequisites}

이 구현을 시작하기 전에 다음 사항이 있는지 확인하십시오.

* 올바른 **조직 식별자**: 조직 ID는 Adobe CX Enterprise 내의 고유 식별자이며, 예를 들어 방문자 ID 서비스 및 IMS SSO(Single Sign-On)에 사용됩니다. [자세히 알아보기](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=ko){target="_blank"}
* 조직에 대한 **개발자 액세스**. 조직의 시스템 관리자는 트리거와 연결된 Adobe Analytics 제품의 `Analytics - {tenantID}` 제품 프로필에 대한 개발자 액세스 권한을 제공하려면 **단일 제품 프로필에 개발자 추가** 절차(이 페이지의 [설명](https://helpx.adobe.com/kr/enterprise/using/manage-developers.html){target="_blank"})를 따라야 합니다.

## 구현 단계 {#implement}

Campaign 및 Experience Cloud 트리거를 구현하려면 OAuth 프로젝트를 만들고 Adobe Campaign에서 해당 자격 증명을 추가하고 파이프라인을 구성합니다. 구성 단계는 [파이프라인 구성](../integrations/configuring-pipeline.md)에 자세히 설명되어 있습니다.
