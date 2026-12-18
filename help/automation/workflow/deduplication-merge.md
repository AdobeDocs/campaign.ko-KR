---
title: 중복 제거 활동의 병합 기능 사용
description: 중복 제거 활동의 병합 기능을 사용하는 방법에 대해 알아봅니다
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ee201cfd-a351-41d8-a5ad-2f2e538dc643
TQID: 'https://experienceleague.adobe.com/kGX1fF3yFVneX-HV67BJtS-h2v-HNhG9cXHH7wRw2Tw'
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
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '785'
ht-degree: 9%
---
# 중복 제거 활동의 병합 기능 사용 {#deduplication-merge}

>[!BEGINSHADEBOX]

**이 페이지에서:** 병합 기능을 활성화하고, 병합할 필드에 대한 규칙을 구성하고, 병합된 레코드를 검토하여 단일 결과 데이터 레코드로 병합할 필드 그룹을 정의하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

## 이 활용 사례 정보 {#about-this-use-case}

이 사용 사례에서는 **[!UICONTROL Deduplication]** 활동에서 **[!UICONTROL Merge]** 기능을 사용하는 방법을 설명합니다.

이 기능에 대한 자세한 내용은 [필드를 단일 데이터 레코드로 병합](deduplication.md#merging-fields-into-single-record)을 참조하십시오.

**[!UICONTROL Deduplication]** 활동은 데이터 집합에서 중복 행을 제거하는 데 사용됩니다. 이 사용 사례에서는 아래에 표시된 데이터가 이메일 필드를 기반으로 복제됩니다.

| 마지막 수정일 | 이름 | 성 | 이메일 | 휴대폰 | 휴대폰 |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | 로버트 | 티스너 | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | 보비 | 티스너 | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

중복 제거 활동의 **[!UICONTROL Merge]** 특성을 사용하여 중복 제거에 대한 규칙 집합을 구성하여 단일 결과 데이터 레코드로 병합할 필드 그룹을 정의할 수 있습니다. 예를 들어 중복 레코드 집합이 있는 경우 가장 오래된 전화 번호나 가장 최근 이름을 유지하도록 선택할 수 있습니다.

## 병합 기능 활성화 {#activating-merge}


병합 기능을 사용하려면 먼저 **[!UICONTROL Deduplication]** 활동을 구성해야 합니다. 이렇게 하려면 다음 단계를 수행합니다.

1. 활동을 열고 **[구성 편집]** 링크를 클릭합니다.

1. 중복 제거에 사용할 조정 필드를 선택한 다음 **[!UICONTROL Next]**&#x200B;을(를) 클릭합니다. 이 예제에서는 이메일 필드를 기반으로 중복을 제거하려고 합니다.

   ![수신자가 선택되고 전자 메일 조정 필드가 선택된 중복 제거 대상 차원 창.](assets/uc_merge_edit.png)

1. **[!UICONTROL Advanced parameters]** 링크를 클릭한 다음 **[!UICONTROL Merge records]** 및 **[!UICONTROL Use several record merging criteria]** 옵션을 활성화합니다.

   ![레코드 병합 및 여러 레코드 병합 기준 사용 옵션이 있는 중복 제거 매개 변수 대화 상자가 선택되어 있습니다.](assets/uc_merge_advanced_parameters.png)

1. **[!UICONTROL Merge]** 탭이 **[!UICONTROL Deduplication]** 구성 화면에 추가됩니다. 이 탭을 사용하여 중복 제거를 수행할 때 병합할 데이터를 지정합니다.

## 병합할 필드 구성 {#configuring-rules}

다음은 데이터를 단일 레코드로 병합하는 데 사용할 규칙입니다.

* 가장 최근 이름(이름 및 성 필드)을 유지합니다.
* 최신 휴대폰을 보관하고,
* 가장 오래된 전화번호를 유지하고,
* 최종 레코드에 적격하려면 그룹의 모든 필드가 null이 아니어야 합니다.

이러한 규칙을 구성하려면 다음 단계를 수행합니다.

1. **[!UICONTROL Merge]** 탭을 열고 **[!UICONTROL Add]** 단추를 클릭합니다.

   ![중복 제거 활동의 병합 탭을 병합된 데이터의 빈 목록 위에 있는 추가 단추와 연결합니다.](assets/uc_merge_add.png)

1. 병합할 필드 그룹의 식별자와 레이블을 지정합니다.

   ![병합할 데이터 선택 마법사의 식별자 및 레이블 단계에서 식별자 이름과 레이블 이름을 입력했습니다.](assets/uc_merge_identifier.png)

1. 고려할 레코드를 선택하는 조건을 나타냅니다.

   ![병합할 레코드를 선택할 수 있도록 이름이 비어 있지 않고 성이 비어 있지 않은 필터 단계.](assets/uc_merge_filter.png)

1. 가장 최근 이름을 선택하려면 마지막 수정 날짜를 기준으로 정렬합니다.

   ![가장 최근 레코드를 선택하기 위해 수정 날짜가 내림차순으로 정렬된 정렬 단계입니다.](assets/uc_merge_sort.png)

1. 병합할 필드를 선택합니다. 이 예제에서는 이름과 성 필드를 유지하려고 합니다.

   ![성과 이름이 출력 열로 선택된 상태로 유지할 필드.](assets/uc_merge_keep.png)

1. 필드는 병합할 데이터 집합에 추가되고 새 요소는 워크플로 스키마에 추가됩니다.

   휴대폰 및 휴대폰 필드를 구성하려면 다음 단계를 반복하십시오.

   ![병합된 그룹 이름, 휴대폰 및 별칭과 사용 가능한 조건 목록을 표시하는 병합 탭](assets/dedup8.png)

   ![모바일, 이름 및 휴대폰 노드를 사용한 중복 제거의 생성된 데이터 구조를 보여 주는 스키마 탭](assets/dedup9.png)

## 결과 {#results}

이러한 규칙을 구성한 후 **[!UICONTROL Deduplication]** 활동이 끝날 때 다음 데이터가 수신됩니다.

| 수정일 | 이름 | 성 | 이메일 | 휴대폰 | 휴대폰 |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | 로버트 | 티스너 | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | 보비 | 티스너 | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

결과는 이전에 구성된 규칙에 따라 세 레코드에서 병합됩니다. 비교 결과, 원래의 전화번호와 함께 가장 최근의 이름과 휴대전화를 사용하는 것으로 결론이 난다.

| 이름 | 성 | 이메일 | 휴대폰 | 휴대폰 |
|------------|-----------|-------|--------------|------|
| 보비 | 티스너 | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

>[!NOTE]
>
> 이름과 마지막 필드를 모두 사용하여 &quot;이름&quot; 규칙을 구성했으므로 병합된 이름은 &quot;Bobby&quot;입니다.
>
>따라서 관련된 성 필드가 비어 있으므로 &quot;Bob&quot;(가장 최근 이름)을 고려할 수 없습니다. 가장 최근의 성과 이름의 조합이 최종 기록에 병합되었다.
