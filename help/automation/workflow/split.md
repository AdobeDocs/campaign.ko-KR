---
product: campaign
title: 분할
description: 분할 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows, Targeting Activity
version: Campaign v8, Campaign Classic v7
exl-id: bf4935dd-87dc-4c5c-becf-8c4df61805fd
TQID: 'https://experienceleague.adobe.com/7o7AJlawbIiB5vlhG8BQPo-abI6XD6ufMYw-CF1m0QM'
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
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2189'
ht-degree: 3%
---
# 분할{#split}

>[!BEGINSHADEBOX]

**이 페이지에서:** 하위 집합을 만들고, 임의 샘플링, 데이터 그룹화나 Distributed Marketing 추가 기능을 사용하여 하위 집합 레코드 수를 제한하고, 데이터 배포를 수행하고, 나머지 모집단을 사용할 수 있도록 보조 항목을 생성하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**분할** 유형의 활동을 사용하면 대상을 여러 하위 집합으로 분할할 수 있습니다. 타겟은 받은 모든 결과로 구성됩니다. 따라서 이 활동을 실행하려면 모든 이전 활동이 완료되어야 합니다.

이 활동은 인바운드 모집단의 결합을 트리거하지 않습니다. 여러 전환이 하나의 분할 활동에 랜딩되는 경우 앞에 **[!UICONTROL Union]** 활동을 삽입하는 것이 좋습니다.

>[!NOTE]
>
>소스가 다른 테이블에 대해서는 분할 작업을 수행할 수 없습니다. 이를 위해 **분할** 활동 전에 **데이터 보강** 활동을 추가해야 합니다.

