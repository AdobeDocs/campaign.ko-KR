---
product: campaign
title: 스키마 편집
description: 스키마 편집 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows, Targeting Activity
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 16fb1aa5-cf99-4461-a1a4-7a68d97e2a74
TQID: 'https://experienceleague.adobe.com/uHsIfXEPlhLjwbGdRaUagbAhFhZb5JFxGurpSH4c0fI'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 2%
---
# 스키마 편집{#edit-schema}

>[!BEGINSHADEBOX]

**이 페이지에서:** 워크플로우에서 데이터 구조를 정규화할 수 있도록 스키마 편집 활동을 사용하여 링크 탭을 통해 출력 열의 이름을 바꾸고, 콘텐츠를 수정하고, 조인을 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

데이터를 변환, 정규화하고, 필요한 경우 **[!UICONTROL Edit schema]** 활동을 사용하여 워크플로우에서 보강할 수 있습니다. 일반적으로 데이터 구조를 정규화하는 데 사용됩니다. 예를 들어 필드나 집계의 평균 값을 계산하여 출력 열의 이름을 바꾸거나 해당 내용을 수정할 수 있습니다.

이 활동은 작업 테이블의 데이터를 변경하지 않고 해당 스키마(데이터의 논리적 보기)만 변경합니다.

![Avg로 계산된 Order Average 열을 포함하여 출력 열 및 식이 있는 스키마 활동 편집](assets/wf_manipulation_box.png)

**[!UICONTROL Links]** 탭을 통해 다른 작업 테이블과 조인을 만들 수도 있습니다.

![대상 스키마와 조인 조건을 표시하는 링크 정의 대화 상자가 있는 스키마 편집의 링크 탭](assets/wf_manipulation_box_link_tab.png)

아래 섹션에서는 조인 조건 목록(두 테이블의 데이터를 조정하는 데 사용되는 기준)을 구성할 수 있습니다.
