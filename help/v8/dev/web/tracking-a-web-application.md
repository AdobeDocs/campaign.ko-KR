---
product: campaign
title: 웹 애플리케이션에서 방문 수 추적
description: 웹 애플리케이션에서 방문 수 추적
feature: Web Apps, Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: 07bd36ce-c701-4998-974f-81fd4fac22a0
TQID: 'https://experienceleague.adobe.com/TtUrQKKVdMc4ZttsgFG9ly8hTCdqCnb3bMm2Tn3E6ww'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 3%
---
# 웹 애플리케이션에서 방문 수 추적{#tracking-a-web-application}

>[!BEGINSHADEBOX]

**이 페이지에서:** 여러 탐색 경로를 정의하고 성공을 평가할 수 있도록 추적 태그를 사용하여 방문을 추적하고, 트래픽 소스를 식별하며, Digital Content Editor로 디자인된 페이지에 태그를 삽입하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign에서는 추적 태그를 삽입하여 웹 애플리케이션 페이지에서 방문을 추적하고 측정할 수 있습니다. 이 기능은 모든 웹 애플리케이션 유형(양식, 웹 페이지 등)에 사용할 수 있습니다.

따라서 여러 탐색 경로를 정의하고 성공을 평가할 수 있습니다. 그런 다음 복구된 데이터를 각 애플리케이션의 보고서에서 사용할 수 있습니다.

이 버전에 포함된 주요 개선 사항은 다음과 같습니다.

* 탐색 경로 정의(예: 구매, 구독, 반환 등)를 간소화하기 위해 여러 추적 태그를 동일한 페이지에 삽입할 수 있습니다.
* 웹 애플리케이션 대시보드에서 여러 페이지의 탐색 경로 및 추적 태그 보기

  ![각 페이지의 전환 경로 및 추적 태그 단계를 나열하는 추적 태그 섹션이 있는 웹 응용 프로그램 대시보드](assets/trackers_1.png)

* 전체 추적 보고서를 생성하고 있습니다.

  ![총 방문 횟수, 고유 방문자 수, 전환율, 바운스 비율 및 방문 횟수를 포함한 추적 태그 분석 보고서](assets/trackers_5.png)

  주요 지표는 다음과 같습니다.

  * **전환율**: 탐색 경로의 모든 단계를 표시한 사용자 수입니다.
  * **바운스 비율**: 첫 번째 단계만 표시한 사람 수
  * **전환 funnel**: 각 단계 간 손실률입니다.

  또한 **Sector** 유형 차트는 해당 소스에 따라 모집단을 표시합니다.

## 트래픽 소스 식별 {#identifying-the-traffic-source}

웹 애플리케이션에 액세스할 때 방문자의 출처를 식별하는 데 두 가지 다른 모드를 사용할 수 있습니다.

1. 웹 애플리케이션 페이지에 대한 액세스 권한을 부여하기 위해 특정 게재 보내기: 이 경우 트래픽 소스는 이 게재입니다.
1. 웹 애플리케이션을 전용 트래픽 소스에 연결: 이 경우 외부 &#39;트래픽 소스&#39; 유형 게재여야 합니다. 웹 애플리케이션 속성이나 대상 매핑에서 선택할 수 있습니다.

   ![트래픽 소스 필드가 웹 게재로 설정된 웹 응용 프로그램 속성의 고급 매개 변수 대화 상자](assets/trackers_6.png)

웹 애플리케이션에서 트래픽 소스를 식별하기 위해 Adobe Campaign은 다음 정보를 지속적으로 찾습니다.

1. 소스 게재 식별자(존재하는 경우)(nlId 쿠키),
1. 웹 애플리케이션 속성에 정의된 외부 게재 식별자(있는 경우)
1. 대상 매핑에 정의된 외부 게재 식별자(있는 경우).

>[!NOTE]
>
>Campaign을 설치할 때 배포 마법사에서 옵션을 활성화한 경우에만 익명 추적을 사용할 수 있습니다.

## DCE(디지털 콘텐츠 편집기)로 디자인된 웹 애플리케이션 {#web-applications-designed-with-digital-content-editor--dce-}

HTML 콘텐츠 편집기(**DCE(디지털 콘텐츠 편집기)**)를 사용하여 웹 응용 프로그램을 만들면 추적 태그가 편집기의 **[!UICONTROL Properties]** 탭에서 삽입됩니다. DCE(디지털 콘텐츠 편집기)에 대한 자세한 내용은 [Campaign HTML 편집기 시작](about-campaign-html-editor.md)을 참조하세요.

![추적 태그에 구독, 전환 또는 업데이트와 같은 목표가 지정되는 DCE 페이지 속성 탭](assets/trackers_2.png)

웹 인터페이스를 사용하는 경우 페이지 속성에서 추적 태그를 삽입해야 합니다.

![단계 및 대상 작업과 함께 각 태그를 나열하는 페이지 대화 상자의 속성, 태그 추적 탭](assets/trackers_3.png)

**[!UICONTROL Display blocks]** 아이콘을 사용하면 페이지에 대해 정의된 추적 태그 수를 볼 수 있습니다.

![페이지에 있는 2개의 추적 태그를 나타내는 도구 설명이 있는 웹 편집기의 블록 표시 아이콘](assets/trackers_4.png)
