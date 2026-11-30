---
product: campaign
title: 보고서 관리
description: 보고서 관리
feature: Reporting, Configuration
version: Campaign v8, Campaign Classic v7
role: Developer
exl-id: 68908664-3cf6-4a6c-a327-c7f059c27aa3
TQID: 'https://experienceleague.adobe.com/LA4v5oODC9n5K2Ttox9SF7lwcGQOU7IDEvL1P4Sls-4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: a7d19cbea494f72fbde74a2de74edd1598ed1a05
workflow-type: tm+mt
source-wordcount: '152'
ht-degree: 3%
---
# 보고서 관리{#managing-reports}



기본 Adobe Campaign 수신자(nm:recipient 또는 스키마 연결된)에 특정한 스키마를 기반으로 하는 보고서는 사용자 지정 테이블 및 대상 매핑을 통해 연결된 테이블의 데이터를 고려하기 위해 다시 개발해야 합니다([대상 매핑](target-mapping.md) 섹션 참조).

새 보고서를 만들려면 [사용자 지정 보고서를 만드는 주요 단계](../reporting/custom-reports.md)를 참조하세요.

경우에 따라 이러한 테이블에만 해당하는 새 큐브를 배치해야 합니다. 큐브는 [큐브로 시작](../reporting/gs-cubes.md)에 자세히 설명되어 있습니다.

다음 보고서가 관련됩니다.

* **[!UICONTROL Recent proposition tracking]**(recentPropositions): 실시간 제안 추적입니다.
* **[!UICONTROL Breakdown of opens]**(opensByUserAgent): 사용자 소프트웨어에 따라 분류되어 열립니다.
* **[!UICONTROL Statistics of the sharing activities]**(forwardActivities): 기간당 공유 활동, 열기 및 구독을 분석합니다.
* **[!UICONTROL Tracking indicators]**(mobileAppDeliveryFeedback): 모바일 애플리케이션에서 게재에 대한 지표를 추적합니다.
* **[!UICONTROL Offer analysis]**(offerAnalysis): 날짜 및 채널당 오퍼 분석입니다.
* **[!UICONTROL Reactivity rate]**(mobileAppDistribution): 최신 게재에 대한 반응성 비율입니다.
* **[!UICONTROL Breakdown of subscriptions]**(mobileAppDistribution): 모바일 애플리케이션당 활성 구독 분류입니다.
