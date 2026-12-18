---
title: Campaign 스키마 확장
description: Campaign 스키마를 확장하는 방법 알아보기
feature: Schema Extension, Data Model
role: Developer
level: Intermediate, Experienced
exl-id: e4dcb228-0683-437a-88cd-bd7ed33da921
TQID: 'https://experienceleague.adobe.com/KxMO1S6yuFZUJAUIeSaF-J-s-SBLoODGWcOxImPONg0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 1%
---
# 스키마 확장{#extend-schemas}

>[!BEGINSHADEBOX]

**이 페이지에서:** 확장 스키마를 만들고, 데이터베이스 구조를 업데이트하고, Campaign 데이터 모델을 구현의 요구 사항에 맞게 사용자 지정할 수 있도록 입력 양식을 조정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

기술 사용자는 기존 스키마에 요소 추가, 스키마의 요소 수정 또는 요소 삭제와 같은 구현 요구 사항에 맞게 Campaign 데이터 모델을 사용자 지정할 수 있습니다.

Campaign 데이터 모델을 사용자 지정하는 주요 단계는 다음과 같습니다.

1. 확장 스키마 만들기
1. Campaign 데이터베이스 업데이트
1. 입력 양식 조정

>[!CAUTION]
>기본 제공 스키마는 직접 수정할 수 없습니다. 기본 제공 스키마를 조정해야 하는 경우 확장해야 합니다.

Campaign 기본 제공 테이블 및 상호 작용을 더 잘 이해하려면 [Campaign 데이터 모델 시작](datamodel.md)을 참조하세요. [Campaign에서 새 스키마 만들기](create-schema.md)에서 새 스키마를 만들 때의 권장 사항도 참조하십시오.

스키마를 확장하려면 아래 단계를 수행합니다.

1. 탐색기에서 **[!UICONTROL Administration > Configuration > Data schemas]** 폴더로 이동합니다.
1. **새로 만들기** 단추를 클릭하고 **[!UICONTROL Extend the data in a table using an extension schema]**&#x200B;을(를) 선택합니다.

   ![선택한 확장 스키마를 사용하여 테이블의 데이터를 확장하는 스키마 유형 단계](assets/extend-schema-option.png)

1. 확장할 기본 제공 스키마를 식별하고 선택합니다.

   ![Source 스키마 선택 대화 상자가 받는 사람(nms)이 선택된 상태로 필터링됨](assets/extend-schema-select.png)

   규칙에 따라 확장 스키마의 이름을 기본 제공 스키마와 동일하게 지정하고 사용자 지정 네임스페이스를 사용합니다.  일부 네임스페이스는 내부용입니다. [자세히 알아보기](schemas.md#reserved-namespaces)

   ![네임스페이스 cu, 이름 수신자 및 레이블 수신자를 사용하는 확장 스키마에 대한 스키마 매개 변수 단계](assets/extend-schema-validate.png)

1. 스키마 편집기에서 상황별 메뉴를 사용하여 필요한 요소를 추가한 다음 저장합니다.

   ![특성, 문자열, 부울, 정수, 날짜 및 기타 형식을 나열하는 [삽입] 메뉴가 열려 있는 스키마 편집기](assets/extend-schema-edit.png)

   아래 예제에서는 **MembershipYear** 특성을 추가하고 성에 대한 길이 제한을 지정하고(이 제한은 기본 제한을 덮어쓰게 됨) 기본 제공 스키마에서 생년월일을 제거합니다.

   ![확장 스키마 XML에 MembershipYear, 50자 lastName 길이 및 birthDate 삭제](assets/extend-schema-sample.png)

   ```xml
   <srcSchema created="YYYY-MM-DD" desc="Recipient table" extendedSchema="nms:recipient"
           img="nms:recipient.png" label="Recipients" labelSingular="Recipient" lastModified="YYYY-MM-DD"
           mappingType="sql" name="recipient" namespace="cus" xtkschema="xtk:srcSchema">
    <element desc="Recipient table" img="nms:recipient.png" label="Recipients" labelSingular="Recipient" name="recipient">
       <attribute label="Member since" name="MembershipYear" type="long"/>
       <attribute length="50" name="lastName"/>
       <attribute _operation="delete" name="birthDate"/>
   </element>
   </srcSchema>
   ```

1. **[!UICONTROL Structure]** 탭에서 스키마 구조 업데이트를 확인하기 위해 연결을 끊고 Campaign에 다시 연결합니다.

   필드 ![&#128279;](assets/extend-schema-structure.png)부터 새 멤버를 포함하여 필드를 나열하는 :recipient 스키마의 구조 탭

1. 데이터베이스 구조를 업데이트하여 변경 사항을 적용합니다. [자세히 알아보기](update-database-structure.md)

1. 데이터베이스에 변경 사항이 구현되면 수신자 입력 양식을 조정하여 변경 사항을 표시할 수 있습니다. [자세히 알아보기](forms.md)
