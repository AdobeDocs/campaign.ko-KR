---
title: AI 작업
description: Adobe Coworker 및 Campaign MCP 서버를 사용하여 자연어로 Adobe Campaign v8 인스턴스를 탐색, 빌드 및 모니터링하는 방법을 알아봅니다
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
hide: true
exl-id: 8d7645bf-1896-4175-b42a-b9ee9a159cc9
version: Campaign v8
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 06ccaba3943f1d60fe27b2000d45bee19e5c0372
workflow-type: tm+mt
source-wordcount: '544'
ht-degree: 0%
---
# AI 작업 {#ai-features}

>[!BEGINSHADEBOX]

**이 페이지에서:** Adobe Coworker가 Adobe Campaign v8에서 작동하는 방식에 대한 개요를 확인하고 기술, 프롬프트 및 보호 기능에 대해 자세히 알아볼 수 있는 위치를 찾으십시오.

>[!ENDSHADEBOX]

Adobe Campaign v8은 Campaign MCP 서버를 통해 Adobe Coworker에 연결합니다. 쿼리를 작성하거나 폴더를 한 번에 한 단계씩 탐색하는 대신 필요한 내용을 일상적인 언어로 설명합니다. 동료는 실제 Campaign 오브젝트를 찾아 빌드하고, 확인하고, 보고하며, 변경하기 전에 승인을 요청합니다.

>[!AVAILABILITY]
>
>동료 기술은 **Adobe Campaign v8**&#x200B;에만 사용할 수 있습니다. Campaign Classic v7 및 Campaign Standard은 지원되지 않습니다.

## 동료 기본 정보 {#about-cx-coworker}

Coworker는 비즈니스 애플리케이션과 통합되어 Adobe 애플리케이션 전반에서 고객 경험 및 마케팅 워크플로우를 자동화하고 보다 효율적으로 작업할 수 있는 Adobe의 대화형 경험입니다. 수동 구성 단계를 한 번에 하나씩 실행하는 대신 비즈니스 목표를 자연어로 설명하고 동료가 작업을 계획, 실행 및 검증합니다.

## 작동 방법 {#how-it-works}

Campaign MCP 서버는 Coworker를 Adobe Campaign v8 인스턴스에 직접 연결합니다.

1. 질문을 하거나 일상적인 언어로 작업을 묘사합니다.
1. 동료가 Campaign MCP 서버에 요청을 보내면 안전한 Campaign 동작으로 바뀝니다.
1. Campaign MCP 서버는 Campaign v8 인스턴스에서 이러한 작업을 실행하고 결과를 Coworker에 반환합니다.

Adobe 로그인 및 고유한 Campaign 권한을 사용하여 모든 항목이 고유한 인스턴스에서 실행됩니다.

## Campaign v8용 동료 기술 {#cx-coworker-skills}

Coworker는 Adobe Campaign v8에서 캠페인, 워크플로우 및 게재 검색, 워크플로우 빌드 및 모니터링, 게재 만들기 및 업데이트, 에셋 관리, 성과 보고서 가져오기 및 데이터 모델 탐색을 수행하는 기술을 제공합니다. [Campaign v8에 대한 모든 동료 기술 보기](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.


## 동료 액세스 {#access-coworker}

Coworker는 Campaign 웹 사용자 인터페이스에서 Adobe Campaign v8에 사용할 수 있습니다. Campaign 클라이언트 콘솔에서는 사용할 수 없습니다. 다음 두 가지 방법으로 액세스할 수 있습니다.

* **Campaign 웹에서 직접:** Campaign 웹의 상단 표시줄에 있는 **[!UICONTROL Ask Coworker]** 아이콘을 클릭합니다. Coworker는 인터페이스 오른쪽에 있는 패널에서 열리므로 작업 중인 페이지를 벗어나지 않고 질문을 할 수 있습니다.
* **Coworker 응용 프로그램에서:** Adobe CX Enterprise의 **[!UICONTROL Quick access]** 섹션 또는 응용 프로그램 메뉴에서 Coworker를 엽니다. 동료는 대화 기록, 아티팩트 및 사용자 지정과 함께 전체 페이지 경험으로 열립니다.

두 옵션 모두 동일한 Campaign v8 스킬에 액세스할 수 있습니다. 단계별 지침, 스크린샷 및 두 옵션의 비교에 대해서는 [Campaign 웹에서 AI로 작업](https://experienceleague.adobe.com/en/docs/campaign-web/v8/start/ai-features#access-coworker){target="_blank"}을 참조하십시오.

## 자세히 알아보기 {#learn-more}

* [Campaign 웹에서 AI로 작업](https://experienceleague.adobe.com/en/docs/campaign-web/v8/start/ai-features){target="_blank"} - Coworker에 액세스하는 방법, 자세한 기술, 제안 프롬프트, 보호 기능 및 FAQ.
* [동료 채팅 사용 사례: Campaign v8](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} — 모든 Campaign v8 기술, 도구 및 샘플 프롬프트.
* [동료 채팅 시작](https://experienceleague.adobe.com/ko/docs/coworker/content/chat/ui-guide){target="_blank"} - 동료 채팅에 액세스하고 탐색하는 방법, 각 경험을 사용할 수 있는 위치.
