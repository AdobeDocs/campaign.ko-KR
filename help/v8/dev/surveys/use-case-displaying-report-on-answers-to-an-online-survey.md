---
product: campaign
title: '사용 사례: 온라인 설문 조사 응답에 대한 보고서 표시'
description: '사용 사례: 온라인 설문 조사 응답에 대한 보고서 표시'
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 6be12518-86d1-4a13-bbc2-b2ec5141b505
TQID: 'https://experienceleague.adobe.com/8JCloZIvg2WQsoFoEq6zYnDcrUOSBXCXlrkF2hY0xhc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 0%
---
# 사용 사례: 온라인 설문 조사 응답에 대한 보고서 표시{#use-case-displaying-report-on-answers-to-an-online-survey}

>[!BEGINSHADEBOX]

**이 페이지에서:** 목록에서 설문 조사 답변을 수집하는 워크플로를 만들고, 목록에서 큐브를 만들고, 응답 분류를 볼 수 있도록 피벗 테이블을 사용하여 보고서를 만드는 방법을 알아봅니다.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>[Campaign FFDA 배포](../../architecture/enterprise-deployment.md)에 대한 설문 조사를 사용할 수 없습니다.



Adobe Campaign 설문 조사에 대한 답변은 전용 보고서를 사용하여 수집하고 분석할 수 있습니다.

다음 예제에서는 온라인 설문 조사에 대한 답변을 수집하여 피벗 테이블에 표시하려고 합니다.

다음 단계를 적용합니다.

1. 설문 조사에 대한 응답을 복구하고 목록에 저장하는 워크플로우를 만듭니다.
1. 목록의 데이터를 사용하여 큐브 생성.
1. 피벗 테이블을 사용하여 보고서를 만들고 답변 분류를 봅니다.

이 사용 사례를 시작하기 전에 분석할 수 있는 설문 조사 및 답변 세트에 액세스할 수 있어야 합니다.

>[!NOTE]
>
>이 사용 사례는 **Survey Manager** 옵션을 얻은 경우에만 구현할 수 있습니다. 사용권 계약을 확인하십시오.

## 1단계 - 데이터 수집 및 저장 워크플로우 만들기 {#step-1---creating-the-data-collection-and-storage-workflow}

설문 조사에 대한 답변을 수집하려면 다음 단계를 적용합니다.

1. 워크플로우를 만들고 **[!UICONTROL Answers to a survey]** 활동을 배치합니다. 이 활동 사용에 대한 자세한 내용은 [수집된 데이터 사용](publish-track-and-use-collected-data.md#using-the-collected-data)을 참조하세요.
1. 활동을 편집하고 분석할 답변이 있는 설문 조사를 선택합니다.
1. 모든 정보를 수집하려면 **[!UICONTROL Select all the answer data]** 옵션을 활성화하십시오.

   ![온라인 설문 조사 워크플로우에서 설문 조사를 선택하고 모든 응답 데이터 선택을 사용하도록 설정한 설문 조사 응답 활동.](assets/reporting_usecase_1_01.png)

1. 추출할 열을 선택합니다(이 경우 보관된 필드를 모두 선택). 답변이 포함된 필드입니다.

   ![출력 열에 추가할 보관된 필드를 선택할 수 있는 추가 열 선택 대화 상자](assets/reporting_usecase_1_02.png)

1. 답변 컬렉션 상자가 구성되면 데이터를 저장할 **[!UICONTROL List update]** 유형 활동을 배치합니다.

   ![설문 조사 응답 활동이 목록 업데이트 활동으로 전환되어 연결된 워크플로우입니다.](assets/reporting_usecase_1_04.png)

   이 활동에서 업데이트할 목록을 지정하고 **[!UICONTROL Purge and re-use the list if it exists (otherwise add to the list)]** 옵션의 선택을 취소하십시오. 답변이 기존 표에 추가됩니다. 이 옵션을 사용하면 큐브의 목록을 참조할 수 있습니다. 각 업데이트에 대해 목록에 연결된 스키마가 다시 생성되지 않으므로 이 목록을 사용하는 큐브의 무결성을 보장합니다.

   ![목록 업데이트 대화 상자 삭제 및 목록 사용 옵션이 삭제되어 목록에 응답이 추가됩니다.](assets/reporting_usecase_1_03.png)

1. 워크플로우를 시작하여 구성을 확인합니다.

   ![목록 업데이트에 연결된 설문 조사 응답이 있는 온라인 설문 조사 워크플로 다이어그램, 시작할 준비가 되었습니다.](assets/reporting_usecase_1_05.png)

   지정된 목록이 생성되고 설문 조사 응답에 대한 스키마를 포함합니다.

1. 일별 답변 수집과 목록 업데이트를 자동화하는 스케줄러를 추가합니다.

   **[!UICONTROL List update]** 및 **[!UICONTROL Scheduler]** 활동에 대한 자세한 내용은에 설명되어 있습니다.

## 2단계 - 큐브, 큐브 측정 단위 및 큐브 표시기 만들기 {#step-2---creating-the-cube--its-measures-and-its-indicators}

그런 다음 큐브를 만들고 해당 측정 단위를 구성할 수 있습니다. 이 측정 단위는 보고서에 표시될 지표를 만드는 데 사용됩니다. 큐브를 만들고 구성하는 방법에 대한 자세한 내용은 [큐브로 시작](../../reporting/gs-cubes.md)을 참조하세요.

이 예에서 큐브는 이전에 만든 워크플로우에서 제공한 목록의 데이터를 기반으로 합니다.

![선택한 목록과 WEB REP 목록을 팩트 목록으로 사용하여 큐브 대화 상자가 온라인 설문 조사에 응답합니다.](assets/reporting_usecase_2_01.png)

보고서에 표시할 차원 및 측정값을 정의합니다. 여기에서는 계약일자와 피신청인의 국가를 표시하고자 한다.

![국가 및 차트가 있는 큐브 차원 탭과 답변이 있는 측정값 탭, 2016년 계약 및 2017년 계약](assets/reporting_usecase_2_02.png)

**[!UICONTROL Preview]** 탭에서는 보고서의 렌더링을 제어할 수 있습니다.

## 3단계 - 보고서 만들기 및 테이블 내 데이터 레이아웃 구성 {#step-3---creating-the-report-and-configuring-the-data-layout-within-the-table}

그런 다음 이 큐브를 기반으로 보고서를 만들고 데이터 및 정보를 처리할 수 있습니다.

![Answers Online 설문 조사 큐브 서식 파일을 선택하고 만들기 단추를 사용하여 새 보고서 페이지를 만듭니다.](assets/reporting_usecase_3_01.png)

필요에 따라 정보를 표시하도록 조정하십시오.

![국가별 2016 및 2017 계약 건수의 온라인 설문 조사 보고서 테이블(행에 국가 차원 포함).](assets/reporting_usecase_3_02.png)
