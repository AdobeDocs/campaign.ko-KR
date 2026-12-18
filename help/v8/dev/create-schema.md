---
title: Campaign에서 새 스키마 만들기
description: Campaign에서 새 스키마를 만드는 방법 알아보기
feature: Schema Extension, Configuration
role: Developer
level: Intermediate, Experienced
exl-id: 796af848-b537-4b8d-a601-fe0628a1fc83
TQID: 'https://experienceleague.adobe.com/Dg-EjmzC6bY4nnsIWmEe-XE4xdWxukCbIfNBxXooGVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '557'
ht-degree: 0%
---
# 새 스키마 만들기 {#create-new-schema}

>[!BEGINSHADEBOX]

**이 페이지에서:** 데이터 스키마 노드를 열고 [편집], [미리 보기] 및 [문서] 탭에서 스키마를 검토하고 데이터베이스 구조를 업데이트하여 해당 테이블을 생성할 수 있도록 새 테이블에 대한 스키마를 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

스키마를 편집, 만들기 및 구성하려면 Adobe Campaign 클라이언트 콘솔의 **[!UICONTROL Administration > Configuration > Data schemas]** 노드를 클릭하십시오.

>[!NOTE]
>
>기본 제공 데이터 스키마는 Adobe Campaign 콘솔의 관리자만 삭제할 수 있습니다.

관리, 구성 및 데이터 스키마 노드가 강조 표시된 ![탐색기 트리.](assets/schema_navtree.png)

**[!UICONTROL Edit]** 탭에는 스키마의 XML 콘텐츠가 표시됩니다.

![이름 및 레이블 필드와 스키마 XML 콘텐츠를 표시하는 Source 스키마 편집기, 편집 탭](assets/schema_edition.png)

>[!NOTE]
>
>이름 편집 컨트롤을 사용하면 이름과 네임스페이스로 구성된 스키마 키를 입력할 수 있습니다. 스키마의 루트 요소에 대한 &quot;name&quot; 및 &quot;namespace&quot; 속성은 스키마의 XML 편집 영역에서 자동으로 업데이트됩니다. 일부 네임스페이스는 내부용입니다. [자세히 알아보기](schemas.md#reserved-namespaces)

**[!UICONTROL Preview]** 탭은 확장 스키마를 자동으로 생성합니다.

![Source 스키마 편집기, 미리 보기 탭, 생성된 확장 스키마 XML을 표시합니다.](assets/schema_edition2.png)

>[!NOTE]
>
>소스 스키마를 저장하면 확장 스키마 생성이 자동으로 실행됩니다.

스키마의 전체 구조를 확인해야 하는 경우 **[!UICONTROL Preview]** 탭을 사용할 수 있습니다. 스키마가 확장된 경우 모든 해당 확장을 시각화할 수 있습니다. **[!UICONTROL Documentation]** 탭에는 모든 스키마 특성 및 요소와 해당 속성(SQL 필드, 유형/길이, 레이블, 설명)이 보조 탭으로 표시됩니다. **[!UICONTROL Documentation]** 탭은 생성된 스키마에만 적용됩니다.

## 사용 사례: 계약 테이블 생성 {#example--creating-a-contract-table}

다음 예제에서는 데이터베이스에서 **contracts**&#x200B;에 대한 새 테이블을 만듭니다. 이 테이블을 사용하면 각 계약에 대한 보유자 및 공동 보유자의 이름과 성 및 이메일 주소를 저장할 수 있습니다.

이렇게 하려면 테이블의 스키마를 만들고 데이터베이스 구조를 업데이트하여 해당 테이블을 생성해야 합니다. 자세한 단계는 아래에 나와 있습니다.

1. Adobe Campaign 트리의 **[!UICONTROL Administration > Configuration > Data schemas]** 노드를 편집하고 **[!UICONTROL New]**&#x200B;을(를) 클릭합니다.
1. **[!UICONTROL Create a new table in the data template]** 옵션을 선택하고 **[!UICONTROL Next]** 을(를) 클릭합니다.

   ![데이터 서식 파일에서 새 테이블 만들기를 사용하여 데이터 스키마 마법사의 스키마 형식 페이지입니다.](assets/create_new_schema.png)

1. 테이블 이름 및 네임스페이스를 지정합니다.

   ![네임스페이스 CU, 이름 계약, 레이블, 레이블(단수) 및 설명이 채워진 스키마 매개 변수 페이지](assets/create_new_param.png)

   >[!NOTE]
   >
   >기본적으로 사용자가 만든 스키마는 &#39;cus&#39; 네임스페이스에 저장됩니다. 자세한 내용은 [스키마 식별](extend-schema.md)을 참조하세요.

1. 테이블의 내용을 만듭니다. 전용 도우미를 사용하여 설정이 누락되지 않았는지 확인하는 것이 좋습니다. 이렇게 하려면 **[!UICONTROL Insert]** 단추를 클릭하고 추가할 설정 유형을 선택합니다.

   ![삽입 메뉴가 열려 있는 스키마 편집 페이지에 문자열 및 정수와 같은 특성 유형이 표시됩니다.](assets/create_new_content.png)

1. 계약 테이블에 대한 설정을 정의합니다.

   가장 좋은 방법은 `dataSource="nms:extAccount:ffda"` 특성을 추가하여 Cloud 데이터베이스에서 테이블을 만드는 것입니다. 이 속성은 새 테이블을 만들 때 기본적으로 추가됩니다.

   ```xml
   <srcSchema created="YYYY-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" lastModified="YYYY-MM-DD HH:MM:SS.TZ"
           mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

   계약 열거형의 유형을 추가합니다.

   ```xml
   <srcSchema created="AA-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png" label="Contracts" labelSingular="Contract" AA-MM-DD HH:MM:SS.TZ"mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <enumeration basetype="byte" name="typeContract">
         <value label="Home" name="home" value="0"/>
         <value label="Car" name="car" value="1"/>
         <value label="Health" name="health" value="2"/>
         <value label="Pension fund" name="pension fund" value="2"/>
      </enumeration>
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

1. 스키마를 저장하고 **[!UICONTROL Structure]** 탭을 클릭하여 구조를 생성합니다.

   ![계약 스키마 목록 소유자, 공유자, 계약 번호 및 구독 날짜 특성의 구조 탭](assets/configuration_structure.png)

1. 데이터베이스 구조를 업데이트하여 스키마가 연결될 테이블을 만듭니다. 자세한 내용은 [데이터베이스 구조 업데이트](update-database-structure.md)를 참조하세요.
