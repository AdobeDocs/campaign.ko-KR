---
title: 추적된 링크 구성
description: 게재에서 추적된 링크를 구성하는 방법에 대해 알아봅니다
feature: Monitoring
role: User, Developer
level: Beginner
exl-id: ed88e1d6-c0d5-4a85-9f3e-be670f4bcc10
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/VeDV3OsmWKOlAGNhUiDb5uDmjX0lXWa1RnA3KHm6F-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '654'
ht-degree: 5%
---
# 추적된 링크 구성 {#how-to-configure-tracked-links}

>[!BEGINSHADEBOX]

**이 페이지에서:** URL을 표시하고, 각 링크의 추적 모드와 범주를 설정하고, 수신자 동작을 추적하고 끊어진 링크를 방지할 수 있도록 URL을 구분 기호로 묶는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

각 게재에 대해 메시지 수신 및 메시지 콘텐츠에 삽입된 링크의 활성화를 추적할 수 있습니다. 이렇게 하면 수신자가 타겟팅된 게재 작업 이후 수신자의 동작을 추적할 수 있습니다.

>[!NOTE]
>
>개인화가 포함된 이메일 콘텐츠의 링크는 추적할 특정 구문이 필요합니다. [개인화된 링크 추적](personalized-links.md)에서 추적을 지원하고 개인화할 수 있는 전자 메일에 링크를 추가하는 방법에 대해 자세히 알아보세요.

메시지 추적은 기본적으로 활성화되어 있습니다. URL을 추적하는 방법을 개인화하려면 아래 단계를 따르십시오.

1. 메시지 콘텐츠 아래 배달 도우미의 아래 섹션에서 **[!UICONTROL Display URLs]** 옵션을 선택합니다.

   ![컨텐츠 아래에 URL 표시 옵션이 있는 HTML 컨텐츠 배달, 아직 선택되지 않음](assets/s_ncs_user_email_del_display_urls.png)

   추적된 URL 목록에서 URL을 선택하면 게재 콘텐츠에서 강조 표시됩니다. 단, 미러 페이지의 링크 및 기본적으로 제공되는 구독 취소 링크는 예외입니다.

   ![선택한 URL과 일치하는 링크가 게재 콘텐츠에서 강조 표시된 추적 URL 목록](assets/s_ncs_user_email_del_show_urls.png)

1. 메시지의 각 URL에 대해 추적을 활성화할지 여부를 선택합니다.

   >[!IMPORTANT]
   >
   >링크의 URL을 레이블로 사용할 경우 피싱으로 인한 거부 위험을 방지하기 위해 추적을 비활성화하는 것이 좋습니다.
   >
   >예를 들어 www.adobe.com URL이 메시지에 삽입되고 해당 URL에서 추적이 활성화되면 하이퍼텍스트 링크의 콘텐츠가 https://nlt.adobe.net/r/?id=xxxxxx으로 수정됩니다. 이는 수신자 메시지 클라이언트에 의해 사기라고 간주될 수 있음을 의미한다.

1. 필요한 경우 추적 레이블을 변경하고 레이블을 두 번 클릭한 다음 새 레이블을 입력합니다.

   >[!NOTE]
   >
   >게재 추적 시 정보 읽기를 간소화하도록 추적된 URL의 레이블과 레이블을 수정할 수 있습니다. 클릭 수를 계산할 때 이름이 같은 URL 두 개 또는 레이블 두 개가 함께 추가됩니다.

1. 필요한 경우 추적 모드를 변경하고 **[!UICONTROL Tracking]** 열에서 아래 표시된 대로 대상 링크와 일치하는 새 모드를 선택하십시오.

   ![URL의 추적 모드를 사용 가능에서 미러 페이지로 나열하는 추적 열 드롭다운](assets/s_ncs_user_select_tracking_mode.png)

   각 개별 URL에 대해 추적 모드를 다음 값 중 하나로 설정할 수 있습니다.

   * **[!UICONTROL Enabled]**: 이 URL에서 추적을 활성화합니다.
   * **[!UICONTROL Not tracked]**: 이 URL에 대한 추적을 비활성화합니다.
   * **[!UICONTROL Always enabled]**: 항상 이 URL의 추적을 활성화합니다. 이 정보는 다음에 URL이 향후 메시지 콘텐츠에 다시 나타나는 경우 해당 추적이 자동으로 활성화되도록 저장됩니다.
   * **[!UICONTROL Never tracked]**: 이 URL의 추적을 활성화하지 않습니다. 이 정보는 다음에 URL이 향후 메시지에 다시 나타나는 경우 해당 추적이 자동으로 비활성화되도록 저장됩니다.
   * **[!UICONTROL Opt-out]**: 이 URL을 옵트아웃 또는 구독 취소 URL로 간주합니다.
   * **[!UICONTROL Mirror page]**: 이 URL을 미러 페이지 URL로 간주합니다.

1. 또한 **[!UICONTROL Category]** 열의 드롭다운 목록에서 각 추적된 URL의 범주를 선택할 수 있습니다. 이러한 범주는 **[!UICONTROL URLs and click streams]** 보고서([URL 및 클릭 스트림](../reporting/delivery-reports.md#urls-and-click-streams) 참조)와 같이 보고서에 표시할 수 있습니다. 특정 열거형에 범주가 정의되어 있습니다. **[!UICONTROL urlCategory]**. [열거형 관리](../config/enumerations.md)에서 열거형으로 작업하는 방법에 대해 자세히 알아보세요.

## URL 구분 기호에 대한 우수 사례 {#url-delimiters}

추적 수식을 적용하기 전에 **[!UICONTROL Text content]** 탭에서 URL을 구분 기호로 묶는 것이 좋습니다. 이 탭에 입력하는 URL 구분 기호는 Adobe Campaign에서 문자 문자열 내에서 URL을 식별하는 데 사용됩니다. 다음 구분 기호 쌍을 사용할 수 있습니다.

* 괄호( )
* 대괄호 [ ]
* 중괄호 { }

이 예제에서는 URL https://www.adobe.com/kr 뒤에 세미콜론이 옵니다. 세미콜론은 수신자 이메일 클라이언트들에 의해 URL의 일부로서 해석될 수 있다. 그 결과 링크가 끊어질 수 있습니다. 이 문제를 방지하려면 다음 방법 중 하나로 URL을 구분 기호로 묶을 수 있습니다.

* (https://www.adobe.com/kr);
* [https://www.adobe.com/kr];
* {https://www.adobe.com/kr};
