---
product: campaign
title: 유형화 규칙 적용
description: 유형화 규칙을 적용하는 방법 알아보기
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 4ec3bbe1-fc4c-4b1e-989c-f4dcf8ee8d5e
TQID: 'https://experienceleague.adobe.com/CqL2-BL-DuUY2-tMG4WD-ih3YJw0u3BuIkcL4HavFlg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: e3de776affbaac06f235dce8e03e6bdabbcfcd8a
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 7%
---
# 유형화 규칙 적용{#applying-rules}

>[!BEGINSHADEBOX]

**이 페이지에서:** 게재 유형화를 적용하고, 규칙의 적용 필드를 제한하고, 계산 빈도를 조정하여 데이터베이스를 오버로드하는 불필요한 일일 다시 계산을 방지하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

## 게재에 유형화 적용 {#apply-a-typology-to-a-delivery}

생성한 유형화 규칙을 적용하려면 유형화에 유형화를 연결한 다음 게재에서 이 유형화를 참조하십시오.

이렇게 하려면 아래 단계를 수행합니다.

1. 캠페인 유형화를 만듭니다.

   유형화는 Campaign 탐색기의 **[!UICONTROL Administration > Campaign Management > Typology management]** > **[!UICONTROL Typologies]** 폴더를 통해 액세스합니다.

1. **[!UICONTROL Rules]** 탭으로 이동하여 **[!UICONTROL Add]** 버튼을 클릭하고 이 유형화에 적용할 규칙을 선택합니다.

   ![선택할 유형화 규칙이 나열된 [추가] 단추 및 [규칙 추가] 대화 상자가 있는 유형화 규칙 탭](assets/campaign_opt_pressure_sample_1_6.png)

1. 유형화 저장: 기존 유형화 목록에 추가됨.
1. 규칙을 적용할 게재를 엽니다.
1. 게재 속성을 찾아 **[!UICONTROL Typology]** 탭을 엽니다.
1. 드롭다운 목록에서 유형을 선택합니다.

   ![게재 속성, 유형화 탭(클라이언트/잠재 고객 압력을 나열하는 유형화 드롭다운 포함)](assets/campaign_opt_pressure_sample_1_7.png)

   >[!NOTE]
   >
   >이 템플릿을 사용하여 만든 모든 게재에 자동으로 적용되도록 게재 템플릿에서 유형화를 정의할 수 있습니다.

## 애플리케이션 조건 정의 {#define-application-conditions}

필요에 따라 규칙의 적용 필드를 제한할 수 있습니다(제어 규칙 제외).

연결된 특정 게재 또는 게재 대상 중 특정 수신자만 관련되도록 유형화 규칙을 구성할 수 있습니다.

규칙의 응용 프로그램 조건을 정의하려면 **[!UICONTROL General]** 탭에서 **[!UICONTROL Edit the rule application conditions...]** 링크를 클릭합니다.

그런 다음 [쿼리 편집기](../../v8/start/query-editor.md)를 사용하여 필터링 조건을 정의합니다. 다음 예에서 용량 규칙은 레이블에 &#39;offer&#39;라는 단어가 포함된 게재 또는 2013년 4월 1일 전에 생성된 게재에만 관련됩니다.

레이블에 대한 응용 프로그램 조건 쿼리가 있는 ![용량 규칙 일반 탭에 오퍼 및 생성 날짜가 포함됨](assets/campaign_opt_create_capacity_criterion.png)

