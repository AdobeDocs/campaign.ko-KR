---
title: Campaign v8 릴리스 정보
description: Campaign v8 최신 릴리스
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0e565f6ff87e1b345e6a171422fb18a47814c31d
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 23%
---
# 최신 릴리스 {#latest-release}

이 페이지에는 Campaign v8(콘솔) **최신 릴리스**&#x200B;에 포함된 새로운 기능, 개선 사항 및 수정 사항이 나와 있습니다. Campaign 릴리스와 버전, 업그레이드에 대한 자세한 내용은 [이 페이지](upgrades.md)에서 알아보세요. 다른 릴리스는 이 설명서의 이전 릴리스 섹션에 나열되어 있습니다.

## 릴리스 8.10.1 {#release-8-10-1}

>[!NOTE]
>
>릴리스 8.10.1은 LA(Limited Availability) 릴리스입니다.

_2026년 11월 26일_

### 기능 {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **연결된 스키마 읽기 필터링**: 이제 워크플로 쿼리 및 보강과 같이 연결된 스키마를 통해 액세스되는 데이터에도 스키마 수준 읽기 제한이 적용됩니다. 이전에는 보호된 스키마가 주 쿼리 차원인 경우에만 이러한 필터가 적용되었습니다. 이 기능은 기본적으로 비활성화되어 있습니다. 인스턴스에서 활성화하려면 값이 1인 **FeatureFlag_XtkQuery_ApplySysFilterOnLinks** 옵션을 만드십시오. (NEO-86385)

### 개선 사항 {#improvements-8-10-1}

* Amazon S3 업로드에 대한 메모리 사용이 줄었습니다. 이제 다중 부분 업로드 데이터가 메모리에서 버퍼링되지 않고 디스크에서 직접 스트리밍되므로 내보낸 파일의 크기에 따라 메모리 사용량이 증가하는 것을 방지할 수 있습니다. (NEO-96666)
* 캠페인 실행이 개선되었습니다. 이미 시작되었거나, 다시 시도되었거나, 일시 중지되었거나, 취소된 연속 게재는 더 이상 실행 중인 작업으로 계산되지 않으므로 캠페인 실행에 불필요한 지연이 발생하지 않습니다. (NEO-98699)

### 수정 사항 {#fixes-8-10-1}

* 십진수 HTML 문자 참조를 포함하는 링크에 대한 핫 클릭 보고서에서 오버레이가 누락되었던 문제를 수정했습니다. 실제 클릭 추적 및 계산은 영향을 받지 않았습니다. (NEO-95898)
