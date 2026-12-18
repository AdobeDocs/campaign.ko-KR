---
title: 데이터베이스 구조 업데이트
description: 데이터베이스 구조 업데이트
feature: Configuration
role: Developer
level: Intermediate, Experienced
exl-id: fc64f3ca-67f1-47b7-b154-9c9dd044192c
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/1UBvvvkN-05BqOe4aOMpYFtKEMp0Yf-q9ECtbtmHzb0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 0%
---
# 데이터베이스 구조 업데이트 {#updating-the-database-structure}

>[!BEGINSHADEBOX]

**이 페이지에서:** 데이터베이스 업데이트 마법사를 시작하고, SQL 업데이트 스크립트를 검토하고, 스키마에 수정 사항을 적용할 수 있도록 업데이트를 시작하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

스키마에 대한 수정 사항을 적용하려면 데이터베이스 업데이트 마법사를 시작합니다. 이 도우미는 **[!UICONTROL Tools > Advanced > Update database structure]**&#x200B;을(를) 통해 액세스할 수 있습니다. 데이터베이스의 물리적 구조가 논리적 설명과 일치하는지 확인하고 SQL 업데이트 스크립트를 실행합니다.

![데이터베이스 업데이트 마법사 자동 검색 프로세스를 시작하는 [다음] 단추를 사용하여 매개 변수 업데이트 페이지](assets/schema_update.png)

데이터베이스의 모듈은 자동으로 채워지고 활성화됩니다.

![데이터베이스 업데이트 마법사 테이블 편집 페이지에 테이블이 나열되며 CusContracts 테이블이 동기화되도록 설정되어 있습니다](assets/schema_update_select2.png)

다음 단계에 따라 데이터베이스 업데이트 SQL 스크립트를 봅니다.

![CusContracts용 SQL CREATE TABLE 스크립트가 있는 데이터베이스 업데이트 마법사 업데이트 스크립트 페이지](assets/schema_update2.png)

>[!NOTE]
>
>편집 필드에 있으며 SQL 코드를 삭제하거나 추가하기 위해 수정할 수 있습니다.

그런 다음 데이터베이스 업데이트를 시작합니다.

![데이터베이스 업데이트 마법사: 업데이트가 100%에서 완료되었음을 보여주는 로그가 있는 데이터베이스 업데이트 시작 페이지](assets/schema_update3.png)
