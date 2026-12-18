---
product: campaign
title: 중복 수신자 필터링
description: 중복 수신자를 필터링하는 방법 알아보기
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: cfa1f45c-e1ac-4055-996c-6e8d041889bb
TQID: 'https://experienceleague.adobe.com/jwnm0saAGOFD4FjCniKHBm6xDd8H2QggSy3UvrMAb-E'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '245'
ht-degree: 2%
---
# 중복 수신자 필터링 {#filtering-duplicated-recipients}

>[!BEGINSHADEBOX]

**이 페이지에서:** 받는 사람 게재 로그를 연산자와 같은 기존 요소로 쿼리하고 게재당 한 개의 조건을 AND와 결합하여 게재에 두 번 이상 나타나는 받는 사람을 복구할 수 있는 방법을 알아봅니다.

>[!ENDSHADEBOX]

이 예제에서는 중복 프로필을 복구하기 위해 게재에 두 번 이상 나타나는 수신자를 필터링하려고 합니다.

이 예제를 만들려면 다음 단계를 적용합니다.

1. 워크플로우에서 **[!UICONTROL Query]** 활동을 끌어다 놓고 활동을 엽니다.
1. **[!UICONTROL Edit query]**&#x200B;을(를) 클릭하고 대상 및 필터링 차원을 **[!UICONTROL Recipients]**(으)로 설정합니다.

   ![수신자가 선택된 쿼리 활동의 타겟팅 및 필터링 차원 단계, 필터링 조건 강조 표시.](assets/query_recipients_1.png)

1. 게재 로그에 존재하는 수신자를 타겟팅하려면 다음 필터 조건을 정의하십시오. **식** 열에서 **받는 사람 게재 로그(broadlog)**&#x200B;를 선택하고 **연산자** 열에서 **존재(예:**)를 선택합니다.

   ![받는 사람 게재 로그(broadLog) 조건 및 연산자를 사용하는 필터 단계..](assets/query_recipients_2.png)

1. 게재를 타겟팅할 다음 필터 조건을 정의합니다. 식 열에서 **[!UICONTROL Internal name]**&#x200B;을(를) 선택하고 연산자 열에서 **[!UICONTROL equal to]**&#x200B;을(를) 선택합니다.
1. 값 열에서 타겟팅된 게재의 내부 이름을 추가합니다.

   ![다음과 같이 존재하는 경우 게재의 내부 이름에 summer_delivery_sales 값과 같은 조건을 필터링합니다.](assets/query_recipients_3.png)

1. **[!UICONTROL AND]** 연산자를 사용하여 다른 게재를 대상으로 동일한 작업을 반복합니다.

   ![summer_delivery_sales 및 summer_delivery_new_collection을 대상으로 하여 And가 가입한 조건과 같은 두 가지 조건이 있습니다.](assets/query_recipients_4.png)

아웃바운드 전환에는 게재에서 타겟팅한 중복 수신자가 포함됩니다.
