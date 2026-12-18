---
title: 대상 매핑 작업
description: 대상 매핑을 사용하고 만드는 방법을 알아봅니다
feature: Audiences, Profiles
role: User, Developer
level: Beginner, Intermediate
exl-id: 5256fc15-1878-4064-9c75-7876a3826b83
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ArJJi775HkzlpPOu-SoKg8UTcYTperTC1ySmXrHHpJg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '484'
ht-degree: 4%
---
# 대상 매핑 작업{#gs-target-mappings}

>[!BEGINSHADEBOX]

**이 페이지에서:** 사용자 지정 받는 사람 테이블 또는 다른 필터링 차원에서 게재를 타깃팅할 수 있도록 기본 제공 대상 매핑을 검토하고 사용자 지정 대상 매핑을 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

기본적으로 전자 메일 및 SMS 게재 템플릿은 **[!UICONTROL Recipients]**&#x200B;을(를) 대상으로 합니다. 따라서 대상 매핑은 **nms:recipient** 테이블의 필드를 사용합니다.

푸시 알림의 경우 기본 대상 매핑은 수신자 테이블에 연결된 **구독자 응용 프로그램(nms:appSubscriptionRcp)**&#x200B;입니다.

게재에 다른 타겟 매핑을 사용하거나 새 타겟 매핑을 만들 수 있습니다.

## 기본 제공 대상 매핑 {#ootb-mappings}

Adobe Campaign에는 다음과 같은 기본 제공 대상 매핑이 포함되어 있습니다.

| 이름 | 사용 대상 | 스키마 |
|---|---|---|
| 수신자 | 수신자에게 게재(기본 제공 수신자 테이블) | nms:recipient |
| 방문자 | 참조(바이럴 마케팅)를 통해 프로필이 수집된 방문자에게 제공합니다. | nms:visitor |
| 구독 | 뉴스레터 등 정보 서비스를 구독한 수신자에게 게재 | nms:subscription |
| 방문자 구독 | 정보 서비스를 구독한 방문자에게 게재 | nms:visitorSub |
| 연산자 | Adobe Campaign 운영자에게 게재 | nms:operator |
| 외부 파일 | 게재에 필요한 모든 정보가 포함된 파일을 통해 게재 | 연결된 스키마 없음, 입력된 대상 없음 |
| 구독자 애플리케이션 | 애플리케이션을 구독한 수신자에게 게재 | nms:appSubscriptionRcp |


## 대상 매핑 만들기 {#new-mapping}

대상 매핑을 생성할 수도 있습니다. 다음과 같은 경우 사용자 정의 대상 매핑을 추가해야 할 수 있습니다.

* 사용자 지정 수신자 테이블을 사용하면
* 대상 매핑 화면에서 기본 제공 타겟팅 차원과 다른 필터링 차원을 구성합니다.

[기본 받는 사람 테이블 변경](../dev/custom-recipient.md)에서 사용자 지정 받는 사람 테이블에 대해 자세히 알아보세요.

Adobe Campaign 대상 매핑 생성 마법사는 사용자 지정 대상 매핑을 사용하는 데 필요한 모든 스키마를 만드는 데 도움이 됩니다.

1. Adobe Campaign 탐색기에서 **[!UICONTROL Administration]** `>` **[!UICONTROL Campaign Management]** `>` **[!UICONTROL Target mappings]**(으)로 이동합니다.

1. 새 타겟 매핑을 만들고 사용자 지정 스키마를 타겟팅 차원으로 선택합니다.

   ![레이블 클라이언트 및 타깃팅 차원 계약을 사용하여 새 대상 매핑 마법사의 타깃팅 차원 단계를 선택합니다.](assets/new-target-mapping.png)


1. 성, 이름, 이메일, 주소 등 프로필 정보가 저장된 필드를 나타냅니다.

   ![주소 양식 편집 단계. 여기서 전자 메일과 같은 각 게재 주소 필드는 새 차원의 필드에 연결됩니다.](assets/wf_new_mapping_define_join.png)

1. 쉽게 식별할 수 있도록 확장 스키마의 접미사를 포함하여 정보 저장소에 대한 매개 변수를 지정합니다.

   ![네임스페이스, 확장 스키마의 접미사 및 제외 및 메시지를 저장하는 제외 옵션을 사용하는 저장소 단계입니다.](assets/wf_new_mapping_define_names.png)

   메시지(**broadlog**)와 함께 제외(**excludelog**)를 저장할지 또는 별도의 테이블에 저장할지 선택할 수 있습니다.

   이 게재 매핑(**trackinglog**)에 대한 추적을 관리할지 여부를 선택할 수도 있습니다.

1. 그런 다음 고려할 확장을 선택합니다. 확장 유형은 Campaign 설정 및 추가 기능에 따라 다릅니다.

   ![오퍼 엔진에서 제안에 대한 저장소 스키마 생성 옵션을 사용하여 확장 단계를 수행합니다.](assets/wf_new_mapping_define_extensions.png)

   **[!UICONTROL Save]** 단추를 클릭하여 게재 매핑 만들기를 시작합니다. 연결된 모든 테이블은 선택한 매개 변수를 기반으로 자동으로 만들어집니다.