>[!NOTE]
>
>필터링 규칙의 경우 필터링 기준의 적용 조건을 선택할 수 있습니다. 적용 조건은 게재 또는 게재 아웃라인에 따라 달라질 수 있습니다. [자세히 알아보기](filtering-rules.md#condition-a-filtering-rule).

## 계산 빈도 조정 {#adjust-calculation-frequency}

중재 작업은 매일 밤 데이터베이스 정리 워크플로우를 통해 자동으로 다시 실행됩니다. 그러나 이 기간 이후에는 값을 저장할 수 있습니다.

실제로 어떤 계산은 매일 변하지 않는 값을 사용한다. 따라서 매일 데이터를 다시 계산하고 데이터베이스를 무의미하게 오버로드하는 것은 관련이 없습니다. 예를 들어 프로세스가 고객 성향 점수와 주별 구매 정보로 마케팅 데이터베이스를 보강하는 경우 이러한 값을 기반으로 하는 데이터를 매일 다시 계산할 필요가 없습니다.

이를 위해 **[!UICONTROL General]** 탭의 **[!UICONTROL Frequency]** 필드를 사용하면 타깃팅을 저장하는 최대 기간을 정의할 수 있습니다. 기본적으로 값 **0**&#x200B;은(는) 일별 재중재를 다음에 실행할 때까지 계산이 유효함을 나타냅니다.

이 기간 이후의 결과를 저장하려면 **[!UICONTROL Frequency]** 필드에 12보다 큰 값을 입력하십시오. 이 기간이 만료되면 모든 규칙이 다시 적용됩니다.

**[!UICONTROL Re-apply the rule at the start of personalization]** 옵션을 사용하면 **[!UICONTROL Frequency]** 필드에 지정된 기간이 여전히 유효한지 여부를 포함하여 개인화 단계 동안 규칙을 자동으로 적용할 수 있습니다.

## 규칙 적용 단계 선택 {#selecting-the-rule-application-phase}

유형화 규칙은 관련된 게재의 타겟팅, 분석 및 개인화 단계 동안 특정 순서로 적용됩니다.

### 실행 순서 {#execution-order}

표준 작업 모드에서는 규칙은 다음 순서로 적용됩니다.

1. 타겟팅 시작 시 적용되는 경우에는 규칙을 제어합니다.
1. 필터링 규칙:

   * 주소 자격에 대한 기본 애플리케이션 규칙: 정의된 주소 / 확인되지 않은 주소 / 차단 목록에 주소 / 격리된 주소 / 주소 품질.
   * 사용자가 정의한 필터링 규칙.
   * 주소 또는 식별자에 대한 중복 제거 규칙(필요한 경우 적용).

1. 압력 규칙.
1. 용량 규칙.
1. 타겟팅 끝에 적용되는 경우에는 규칙을 제어합니다.
1. 규칙이 개인화 시작 시 적용되는 경우 규칙을 제어합니다. 사용자 규칙(필터링/압력/정전용량)이 만료되어 다시 계산해야 하는 경우 이 단계 중에 적용됩니다.
1. 규칙이 개인화 끝에 적용되는 경우 규칙을 제어합니다.

>[!NOTE]
>
>Campaign 상호 작용 모듈로 작업하는 경우 오퍼 자격 규칙은 필터링 규칙과 동시에 적용되거나(게재 개요에 있는 오퍼의 경우) 오퍼 엔진 호출 중에 개인화 단계 동안 적용됩니다.

규칙의 **[!UICONTROL General]** 탭에 있는 적절한 필드를 사용하여 형식이 같은 규칙의 실행 순서를 조정할 수 있습니다. 동일한 메시지 처리 단계 동안 여러 규칙이 실행되면 **[!UICONTROL Execution sequence]** 필드에서 해당 실행 순서를 구성할 수 있습니다.

예를 들어 실행 순서가 20인 압력 규칙은 실행 순서가 30인 압력 규칙 이전에 실행됩니다.

### 제어 규칙 {#control-rules}

**[!UICONTROL Control]** 규칙의 경우 규칙이 적용되는 게재 수명 주기의 시점을 결정할 수 있습니다. 타겟팅 전 또는 후, 개인화 시작 시, 분석 종료 시. 유형화 규칙의 **[!UICONTROL General]** 탭에 있는 **[!UICONTROL Phase]** 필드의 드롭다운 목록에서 적용할 값을 선택합니다.

4개의 응용 프로그램 단계를 나열하는 단계 드롭다운이 있는 ![유형화 규칙 일반 탭](assets/campaign_opt_define_control_phase.png)

가능한 값:

* **[!UICONTROL At the start of targeting]**

  오류 발생 시 개인화 단계가 실행되지 않도록 하기 위해 여기에서 제어 규칙을 적용할 수 있습니다.

* **[!UICONTROL After targeting]**

  제어 규칙을 적용하려면 대상의 볼륨을 알고 있어야 하는 경우 이 단계를 선택합니다.

  예를 들어 **[!UICONTROL Check proof size]** 제어 규칙은 각 타겟팅 단계 후에 적용됩니다. 이 규칙은 증명 수신자가 너무 많은 경우 메시지 개인화를 방지합니다.

* **[!UICONTROL At the start of personalization]**

  제어가 메시지 개인화 승인과 관련된 경우 이 단계를 선택해야 합니다. 메시지 개인화는 분석 단계 동안 수행됩니다.

* **[!UICONTROL At the end of the analysis]**

  메시지 개인화를 완료해야 하는 경우 이 단계를 선택합니다.

## 추가 구성 {#additional-configurations}

### 발신 SMTP 트래픽 제어 {#control-outgoing-smtp-traffic}

옵션으로 **[!UICONTROL Managing affinities with IP addresses]** 필드를 사용하여 이 선호도를 MTA(게재 서버)에 게재할 수 있습니다. 이를 통해 시스템 또는 출력 주소에 대한 특정 게재에 대한 이메일 수를 제한할 수 있습니다.

IP 주소가 있는 선호도 관리 아래의 선호도 필드가 있는 ![유형화 일반 탭](assets/campaign_opt_select_ip_affinity.png)

>[!NOTE]
>
>**[!UICONTROL Filtering]** 유형화에는 선호도 관리가 적용되지 않습니다.

<!--
>Affinities are defined in the instance configuration file, on the Adobe Campaign server. For more on this, refer to [this section](../../installation/using/about-initial-configuration.md).
-->

### 캠페인 최적화 및 분산 마케팅 {#campaign-optimization-and-distributed-marketing}

**[!UICONTROL Distributed Marketing]** 탭에서는 공유 캠페인이 주문 및/또는 예약될 때 적용되는 유형화 및/또는 규칙의 다시 매핑을 정의할 수 있습니다. 로컬 엔티티에 대해 정의된 유형화/규칙(중앙 엔티티에 대해 정의된 유형화와 연결)이 중앙 엔티티에 대해 연결된 규칙/유형화를 대체합니다. 다시 매핑을 사용하면 중앙 엔티티 규칙을 캠페인을 정렬하는 로컬 엔티티에 맞게 조정할 수 있습니다.

![조직 엔터티 및 연결된 중앙 유형화 필드가 있는 유형화 분산 마케팅 탭](assets/simu_campaign_opti_distrib_mkg.png)

>[!NOTE]
>
>라이선스에 다음 옵션이 포함된 경우 유형화 및 유형화 규칙에서 **[!UICONTROL Distributed Marketing]** 탭이 추가됩니다. 사용권 계약을 확인하십시오.\
>분산 마케팅에 대한 자세한 내용은 [분산 마케팅 시작](../distributed-marketing/about-distributed-marketing.md)을 참조하세요.
