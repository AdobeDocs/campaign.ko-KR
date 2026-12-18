---
product: campaign
title: 인바운드 이메일
description: 인바운드 이메일 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 6cc2c415-1886-4f31-8020-dbaf97a3cc43
TQID: 'https://experienceleague.adobe.com/5Kmhzi-ZkvEhkzJr6LGk-wPo8EPWsbUOjHwPymcNGtA'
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
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '419'
ht-degree: 0%
---
# 인바운드 이메일{#inbound-emails}

>[!BEGINSHADEBOX]

**이 페이지에서:** POP3 메일 서버에서 전자 메일 메시지를 다운로드하고 처리할 수 있도록 POP3 서버 매개 변수를 입력하고, 각 메시지의 처리를 스크립팅하고, 일정 및 만료일을 설정하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**인바운드 이메일** 활동을 통해 POP3 메일 서버에서 이메일 메시지를 다운로드하고 처리할 수 있습니다.

![POP3 서버, 외부 계정 및 스크립트 필드가 있는 인바운드 전자 메일 활동 대화 상자](assets/email_rec_edit_1.png)

**인바운드 전자 메일** 활동의 첫 번째 탭에서는 POP3 서버의 매개 변수를 입력하고 각 메시지를 받을 때 실행할 스크립트를 입력할 수 있습니다. 두 번째 탭에서는 활동에 일정을 지정할 수 있으며 세 번째 탭에서는 활동 만료 조건을 정의합니다.

1. **[!UICONTROL Inbound Emails]**

   * **[!UICONTROL Use an external account]**

     이 옵션이 활성화되면 연결 매개 변수를 입력하는 대신 외부 POP3 계정을 선택할 수 있습니다. **[!UICONTROL External account]** 필드는 전자 메일 서비스에 연결하는 데 사용할 외부 POP3 계정을 지정합니다. 이 필드는 &#39;외부 계정 사용&#39; 옵션이 활성화된 경우에만 표시됩니다.

     이 옵션을 선택하지 않으면 다음 매개 변수를 지정해야 합니다.

     ![POP3 서버, POP3 계정, 암호 및 포트 필드가 있는 POP3 서버 섹션](assets/email_rec_edit_1b.png)

     * **[!UICONTROL POP3 server]**

       POP3 서버 이름.

     * **[!UICONTROL POP3 account]**

       사용자 이름.

     * **[!UICONTROL Password]**

       사용자 계정 암호.

     * **[!UICONTROL Port]**

       POP3 연결 포트 번호. 기본 포트는 110입니다.

   * **[!UICONTROL Stop as soon as email is processed]**

     이 옵션을 사용하면 이메일을 하나씩 처리할 수 있습니다. 활동은 전환을 한 번만 활성화한 다음 처리를 완료하여 처리되지 않은 메시지를 서버에 남깁니다.

1. **[!UICONTROL Script]**

   스크립트를 사용하여 메시지를 처리하고 메시지 콘텐츠에 따라 다양한 작업을 수행할 수 있습니다. 스크립트는 각 메시지에 대해 실행되며 메시지에 대해 수행할 작업(메시지 남기기 또는 삭제)과 아웃바운드 전환 활성화를 결정할 수 있습니다.

   반환 코드는 다음 값 중 하나여야 합니다.

   * 1 - 서버에서 메시지를 삭제하고 아웃바운드 전환을 활성화합니다.
   * 2 - 서버에 메시지를 남겨 두고 아웃바운드 전환을 활성화합니다.
   * 3 - 서버에서 메시지를 삭제합니다.
   * 4 - 서버에 메시지를 둡니다.

   메시지의 내용은 전역 **[!UICONTROL mailMessage]** 변수에서 액세스할 수 있습니다.

1. **[!UICONTROL Schedule]**

   활동의 일정을 정의하려면 **[!UICONTROL Scheduling]** 탭을 클릭하고 **[!UICONTROL Plan execution]**&#x200B;을(를) 확인합니다. **[!UICONTROL Change]** 단추를 클릭하여 일정을 구성합니다.

   예약 구성은 예약 활동과 동일합니다. [스케줄러](scheduler.md)을(를) 참조하세요.

1. **[!UICONTROL Expiration]**

   **[!UICONTROL Expiration]** 탭을 통해 만료 지연을 정의할 수 있습니다.

   ![지연 및 만료 옵션을 표시하는 만료 형식 목록이 있는 인바운드 전자 메일 만료 탭](assets/email_rec_edit_3.png)

   구성은 예약 활동과 동일합니다. [만료](define-approvals.md)을 참조하세요.