* 사용 중인 분할 활동의 예를 보려면 [분할 활동을 사용하여 하위 집합 만들기](targeting-workflows.md#create-subsets-using-the-split-activity)를 참조하십시오.
* 필터링 조건을 사용하여 Split 활동을 사용하여 대상을 다른 모집단으로 분할하는 방법에 대한 예는 [크로스 채널 게재 워크플로우](cross-channel-delivery-workflow.md)에 설명되어 있습니다.
* 분할 활동에서 인스턴스 변수를 사용하는 방법을 보여주는 예는 [JavaScript 스크립트 및 템플릿](javascript-scripts-and-templates.md)에서 사용할 수 있습니다.

이 활동을 구성하려면 **[!UICONTROL Subsets]** 탭에서 하위 집합 콘텐츠와 레이블을 정의한 다음 **[!UICONTROL General]** 탭에서 대상 차원을 선택합니다.

## 하위 집합 만들기 {#create-subsets}

하위 집합을 생성하려면 다음을 수행합니다.

1. 일치 필드에서 레이블을 클릭하고 적용할 필터를 선택합니다.
1. 인바운드 모집단을 필터링하려면 **[!UICONTROL Add a filtering condition]** 옵션을 선택하고 **[!UICONTROL Edit...]** 링크를 클릭하십시오.

   이 집합에 포함할 데이터에 적용할 필터 유형을 선택합니다.

   프로세스는 **쿼리** 유형 활동과 동일합니다.

   >[!NOTE]
   >
   >최대 2개의 외부 데이터베이스(FDA)에서 데이터를 필터링할 수 있습니다.

1. 대상에서 추출할 최대 레코드 수를 지정하여 하위 집합을 만들 수 있습니다. 이렇게 하려면 **[!UICONTROL Limit the selected records]** 옵션을 선택하고 **[!UICONTROL Edit...]** 링크를 클릭하십시오.

   마법사를 사용하여 이 하위 집합의 레코드에 대한 선택 모드를 선택할 수 있습니다. [자세히 알아보기](#limit-the-number-of-subset-records).

   ![하위 집합 1이 있는 하위 집합 탭, 선택한 레코드 제한 및 제한 마법사를 여는 편집 링크](assets/s_user_segmentation_partage4.png)

1. 원하는 경우 **[!UICONTROL Add]** 단추를 사용하여 **다른 하위 집합을 추가**&#x200B;할 수 있습니다.

   ![추가 단추가 있는 하위 집합 탭과 하단의 하위 집합 1, 하위 집합 2 및 하위 집합 3 탭](assets/s_user_segmentation_partage_add.png)

   >[!NOTE]
   >
   >**[!UICONTROL Enable overlapping of output populations]** 옵션을 선택하지 않으면 탭 순서대로 하위 집합이 만들어집니다. 이 창의 오른쪽 상단에 있는 화살표를 사용하여 이동합니다. 예를 들어 첫 번째 하위 집합이 초기 모집단의 70%를 복구하는 경우 다음 하위 집합은 나머지 30%에만 선택 기준을 적용합니다.

   생성된 각 하위 세트에 대해 아웃바운드 전환이 분할 활동에 추가됩니다.

   ![하위 집합당 하나의 아웃바운드 전환을 사용하는 분할 활동: 하위 집합 1, 하위 집합 2 및 하위 집합 3](assets/s_user_segmentation_partage_add2.png)

   단일 아웃바운드 전환을 생성하도록 선택하고(예: 세그먼트 코드를 사용하여 집합 식별), 이렇게 하려면 **[!UICONTROL General]** 탭에서 **[!UICONTROL Generate subsets in the same table]** 옵션을 선택합니다.

   완료되면, 각 서브셋의 세그먼트 코드는 자동으로 추가 열에 저장된다. 이 열은 게재 수준의 개인화 필드에서 액세스할 수 있습니다.

## 하위 집합 레코드 수 제한 {#limit-the-number-of-subset-records}

하위 집합에 포함된 전체 모집단을 사용하지 않으려면 포함될 레코드 수를 제한할 수 있습니다.

1. 하위 집합 편집 창에서 **[!UICONTROL Limit the selected records]** 옵션을 선택하고 **[!UICONTROL Edit...]** 링크를 클릭합니다.
1. 선택한 제한 유형을 선택합니다.

   * **[!UICONTROL Activate random sampling]**: 이 옵션은 임의 레코드 샘플을 가져옵니다. 적용되는 임의 샘플링 유형은 데이터베이스 엔진에 따라 다릅니다.
   * **[!UICONTROL Keep only the first records after sorting]**: 이 옵션을 사용하면 하나 이상의 정렬 순서에 따라 제한을 정의할 수 있습니다. **[!UICONTROL Age]** 필드를 정렬 기준으로 선택하고 100개를 제한으로 선택하면 가장 최신 받는 사람 100명만 유지됩니다.
   * **[!UICONTROL Keep the first ones after sorting (criteria, random)]**: 이 옵션은 앞의 두 옵션을 결합합니다. 하나 이상의 정렬 순서에 따라 제한을 정의한 다음, 일부 레코드가 정의된 기준과 동일한 값을 갖는 경우 첫 번째 레코드에 무작위 선택을 적용할 수 있습니다.

     예를 들어 **[!UICONTROL Age]** 필드를 정렬 기준으로 선택한 다음 제한을 100개로 정의한 경우 데이터베이스의 가장 최연소 수신자 2000명이 모두 18개이면 2000명 중 100명의 수신자가 임의로 선택됩니다.

   ![제한 마법사 단계 유형: 임의 샘플링, 정렬 후 첫 번째 레코드 또는 정렬 후 첫 번째 레코드(기준, 임의)](assets/s_user_segmentation_partage_wz1.png)

1. 정렬 기준을 정의하려면 추가 단계를 통해 열과 정렬 순서를 정의할 수 있습니다.

   ![타겟팅 및 필터링 차원과 정렬 열을 포함하는 정렬 마법사 단계 만들기 날짜 및 회사, 내림차순](assets/s_user_segmentation_partage_wz1.1.png)

1. 그런 다음 데이터 제한 방법을 선택합니다.

   ![크기(%)가 선택되어 있고 10.00으로 설정된 마법사 단계 및 기타 데이터 제한 옵션](assets/s_user_segmentation_partage_wz2.png)

   다음과 같은 몇 가지 방법이 있습니다.

   * **[!UICONTROL Size (in %)]**: 레코드 비율입니다. 예를 들어 아래 구성은 전체 모집단의 10%를 추출합니다.

     백분율은 활동의 결과가 아닌 초기 모집단에 적용됩니다.

   * **[!UICONTROL Size (as a % of the segment)]**: 하위 집합에만 관련되고 초기 모집단과 관련되지 않은 레코드의 백분율입니다.
   * **[!UICONTROL Maximum size]**: 최대 레코드 수입니다.
   * **[!UICONTROL By data grouping]**: 인바운드 모집단의 지정된 필드에 있는 값에 따라 레코드 수에 대한 제한을 설정할 수 있습니다. [자세히 알아보기](#limit-the-number-of-subset-records-by-data-grouping).
   * **[!UICONTROL By data grouping (in %)]**: 백분율을 사용하여 인바운드 모집단의 지정된 필드에 있는 값에 따라 레코드 수에 대한 제한을 설정할 수 있습니다. [자세히 알아보기](#limit-the-number-of-subset-records-by-data-grouping).
   * **[!UICONTROL By data distribution]**: 그룹화 필드에 값이 너무 많거나 각 새 분할 활동에 대해 값을 다시 입력하지 않으려면 Adobe Campaign에서 **[!UICONTROL By data distribution]** 제한을 구성할 수 있습니다(선택적 분산 마케팅 모듈). [자세히 알아보기](#limit-the-number-of-subset-records-per-data-distribution).

1. 레코드 선택 조건을 승인하려면 **[!UICONTROL Finish]**&#x200B;을(를) 클릭하십시오. 그러면 정의된 구성이 편집기의 중간 창에 표시됩니다.

## 데이터 그룹별로 하위 집합 레코드 수 제한 {#limit-the-number-of-subset-records-by-data-grouping}

데이터 그룹화별로 레코드 수를 제한할 수 있습니다. 이 제한은 고정된 값 또는 백분율을 사용하여 수행할 수 있습니다.

예를 들어 **[!UICONTROL Language]** 필드를 그룹 필드로 선택하는 경우 각 언어에 대한 레코드 목록을 정의할 수 있습니다.

1. 데이터 제한 값을 선택한 후 **[!UICONTROL By data grouping]** 또는 **[!UICONTROL By data grouping (as a %)]**&#x200B;을(를) 선택하고 **[!UICONTROL Next]**&#x200B;을(를) 클릭합니다.

   ![데이터 그룹별 데이터 그룹화를 선택하고 다음을 클릭하여 추가 정보를 입력하라는 메시지가 표시되는 마법사 단계 제한](assets/s_user_segmentation_partage_wz3.png)

1. 그런 다음 그룹화 필드(인스턴스의 경우 **[!UICONTROL Language]** 필드)를 선택하고 **[!UICONTROL Next]**&#x200B;을(를) 클릭합니다.

   ![언어 필드를 그룹화 식으로 나열하는 데이터 그룹화 마법사 단계](assets/s_user_segmentation_partage_wz4.png)

1. 마지막으로 데이터 그룹화 임계값을 지정합니다(이전에 선택한 그룹화 방법에 따라 고정된 값 또는 백분율을 사용). 각 언어에 대한 레코드 수를 10개로 설정하려면 **[!UICONTROL All data groupings are the same size]** 옵션을 선택하십시오. 모든 값에 대해 다른 제한을 설정하려면 **[!UICONTROL Limitations by grouping value]** 옵션을 선택하십시오. 이렇게 하면 영어, 프랑스어 등에 대한 다른 제한을 선택할 수 있습니다.

   ![모든 데이터 그룹화가 있는 데이터 그룹화 단계가 선택한 크기와 값이 같습니다.](assets/s_user_segmentation_partage_wz5.png)

1. 제한을 승인하고 분할 활동 편집으로 돌아가려면 **[!UICONTROL Finish]**&#x200B;을(를) 클릭하십시오.

## 데이터 배포당 하위 집합 레코드 수 제한 {#limit-the-number-of-subset-records-per-data-distribution}

그룹화 필드에 너무 많은 값이 포함되어 있거나 모든 새 분할 활동에 대해 값을 재설정하지 않으려는 경우 Adobe Campaign을 사용하여 데이터 분포별로 제한을 만들 수 있습니다. [데이터 제한 값](#create-subsets) 섹션)을 선택하는 경우 **[!UICONTROL By data distribution]** 옵션을 선택하고 드롭다운 메뉴에서 템플릿을 선택합니다. 데이터 배포 템플릿 만들기는 아래에 나와 있습니다.

배포 템플릿을 사용하는 **[!UICONTROL Local approval]** 활동의 예를 보려면 [로컬 승인 활동 사용](local-approval-activity.md)을 참조하세요.

![데이터 배포 기준 이 선택되고 템플릿 배포가 수신자에게 적용되는 마법사 단계 제한](assets/s_user_segmentation_partage_wz6.png)

>[!CAUTION]
>
>이 함수는 [분산 마케팅 추가 기능](../distributed-marketing/about-distributed-marketing.md)에서만 사용할 수 있습니다. 사용권 계약을 확인하십시오.

데이터 배포 템플릿을 사용하면 그룹화 값 목록을 사용하여 레코드 수를 제한할 수 있습니다. 데이터 배포 템플릿을 만들려면 다음 단계를 적용합니다.

1. 데이터 배포 템플릿을 만들려면 **[!UICONTROL Resources > Campaign management > Data distribution]** 노드로 이동하여 **[!UICONTROL New]**&#x200B;을(를) 클릭합니다.

   리소스 및 캠페인 관리 아래에 데이터 배포 노드가 있는 ![탐색기 트리 및 새로 만들기 단추](assets/local_validation_data_distribution_1.png)

1. **[!UICONTROL General]** 탭에서 배포의 레이블 및 실행 컨텍스트(타깃팅 차원, 배포 필드)를 입력할 수 있습니다.

   ![타깃팅 차원, 배포 필드, 배포 유형 및 승인 저장소가 있는 데이터 배포 일반 탭](assets/local_validation_data_distribution_2.png)

   다음 필드를 입력해야 합니다.

   * **[!UICONTROL Label]**: 배포 템플릿에 대한 레이블입니다.
   * **[!UICONTROL Targeting dimension]**: 데이터 배포를 적용할 대상 차원을 입력하십시오(예: **[!UICONTROL Recipient]**). 이 스키마는 항상 타겟팅 워크플로우에서 사용되는 데이터와 호환되어야 합니다.
   * **[!UICONTROL Distribution field]**: 타겟팅 차원을 통해 필드를 선택합니다. 예를 들어 **[!UICONTROL Email domain]** 필드를 선택하면 수신자 목록이 도메인별로 분류됩니다.
   * **[!UICONTROL Distribution type]**: **[!UICONTROL Distribution]** 탭에서 대상의 제한 값을 분류하는 방법을 선택하십시오. **[!UICONTROL Percentage]** 또는 **[!UICONTROL Set]**.
   * **[!UICONTROL Approval storage]**: 타깃팅 워크플로우에서 [로컬 승인](local-approval.md) 활동을 사용하는 경우 승인 결과가 저장되는 스키마를 입력하십시오. 타깃팅 스키마당 하나의 저장소 스키마를 지정해야 합니다. **[!UICONTROL Recipients]** 대상 스키마를 사용하는 경우 기본 **[!UICONTROL Local approval of recipients]** 저장소 스키마를 입력하십시오.

     로컬 승인 없이 데이터 그룹화로 간단하게 제한하는 경우 **[!UICONTROL Approvals storage]** 필드를 입력할 필요가 없습니다.

1. [로컬 승인](local-approval.md) 활동을 사용하는 경우 배포 템플릿에 대한 **[!UICONTROL Advanced settings]**&#x200B;을(를) 입력하십시오.

   ![타겟팅된 메시지, 게재 레이블, 그룹화 필드 및 웹 인터페이스 설정을 승인하는 고급 매개 변수](assets/local_validation_data_distribution_3.png)

   다음 필드를 입력해야 합니다.

   * **[!UICONTROL Approve targeted messages]**: 승인할 받는 사람 목록에서 모든 받는 사람을 미리 선택하려면 이 옵션을 선택하십시오. 이 옵션을 선택 취소하면 수신자를 미리 선택하지 않습니다.

     >[!NOTE]
     >
     >이 옵션은 기본적으로 선택되어 있습니다.

     ![승인할 받는 사람의 승인 알림 목록(각 목록에 빨간색 강조 표시 확인란 포함)](assets/local_validation_notification.png)

   * **[!UICONTROL Delivery label]**: 반환 알림에 게재 레이블을 표시하는 식을 정의할 수 있습니다. 기본 표현식은 게재의 표준 레이블(계산 문자열)에 대한 정보를 제공합니다. 이 표현식은 수정할 수 있습니다.

     배달 레이블을 빨간색으로 강조 표시한 배달 줄 관련 ![배달 피드백 알림](assets/local_validation_notification_3.png)

   * **[!UICONTROL Grouping field]**: 이 필드를 사용하면 승인 및 반송 알림에 수신자를 표시하는 데 사용되는 그룹화를 정의할 수 있습니다.

     ![빨간색으로 강조 표시된 남성 및 여성 머리글 아래에 수신자를 그룹화하는 승인 목록](assets/local_validation_notification_4.png)

   * **[!UICONTROL Web Interface]**: 웹 응용 프로그램을 받는 사람 목록에 연결할 수 있습니다. 승인 및 반환 알림에서 각 수신자는 클릭할 수 있고 선택한 웹 애플리케이션에 연결됩니다. **[!UICONTROL Parameters]** 필드(예: **[!UICONTROL recipientId]**)를 사용하면 URL 및 웹 애플리케이션에서 사용할 추가 매개 변수를 구성할 수 있습니다.

1. **[!UICONTROL Breakdown]** 탭에서는 배포 값 목록을 정의할 수 있습니다.

   ![배포 필드 값을 백분율, 레이블, 그룹 또는 연산자와 함께 나열하는 분류 탭](assets/local_validation_data_distribution_4.png)

   * **[!UICONTROL Value]**: 배포 값을 입력하십시오.
   * **[!UICONTROL Percentage / Set]**: 각 값에 연결된 레코드 제한(고정 또는 백분율)을 입력하십시오.

     이 열은 **[!UICONTROL General]** 탭의 **[!UICONTROL Distribution type]** 필드에 의해 정의됩니다.

   * **[!UICONTROL Label]**: 각 값에 연결된 레이블을 입력합니다.
   * **[!UICONTROL Group or operator]**: [로컬 승인](local-approval.md) 활동을 사용하는 경우 각 배포 값에 할당된 연산자 또는 연산자 그룹을 선택하십시오.

     로컬 승인 없이 데이터 그룹화로 간단하게 제한하는 경우 **[!UICONTROL Group or operator]** 필드를 입력할 필요가 없습니다.

     >[!CAUTION]
     >
     >운영자에게 적절한 권한이 할당되었는지 확인합니다.

## 매개 변수 필터링 {#filtering-parameters}

**[!UICONTROL General]** 탭을 클릭하여 활동 레이블을 입력합니다. 이 분할에 대한 대상 및 필터 차원을 선택합니다. 필요한 경우 주어진 하위 집합에 대해 이러한 차원을 변경할 수 있습니다.

![타깃팅 및 필터링 차원을 사용한 분할 활동 및 보조 항목 생성 옵션의 일반 탭](assets/s_user_segmentation_partage_general.png)

나머지 모집단을 활용하려면 **[!UICONTROL Generate complement]** 옵션을 선택하십시오. 보수는 인바운드 대상에서 하위 집합의 결합을 뺀 것입니다. 그러면 다음과 같이 추가 아웃바운드 전환이 활동에 추가됩니다.

![아웃바운드 전환으로 활동 분할 하위 집합 1, 하위 집합 2, 하위 집합 3 및 추가 보완 전환](assets/s_user_segmentation_partage_compl.png)

이 옵션이 제대로 작동하려면 인바운드 데이터에 기본 키가 있어야 합니다.

예를 들어, **[!UICONTROL Data loading (RDBMS)]** 활동을 통해 Netezza(인덱스 개념을 지원하지 않음)와 같은 외부 데이터베이스에서 직접 데이터를 읽으면 **[!UICONTROL Split]** 활동으로 생성된 보조 데이터가 올바르지 않습니다.

이를 방지하기 위해 **[!UICONTROL Enrichment]** 활동을 **[!UICONTROL Split]** 활동 바로 앞에 끌어다 놓을 수 있습니다. **[!UICONTROL Enrichment]** 활동에서 **[!UICONTROL Keep all additional data from the main set]**&#x200B;을(를) 확인하고 추가 데이터에 **[!UICONTROL Split]** 활동의 필터를 구성하는 데 사용할 열을 지정합니다. 그런 다음 **[!UICONTROL Split]** 활동의 인바운드 전환에서 가져온 데이터가 Adobe Campaign 서버의 임시 테이블에 로컬로 저장되고 보조 항목을 올바르게 생성할 수 있습니다.

**[!UICONTROL Enable overlapping of output populations]** 옵션을 사용하면 여러 하위 집합에 속하는 모집단을 관리할 수 있습니다.

* 확인란을 선택하지 않으면 분할 활동은 수신자가 여러 하위 집합의 기준을 충족하더라도 여러 출력 전환에 표시되지 않습니다. 기준이 일치하는 첫 번째 탭의 대상에 포함됩니다.
* 확인란을 선택하면 필터 조건을 충족하는 경우 여러 하위 집합에서 수신자를 찾을 수 있습니다. Adobe Campaign에서는 전용 기준을 사용할 것을 권장합니다.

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
