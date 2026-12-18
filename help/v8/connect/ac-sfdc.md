---
title: Campaign 및 SFDC 작업
description: Campaign 및 Salesforce.com 을 사용하여 작업하는 방법을 알아봅니다.
feature: Salesforce Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 1e20f3b9-d1fc-411c-810b-6271360286f9
TQID: 'https://experienceleague.adobe.com/N50ecfMFC641fveGfyxx4W9XvZgWPgddrdpj9KrCHBY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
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
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 2%
---
# Campaign 및 SFDC 작업{#crm-sfdc}

>[!BEGINSHADEBOX]

**이 페이지에서:** Salesforce 데이터를 Adobe Campaign으로 가져오고 내보낼 수 있도록 Salesforce 외부 계정을 만들고, 동기화할 테이블을 선택하고, 열거형을 동기화하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Campaign v8을 **Salesforce.com**&#x200B;에 연결하도록 Campaign CRM 커넥터를 구성하는 방법을 알아봅니다.

구성이 완료되면 전용 워크플로우 활동을 통해 시스템 간의 데이터 동기화가 수행됩니다. [자세히 알아보기](crm-data-sync.md).

>[!NOTE]
>
>지원되는 SFDC 버전은 Campaign [호환성 매트릭스](../start/compatibility-matrix.md)에 자세히 설명되어 있습니다.

Salesforce 데이터를 Adobe Campaign으로 가져오고 내보내도록 전용 외부 계정을 구성하려면 아래 단계를 따르십시오.

## 연결 만들기{#new-sfdc-external-account}

먼저 Salesforce 외부 계정을 만들어야 합니다.

1. Campaign 탐색기의 **[!UICONTROL Administration > Platform > External accounts]** 노드를 검색하고 외부 계정을 만듭니다.
1. **Type** 섹션에서 **[!UICONTROL Salesforce.com]** 외부 계정을 선택하십시오.
1. 연결을 활성화하려면 설정을 입력하십시오.

   ![계정, 암호, 보안 토큰 및 API 버전 필드가 있는 Salesforce CRM 외부 계정](assets/sfdc-external-account.png)

   Adobe Campaign에서 작동하도록 Salesforce CRM 외부 계정을 구성하려면 다음 세부 정보를 제공해야 합니다.

   * **[!UICONTROL Account]** 필드에 Salesforce 로그인을 입력합니다.
   * Salesforce 암호를 입력합니다.
   * **[!UICONTROL Client identifier]** 필드는 무시할 수 있습니다.
   * Salesforce **[!UICONTROL Security token]** 복사/붙여넣기
   * **[!UICONTROL API version]**&#x200B;을(를) 선택합니다. 지원되는 SFDC API 버전은 Campaign [호환성 매트릭스](../start/compatibility-matrix.md)에 나와 있습니다.

1. Campaign에서 계정을 활성화하려면 **사용** 옵션을 선택하십시오.

>[!NOTE]
>
>설정을 승인하려면 Adobe Campaign 클라이언트 콘솔에서 로그오프했다가 다시 로그온해야 합니다.

## 동기화할 테이블 선택{#sfdc-create-tables}

이제 동기화할 테이블을 구성할 수 있습니다.

1. **[!UICONTROL Salesforce CRM configuration wizard...]**&#x200B;을(를) 클릭합니다.
1. 동기화할 테이블을 선택하고 프로세스를 시작합니다.
1. **[!UICONTROL Administration > Configuration > Data schemas]** 노드의 Adobe Campaign에서 생성된 스키마를 확인합니다.

   Campaign에서 가져온 **Salesforce** 스키마의 예:

   ![가져온 Salesforce CRM 원본 스키마를 표시하는 Salesforce에서 필터링된 데이터 스키마 목록](assets/sfdc-schemas.png)

## 열거형 동기화{#sfdc-enum-sync}

스키마가 만들어지면 Salesforce에서 Adobe Campaign으로 열거형을 자동으로 동기화할 수 있습니다.

1. **[!UICONTROL Synchronizing enumerations...]** 링크에서 도우미를 엽니다.
1. Salesforce 열거와 일치하는 Adobe Campaign 열거를 선택합니다.
Adobe Campaign 열거형의 모든 값을 CRM의 값으로 바꿀 수 있습니다. 이렇게 하려면 **[!UICONTROL Replace]** 열에서 **[!UICONTROL Yes]**&#x200B;을(를) 선택하십시오.

   ![Replace 열이 있는 Campaign 열거형에 CRM 열거형을 매핑하는 열거형 대화 상자 동기화](assets/sfdc-enum.png)

1. 열거형을 가져오려면 **[!UICONTROL Next]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Start]**&#x200B;을(를) 클릭합니다.

1. 가져온 값을 확인하려면 **[!UICONTROL Administration > Platform > Enumerations]** 노드를 검색하십시오. [Campaign 인터페이스 설정](../config/ui-settings.md)의 열거형에 대해 자세히 알아보세요.

이제 Adobe Campaign 및 Salesforce.com이 연결되었습니다. 두 시스템 간에 데이터 동기화를 설정할 수 있습니다.

Adobe Campaign 데이터와 SFDC 간에 데이터를 동기화하려면 워크플로우를 만들고 **[!UICONTROL CRM connector]** 활동을 사용합니다.

이 페이지[&#128279;](crm-data-sync.md)에서 데이터 동기화 에 대해 자세히 알아보세요.

이 페이지[&#128279;](../config/enumerations.md)에서 Campaign 의 열거 관리에 대해 자세히 알아보세요.
