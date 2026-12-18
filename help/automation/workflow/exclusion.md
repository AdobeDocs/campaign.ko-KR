---
product: campaign
title: 제외
description: 제외 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8ea831e2-8e6e-4ef0-ac05-f27ebf89ccb9
TQID: 'https://experienceleague.adobe.com/N3G0NbmUjk9fbgjKW957QneAHZ7Oy12seBK-AfO6puM'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# 제외{#exclusion}

>[!BEGINSHADEBOX]

**이 페이지에서:** 하나 이상의 다른 대상을 추출한 후 기본 대상에서 대상을 만들 수 있도록 제외 활동을 구성하고, 주 받는 사람 집합을 선택하고, 보조 대상을 생성하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**제외** 형식의 활동은 하나 이상의 다른 대상을 추출하는 기본 대상을 기반으로 대상을 만듭니다.

이 활동을 구성하려면 해당 레이블을 입력하고 기본 수신자 세트를 선택합니다. 기본 세트의 모집단을 사용하면 결과를 구성할 수 있습니다. 기본 세트와 하나 이상의 시작 활동에 의해 공유된 프로필은 제외됩니다.

![기본 세트, 제외 규칙, 결과 레이블 및 보조 항목 생성 옵션이 있는 제외 활동.](assets/s_user_segmentation_exclu.png)

>[!NOTE]
>
>제외 활동 구성 및 사용에 대한 자세한 내용은 [모집단 제외(제외)](targeting-workflows.md#exclude-a-population--exclusion-)를 참조하십시오.

나머지 모집단을 활용하려면 **[!UICONTROL Generate complement]** 옵션을 선택하십시오. 보조 항목에는 주 유입 인구에서 이탈 인구를 뺀 값이 포함됩니다. 그런 다음 다음과 같이 추가 출력 전환이 활동에 추가됩니다.

![Result 및 Complement 레이블이 지정된 아웃바운드 전환이 두 개인 제외 활동](assets/s_user_segmentation_exclu_compl.png)

## 제외 예 {#exclusion-examples}

다음 예제에서는 파리 거주자를 제외하면서 18세에서 30세 사이의 수신자 목록을 컴파일합니다.

1. 두 개의 쿼리 후에 **[!UICONTROL Exclusion]** -type 활동을 삽입하고 엽니다. 첫 번째 쿼리는 파리에 거주하는 수신자를 타겟팅합니다. 두 번째 쿼리는 18세에서 30세를 대상으로 한다.
1. 메인 세트를 입력합니다. 여기서 기본 집합은 **18-30세** 쿼리입니다. 두 번째 세트에 속하는 요소는 최종 결과에서 제외됩니다.
1. 제외 후 남은 데이터를 활용하려면 **[!UICONTROL Generate complement]** 옵션을 선택하십시오. 이 경우 보완체는 파리에 거주하는 만 18세에서 30세의 수급자로 구성된다.
1. 제외 구성을 승인한 다음 업데이트 목록 활동을 결과에 삽입합니다. 필요한 경우 보충 자료에 추가 목록 업데이트를 삽입할 수도 있습니다.
1. 워크플로우를 실행합니다. 이 예에서 결과는 18세에서 30세 사이의 수신자로 구성되지만 파리에 거주하는 수신자는 제외되어 보충 자료로 전송됩니다.

   ![18-30 및 Paris 쿼리가 있는 워크플로우에서는 목록 업데이트로 이동하는 결과를 사용하여 제외를 제공하고 다음을 보완합니다.](assets/exclusion_example.png)

## 입력 매개 변수 {#input-parameters}

* tableName
* 스키마

각 인바운드 이벤트는 이러한 매개 변수로 정의된 대상을 지정해야 합니다.

## 출력 매개 변수 {#output-parameters}

* tableName
* 스키마
* recCount

이 세 값 세트는 제외로 인한 대상을 식별합니다. **[!UICONTROL tableName]**&#x200B;은(는) 대상 식별자를 기록하는 테이블의 이름이고, **[!UICONTROL schema]**&#x200B;은(는) 모집단의 스키마(일반적으로 nms:recipient)이며, **[!UICONTROL recCount]**&#x200B;은(는) 테이블의 요소 수입니다.

보체와 관련된 전환은 동일한 매개 변수를 갖는다.
