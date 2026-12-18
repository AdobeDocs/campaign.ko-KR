---
title: SMS 증명 보내기
description: SMS 게재 증명을 보내는 방법 알아보기
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: d2ec4d92-7f00-47c8-98e6-0613d6387de0
TQID: 'https://experienceleague.adobe.com/mAVky406-MXlkv76bqxfmolzhemVCUYKhQF1ESceRdE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 1%
---
# SMS 게재 증명 보내기 {#sms-proof}

>[!BEGINSHADEBOX]

**이 페이지에서:** 특정 증명 대상, 주소 대체 또는 시드 주소를 사용하여 SMS 게재 증명을 보내는 방법을 알아보고, 대상자에게 콘텐츠를 보내기 전에 콘텐츠가 승인되었는지 확인하기 위해 분석을 실행합니다.

>[!ENDSHADEBOX]

Adobe은 게재 유효성 검사 주기를 설정할 것을 적극 권장합니다. 대상자에게 콘텐츠를 보내기 전에 콘텐츠가 승인되었는지 확인하십시오.

SMS 게재에 대한 증명을 전송하여 유효성을 검사할 수 있습니다.

1. **[!UICONTROL Send a proof]** 단추를 클릭하면 창이 열립니다.

   ![특정 증명 대상, 주소 대체, 시드 주소 또는 두 가지 모두와 같은 타겟팅 모드 목록이 있는 증명 대화 상자를 보냅니다](assets/proof_targeting.png){zoomable="yes"}

   증명을 보낼 수 있는 모드가 여러 개 있습니다.

   * **[!UICONTROL Definition of a specific proof target]**: 데이터베이스의 주소를 증명 대상으로 필터링하여 쿼리할 수 있습니다.
   * **[!UICONTROL Substitution of the address]**: 테스트 주소를 입력하고 대상 받는 사람 데이터를 사용하여 콘텐츠의 유효성을 검사할 수 있습니다. 대체 주소는 수동으로 입력하거나 드롭다운 목록에서 선택할 수 있습니다. 연결된 [열거형](../../config/enumerations.md)은(는) **[!UICONTROL Substitution address (rcpAddress)]**&#x200B;입니다.
     기본적으로 대체는 임의로 수행되지만 **[!UICONTROL Detail]** 아이콘을 통해 기본 대상에서 특정 받는 사람을 선택할 수 있습니다.
   * **[!UICONTROL Seed addresses]**: 시드 주소에 액세스하여 증명 대상이 될 수 있도록 해줍니다. 이러한 주소는 파일에서 가져오거나 수동으로 입력할 수 있습니다.
   * **[!UICONTROL Specific target and Seed addresses]**: 받는 사람의 시드 주소와 주소를 결합할 수 있습니다.

1. **[!UICONTROL Targeting mode]**&#x200B;을(를) 선택한 후 그에 따라 증명 주소를 추가하십시오.

   아래 예제에서 **[!UICONTROL Definition of a specific proof target]**&#x200B;을(를) 선택하고 받는 사람을 추가합니다.

   ![한 명의 받는 사람이 추가되고 분석 단추가 있는 특정 증명 대상 모드의 정의에서 증명 대화 상자를 보냅니다](assets/proof_recipient.png){zoomable="yes"}

1. **[!UICONTROL Analyze]** 버튼을 클릭합니다.
Adobe Campaign은 증명 전송을 확인하기 전에 모든 제어를 수행합니다. 분석이 끝나면 **[!UICONTROL Confirm delivery]** 단추를 클릭할 수 있습니다.

   ![분석 후 증명 대화 상자 보내기: 준비가 완료됨, 전송할 메시지 1개, 분석 로그 및 게재 확인 단추](assets/proof_analyze.png){zoomable="yes"}

1. SMS 게재 증명을 보내려면 **[!UICONTROL Confirm delivery]** 버튼을 클릭하세요.

이 단계에서 문제가 해결되면 앞으로 이동하여 [SMS 게재를 대상자에게 보내기](sms-audience.md)할 수 있습니다.
