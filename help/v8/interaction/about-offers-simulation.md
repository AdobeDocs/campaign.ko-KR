---
product: campaign
title: 오퍼 시뮬레이션 정보
description: 오퍼 시뮬레이션 정보
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
exl-id: facaa88e-1fa2-4189-9d8f-348aaef3e235
TQID: 'https://experienceleague.adobe.com/034-CFbQIFVm9QiSpDyRHlVsIrF46NSqKMwp-Gm3-mc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '400'
ht-degree: 2%
---
# 오퍼 시뮬레이션 정보{#about-offers-simulation}

>[!BEGINSHADEBOX]

**이 페이지에서:** 대상을 요청하거나 요청하지 않고 오퍼 제안을 테스트하고 구체화할 수 있도록 실행 설정, 범위 및 보고 축을 사용하여 시뮬레이션을 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**시뮬레이션** 모듈을 사용하면 제안을 수신자에게 보내기 전에 카테고리 또는 환경에 속한 오퍼의 배포를 테스트할 수 있습니다.

시뮬레이션은 오퍼에 이전에 적용된 컨텍스트 및 자격 규칙([오퍼 카탈로그 개요](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/offers/interaction-offer-catalog){target="_blank"}(Campaign v8 설명서) 참조)과 프레젠테이션 규칙([오퍼 프레젠테이션 관리](managing-offer-presentation.md) 참조)을 고려합니다. 시뮬레이션은 타겟팅된 수신자에게 영향을 주지 않으므로 실제로 오퍼를 사용하지 않거나 대상을 초과/요청하지 않고 오퍼 제안의 다양한 버전을 테스트하고 세분화할 수 있습니다.

오퍼를 시뮬레이션하는 방법을 알아보려면 아래 단계를 참조하십시오.

![비디오 재생](assets/how-to-video.png) 이 [비디오](https://helpx.adobe.com/campaign/classic/how-to/simulate-offer-in-acv6.html?playlist=/ccx/v1/collection/product/campaign/classic/segment/digital-marketers/explevel/intermediate/applaunch/introduction/collection.ccx.js&ref=helpx.adobe.com)도 볼 수 있습니다.

## 시뮬레이션을 만드는 주요 단계 {#main-steps-for-creating-a-simulation}

오퍼의 시뮬레이션을 실행하려면 다음 단계를 적용합니다.

1. **[!UICONTROL Profiles and Targets]** 탭에서 **[!UICONTROL Simulations]** 링크를 클릭한 다음 **[!UICONTROL Create]** 단추를 클릭합니다.

   템플릿, 레이블 및 폴더가 있는 새 오퍼 시뮬레이션 대화 상자를 여는 만들기 단추가 있는 ![시뮬레이션 목록](assets/offer_simulation_001.png)

1. 방금 만든 시뮬레이션을 저장하고 편집합니다.
1. **[!UICONTROL Edit]** 탭으로 이동하여 실행 설정을 지정하십시오.

   자세한 내용은 [실행 설정](execution-settings.md)을 참조하세요.

   ![시뮬레이션 일반 탭, 실행 설정: 낮은 작업 예약, SQL 로깅 및 우선 순위 목록](assets/offer_simulation_003.png)

   >[!NOTE]
   >
   >실행 설정은 Campaign과 상호 작용을 사용하는 경우에만 사용할 수 있습니다.

1. 시뮬레이션 범위를 지정합니다.

   자세한 내용은 [범위의 정의](simulation-scope.md#definition-of-the-scope)를 참조하세요.

   ![환경, 오퍼 공간, 연락 날짜, 제안 및 폴더 추천 대상이 있는 시뮬레이션 범위 탭](assets/offer_simulation_004.png)

1. 보고 축을 추가하여 **[!UICONTROL Offer distribution by rank]** 보고서를 개선하십시오(선택 사항).

   자세한 내용은 [보고 축 추가](simulation-scope.md#adding-reporting-axes)를 참조하세요.

   ![대상 및 오퍼에 보고 축이 있는 시뮬레이션 계산 탭 및 추가 단추](assets/offer_simulation_005.png)

1. 시뮬레이션 설정을 기록하려면 **[!UICONTROL Save]**&#x200B;을(를) 클릭하십시오.
1. 대시보드를 통해 시뮬레이션을 시작합니다.

   ![시뮬레이션 시작 단추가 강조 표시된 시뮬레이션 대시보드](assets/offer_simulation_006.png)

1. 시뮬레이션 결과를 확인하고 분석 보고서를 표시합니다.

   자세한 내용은 [시뮬레이션 추적](simulation-tracking.md)을 참조하세요.

   ![결과 탭 및 등급별 오퍼 분류 보고서(오퍼 순위 테이블 및 파이 차트 포함)](assets/offer_simulation_007.png)
