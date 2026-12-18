---
title: 중간 소싱 인프라의 SMS
description: 중간 소싱 인프라에서 SMS 게재를 구성하는 방법을 알아봅니다
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: b5eb9eaa-0ca8-478c-9ed5-e5006e9b5609
TQID: 'https://experienceleague.adobe.com/JMj3tFG6i-bWXlEGyvFzlNpAj4fZoqZC4mdej5N3Qcw'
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
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 0%
---
# 중간 소싱 인프라의 SMS {#sms-mid}

>[!BEGINSHADEBOX]

**이 페이지에서:** SMS 연산자, SMS 외부 계정 및 SMPP 외부 계정을 만들고 외부 계정을 참조하는 게재 템플릿을 구성하여 중간 소싱 인프라의 전송 프로세스를 간소화하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

중간 소싱 인프라를 사용하여 SMS 게재를 전송하려면 다음이 필요합니다.

1. 중간 서버의 SMS 연산자. [여기에서 만드는 방법 알아보기](#sms-operator-mid)
1. 이전에 만든 연산자를 사용할 마케팅 서버의 SMS 외부 계정입니다. [여기에서 만드는 방법 알아보기](#sms-external-account)
1. 채널 및 중간 소싱 게재 모드를 지정하는 중간 서버의 SMPP 외부 계정입니다. [여기에서 만드는 방법 알아보기](#smpp-external-account-mid)
1. 외부 계정을 참조하여 전송 프로세스를 간소화하는 게재 템플릿입니다. [여기에서 만드는 방법 알아보기](#sms-delivery-template)

## 중간 서버에서 SMS 연산자 생성 {#sms-operator-mid}

먼저 마케팅 서버의 SMS 외부 계정에서 사용할 SMS 연산자를 중간 서버에서 만들어야 합니다.

SMS 연산자를 만들려면 아래 단계를 수행합니다.

1. **[!UICONTROL Administration]** > **[!UICONTROL Access management]** > **[!UICONTROL Operators]**&#x200B;에서 **[!UICONTROL New]**&#x200B;을(를) 클릭하고 열린 새 창에서 양식을 채우십시오.

   * **[!UICONTROL Name (login)]** 및 **[!UICONTROL Label]**&#x200B;은(는) 필수입니다.
   * 암호는 필수가 아니지만 보안을 위해 매우 권장됩니다.

   이름(로그인)은 나중에 중간 서버에서 SMPP 외부 계정의 이름을 지정하는 데 사용됩니다.

   ![이름(로그인), 암호 및 레이블, 권한에 대한 추가 단추가 있는 중간 서버의 새 SMS 연산자 양식](assets/smsoperator_mid.png){zoomable="yes"}

1. **[!UICONTROL Groups and named rights]** 부분에서 **[!UICONTROL Add]** 단추를 클릭합니다.
새 창이 열리면 **[!UICONTROL Folder]** 목록에서 **[!UICONTROL Named rights]**&#x200B;을(를) 선택하고 오른쪽 목록에서 **[!UICONTROL ADMINISTRATION]**&#x200B;을(를) 선택합니다.

1. **[!UICONTROL Ok]** 단추를 클릭합니다.

   ![권한 관리가 선택된 그룹 또는 명명된 권한 추가 대화 상자](assets/smsoperator_rights.png){zoomable="yes"}

1. **[!UICONTROL Save]** 단추를 클릭하여 SMS 연산자 만들기를 완료합니다.

   관리 권한이 추가되고 저장 단추가 강조 표시된 ![SMS 연산자 양식](assets/smsoperator_save.png){zoomable="yes"}

이제 연산자 목록에서 확인할 수 있습니다.

![새 중간 sms 연산자(smsOperator)를 표시하는 연산자 목록](assets/smsoperator_list.png){zoomable="yes"}

## 마케팅 서버에 SMS 외부 계정 만들기 {#sms-external-account}

중간 인프라에서는 다음과 같이 마케팅 서버에 SMS 외부 계정을 만들어야 합니다

>[!IMPORTANT]
>
>여러 외부 SMS 계정에 동일한 계정과 암호를 사용하면 계정 간에 충돌과 겹칠 수 있습니다. [SMS 문제 해결 페이지](smpp-connection.md#sms-troubleshooting)에 대해 자세히 알아보세요.

1. **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**&#x200B;에서 **[!UICONTROL New]** 아이콘을 클릭합니다

   ![새 아이콘이 강조 표시된 관리 > 플랫폼의 외부 계정 목록](assets/sms_extaccount.png){zoomable="yes"}

1. 외부 계정의 **[!UICONTROL Label]** 및 **[!UICONTROL Internal name]**&#x200B;을(를) 설정합니다. 계정 유형을 **[!UICONTROL Routing]**(으)로 정의하고 **[!UICONTROL Enabled]** 상자를 선택한 다음 채널의 경우 **[!UICONTROL Mobile (SMS)]**&#x200B;을(를) 선택하고 게재 모드의 경우 **[!UICONTROL Mid-sourcing]**&#x200B;을(를) 선택합니다.

   ![외부 계정 일반 탭: 라우팅 유형, 사용, 모바일(SMS) 채널 및 중간 소싱 게재 모드](assets/mid_smsextaccount.png){zoomable="yes"}

1. **[!UICONTROL Mid-sourcing]** 탭에서 이전에 중간 서버에서 만든 중간 소싱 서버 URL 및 SMS 연산자로 양식을 채웁니다.

   **[!UICONTROL Test the connection]** 단추를 클릭하여 연결을 확인합니다.

   ![서버 URL, SMS 연산자 계정, 암호를 사용하고 연결 단추를 테스트하는 중간 소싱 탭](assets/midtab_smsextaccount.png){zoomable="yes"}

1. **[!UICONTROL Save]**&#x200B;을(를) 클릭합니다.

## 중간 서버에서 SMPP 외부 계정 만들기 {#smpp-external-account-mid}

>[!IMPORTANT]
>
>여러 외부 SMS 계정에 동일한 계정과 암호를 사용하면 계정 간에 충돌과 겹칠 수 있습니다. [SMS 문제 해결 페이지](smpp-connection.md#sms-troubleshooting)를 참조하세요.

이제 목표는 중간 서버에서 SMPP 외부 계정을 설정하는 것입니다.

이렇게 하려면 아래 단계를 수행합니다.

1. 중간 서버의 **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**&#x200B;에서 **[!UICONTROL New]** 아이콘을 클릭합니다

1. 외부 계정의 **[!UICONTROL Label]** 및 **[!UICONTROL Internal name]**&#x200B;을(를) 설정합니다.

   >[!WARNING]
   >
   >내부 이름을 할당할 때 지정된 명명 규칙을 따라야 합니다. `SMS Operator Name_Internal Name of the Marketing SMS external account`.
   >

   계정 유형을 **[!UICONTROL Routing]**(으)로 정의하고 **[!UICONTROL Enabled]** 상자를 선택한 다음 채널의 경우 **[!UICONTROL Mobile (SMS)]**&#x200B;을(를) 선택하고 게재 모드의 경우 **[!UICONTROL Bulk delivery]**&#x200B;을(를) 선택합니다.
   ![중간 서버 외부 계정 일반 탭: 라우팅 유형, 사용, 모바일(SMS) 채널 및 대량 게재 모드](assets/mid_extaccount.png){zoomable="yes"}

1. **[!UICONTROL Mobile]** 탭에서 **[!UICONTROL Extended generic SMPP]**&#x200B;을(를) **[!UICONTROL Connector]** 드롭다운 목록에 유지합니다.

   기본적으로 **[!UICONTROL Send messages through a dedicated process]** 상자가 선택되어 있습니다.

   ![확장된 일반 SMPP 커넥터가 있는 모바일 탭 및 전용 프로세스를 통해 메시지 전송 확인](assets/sms_extaccount_connector.png){zoomable="yes"}

   연결을 설정하려면 이 양식의 탭을 채워야 합니다. 자세한 내용은 [SMPP 외부 계정에 대해 자세히 알아보세요](smpp-external-account.md#smpp-connection-settings).

## 게재 템플릿 구성 {#sms-delivery-template}

SMS 게재를 쉽게 만들려면 모든 설정을 참조하는 SMS 게재 템플릿을 만드십시오.

마케팅 서버의 **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]**&#x200B;에서 기존 모바일 게재 템플릿을 마우스 오른쪽 단추로 클릭하고 **[!UICONTROL Duplicate]**&#x200B;을(를) 선택합니다.

![모바일(SMS) 템플릿에 대한 컨텍스트 메뉴에서 중복이 선택된 게재 템플릿 목록](assets/sms_template_duplicate.png){zoomable="yes"}

템플릿의 **[!UICONTROL Label]** 및 **[!UICONTROL Internal name]**&#x200B;을(를) 쉽게 인식하도록 변경하고 **[!UICONTROL Properties]** 단추를 클릭하십시오.

![레이블 및 내부 이름 필드와 속성 버튼이 강조 표시된 중복 게재 템플릿](assets/sms_template_name.png){zoomable="yes"}

**[!UICONTROL General]** 탭의 **[!UICONTROL Routing]**&#x200B;에서 SMPP 외부 계정을 선택합니다.

![라우팅 필드가 SMPP 외부 계정으로 설정된 배달 속성 일반 탭](assets/mid_template.png){zoomable="yes"}

**[!UICONTROL SMS]** 탭에서 선택적 매개 변수를 템플릿에 추가할 수 있습니다.

![일반 매개 변수와 선택적 SMPP 매개 변수(TLV)가 있는 배달 속성 SMS 탭](assets/sms_template_properties.png){zoomable="yes"}

[이 SMS 탭 구성에 대해 자세히 알아보세요](sms-delivery-settings.md).
