---
product: campaign
title: 운영자에게 개인화된 경고 보내기
description: 운영자에게 개인화된 경고를 보내는 방법 알아보기
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 41a009f6-d1e9-40c9-8494-3bbb4bd3d134
TQID: 'https://experienceleague.adobe.com/dNaZR5YIugp9CIju-jKPHqztQu75IurMvxJtbTILOTY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '508'
ht-degree: 1%
---
# 운영자에게 개인화된 경고 보내기{#sending-personalized-alerts-to-operators}

>[!BEGINSHADEBOX]

**이 페이지에서:** 쿼리 모집단을 인스턴스 변수에 저장하고, 모집단 수를 테스트하고, 운영자에게 보낸 경고에 대상 모집단의 필드를 포함할 수 있도록 경고 활동을 설정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

이 예제에서는 뉴스레터를 열었지만 포함된 링크를 클릭하지 않은 프로필의 이름이 포함된 운영자에게 경고를 보내려고 합니다.

프로필의 이름과 성 필드는 **[!UICONTROL Recipients]** 타겟팅 차원에 연결되어 있지만, **[!UICONTROL Alert]** 활동은 **[!UICONTROL Operator]** 타겟팅 차원에 연결되어 있습니다. 따라서 두 타겟팅 차원 간에는 조정을 수행하고 이름 및 성 필드를 검색하여 경고 활동에 표시하는 데 사용할 수 있는 필드가 없습니다.

프로세스는 다음과 같이 워크플로우를 빌드합니다.

1. 데이터를 타깃팅하려면 **[!UICONTROL Query]** 활동을 사용하십시오.
1. 워크플로우에 **[!UICONTROL JavaScript code]** 활동을 추가하여 쿼리의 모집단을 인스턴스 변수에 저장합니다.
1. **[!UICONTROL Test]** 활동을 사용하여 모집단 수를 확인합니다.
1. **[!UICONTROL Test]** 활동 결과에 따라 **[!UICONTROL Alert]** 활동을 사용하여 운영자에게 경고를 보냅니다.

![쿼리, JavaScript 코드 및 테스트 활동이 있는 워크플로우. True 분기는 경고 활동, False에서 종료 2로 연결됩니다.](assets/uc_operator_1.png)

## 인스턴스 변수에 모집단 저장 {#saving-the-population-to-the-instance-variable}

**[!UICONTROL JavaScript code]** 활동에 아래 코드를 추가하십시오.

```
var query = xtk.queryDef.create(  
    <queryDef schema="temp:query" operation="select">  
      <select>  
       <node expr="[target/recipient.@firstName]"/>  
       <node expr="[target/recipient.@lastName]"/>  
      </select>  
     </queryDef>  
  );  
  var items = query.ExecuteQuery();
```

Javascript 코드가 워크플로우 정보에 해당하는지 확인합니다.

* **[!UICONTROL queryDef schema]** 태그는 쿼리 활동에 사용된 타겟팅 차원의 이름과 일치해야 합니다.
* **[!UICONTROL node expr]** 태그는 검색할 필드의 이름과 일치해야 합니다.

![queryDef 스키마 temp:query이(가) 있고 target firstName 및 lastName 노드가 강조 표시된 JavaScript 코드 스크립트](assets/uc_operator_3.png)

이러한 정보를 검색하려면 아래 단계를 수행합니다.

1. **[!UICONTROL Query]** 활동에서 아웃바운드 전환을 마우스 오른쪽 단추로 클릭한 다음 **[!UICONTROL Display the target]**&#x200B;을(를) 선택합니다.

   ![선택한 대상을 표시하는 쿼리 활동의 아웃바운드 전환에 대한 마우스 오른쪽 단추 클릭 메뉴](assets/uc_operator_4.png)

1. 목록을 마우스 오른쪽 단추로 클릭한 다음 **[!UICONTROL Configure list]**&#x200B;을(를) 선택합니다.

   ![마우스 오른쪽 단추 클릭 메뉴가 열리고 목록 구성이 선택된 대상 목록의 레코드.](assets/uc_operator_5.png)

1. 쿼리 타겟팅 차원 및 필드 이름이 목록에 표시됩니다.

   ![쿼리 temp를 표시하는 목록 열 탭 구성:query 루트 요소 및 해당 타깃팅 차원 필드 구성](assets/uc_operator_6.png)

## 모집단 수 테스트 {#testing-the-population-count}

아래의 코드를 **[!UICONTROL Test]** 활동에 추가하여 타겟팅된 모집단에 하나 이상의 프로필이 포함되어 있는지 확인하십시오.

```
var.recCount>0
```

![조건 vars.recCount>0과 기본 False 분기를 사용하여 True 조건부 포크로 활동을 테스트합니다.](assets/uc_operator_7.png)

## 경고 설정 {#setting-up-the-alert}

모집단을 원하는 필드가 있는 인스턴스 변수에 추가했으므로 이러한 정보를 **[!UICONTROL Alert]** 활동에 추가할 수 있습니다.

이렇게 하려면 **[!UICONTROL Source]** 탭에 아래 코드를 추가하십시오.

```
<ul>
<%
var items = new XML(instance.vars.items)
for each (var item in items){
%>
<li><%= item.target.@firstName %> <%= item.target.@lastName %></li>
<%
} %></ul>
```

>[!NOTE]
>
>**[!UICONTROL <%= item.target.recipient.@fieldName %>]** 명령을 사용하면 **[!UICONTROL JavaScript code]** 활동을 통해 인스턴스 변수에 저장된 필드 중 하나를 추가할 수 있습니다.\
>JavaScript 코드에 삽입된 필드만 원하는 만큼 추가할 수 있습니다.

![연산자에게 경고 활동이 할당되었습니다. 이 활동에는 저장된 항목을 순환하여 이름과 성을 나열하는 메시지가 표시됩니다.](assets/uc_operator_8.png)
