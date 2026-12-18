---
product: campaign
title: 데이터 로딩(RDBMS)
description: RDBMS(데이터 로드) 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2d650573-f630-4aba-bd40-2db88ef1c346
TQID: 'https://experienceleague.adobe.com/3FkutZSFu-yv9yuqmqQoxVrGaEVJrVuErmEC95JbVTM'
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
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '270'
ht-degree: 2%
---
# 데이터 로딩(RDBMS){#data-loading-rdbms}

>[!BEGINSHADEBOX]

**이 페이지에서:** 데이터 원본과 테이블을 선택하고, 수집할 데이터를 선택하고, 외부 데이터베이스에 직접 액세스하여 타깃팅에 필요한 데이터만 수집할 수 있도록 필터를 정의하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**[!UICONTROL Data loading (RDBMS)]** 활동을 사용하면 이 외부 데이터베이스에 직접 액세스하여 타깃팅에 필요한 데이터만 수집할 수 있습니다.

성능을 향상시키려면 쿼리 활동(외부 데이터베이스의 데이터를 사용할 수 있는 곳)을 사용하는 것이 좋습니다. 자세한 내용은 [외부 데이터베이스(FDA) 액세스](accessing-an-external-database-fda.md)를 참조하세요.

작업은 다음과 같습니다.

1. 목록에서 데이터 소스를 선택하고 추출할 데이터가 포함된 표의 이름을 입력합니다.

   ![공유 외부 데이터 원본과 nmsrecipient 테이블 이름이 선택된 RDBMS(데이터 로드) 활동](assets/s_advuser_wf_sgbd_sample_1.png)

   해당 필드에 입력한 테이블 이름은 외부 데이터베이스에서 데이터를 수집하기 위한 템플릿으로 사용됩니다. 워크플로우에서 처리한 테이블의 이름은 데이터 로드 활동의 인바운드 전환으로 계산되거나 전달될 수 있습니다. 사용할 테이블을 선택하려면 **[!UICONTROL Advanced..]**&#x200B;을(를) 클릭하십시오. **[!UICONTROL Specified in the transition]** 또는 **[!UICONTROL Explicit]** 옵션을 연결하고 선택하십시오.

   ![테이블 이름 선택을 위한 고급 매개 변수: 템플릿에 동일하며, 전환에 지정됨, 명시적.](assets/s_advuser_wf_sgbd_sample_5.png)

1. 데이터베이스에서 수집할 데이터를 선택하려면 **[!UICONTROL Select the columns to extract...]** 링크를 클릭하십시오.

   ![사용 가능한 필드와 추출을 위해 선택한 출력 열을 나열하는 추가 열 창을 선택하십시오.](assets/s_advuser_wf_sgbd_sample_2.png)

1. 이 데이터에 대한 필터를 정의할 수 있습니다. 이렇게 하려면 **[!UICONTROL Edit query....]** 링크를 클릭하십시오.

   이렇게 수집된 데이터는 워크플로의 라이프 사이클 전체에서 사용할 수 있습니다.
