---
title: 사용자 지정 리소스와 상호 작용
description: API를 통한 사용자 지정 리소스 관리에 대해 자세히 알아보기/
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: 19bfeecb-da60-479c-a929-0cfb72ef59e3
TQID: 'https://experienceleague.adobe.com/w8FCKOzUXzquVrDL2R6BJkkKWN-S1BaXZ4-sKl93iRI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '180'
ht-degree: 0%
---
# 사용자 지정 리소스와 상호 작용 {#interacting-with-custom-resources}

>[!BEGINSHADEBOX]

**이 페이지에서:** 사용자 지정 엔터티를 외부 끝점과 통합할 수 있도록 customResources 끝점을 사용하여 Campaign 사용자 지정 리소스를 REST에 노출하는 방법과 만들기, 업데이트 또는 삭제하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

**/customResources** 끝점을 사용하면 REST의 Campaign 사용자 지정 리소스를 표시할 수 있습니다. 이 API를 기반으로 사용자 지정 엔티티와 외부 엔드포인트 간의 통합을 사용할 수 있습니다.

/customResources 끝점에는 /profileAndServices 끝점과 정확히 동일한 가 있습니다.

이 API 내에 노출되는 사용자 지정 리소스는 다음과 같습니다.

* /profileAndServicesExt 아래에 노출되지 않은 모든 엔터티
* 프로필에 연결되어 있지 않은 모든 엔티티와 이러한 엔티티의 경우 1차 하위 구성요소 및 손자
* 기본적으로 연결되어 있지 않은 모든 엔티티와 그 자식 및 손자

>[!NOTE]
>/profileAndServicesExt에서 사용할 수 있는 사용자 지정 리소스는 /customResources API에 노출되지 않습니다.


다음은 사용자 지정 리소스에서 메타데이터를 검색하는 예입니다.

```http
GET /customResources/resourceType/<customResourceName>
```

만들기, 업데이트 또는 삭제를 수행하려면 GET, POST, PATCH, DELETE을 사용합니다.

```http
POST /customResources/<customResourceName>
```
