---
product: campaign
title: 게재 콘텐츠 로드
description: 게재 콘텐츠 로드 중
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 08febcbc-1703-4d36-89e1-32c903618084
TQID: 'https://experienceleague.adobe.com/iTopl-qZwqJdSMV-ZiJ3ymveNdCsAb8IR-SXQmt9VhI'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '414'
ht-degree: 2%
---
# 게재 콘텐츠 로드{#loading-delivery-content}

>[!BEGINSHADEBOX]

**이 페이지에서:** 외부 계정을 정의하고 S3, FTP 또는 SFTP 서버에서 HTML 파일을 다운로드한 다음 배달 활동 스크립트와 함께 로드하여 이 콘텐츠를 Adobe Campaign 게재에 쉽게 로드할 수 있는 방법을 알아봅니다.

>[!ENDSHADEBOX]

게재 콘텐츠를 Amazon S3, FTP 또는 SFTP 서버에 있는 HTML 파일에서 사용할 수 있는 경우 이 콘텐츠를 Adobe Campaign 게재에 쉽게 로드할 수 있습니다.

방법은 다음과 같습니다.

1. Adobe Campaign과 컨텐츠 파일을 호스팅하는 (S)FTP 서버 간의 연결을 아직 정의하지 않은 경우 **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**&#x200B;에서 새 S3, FTP 또는 SFTP 외부 계정을 만듭니다. 이 외부 계정에서 S3 또는 (S)FTP 서버에 대한 연결을 설정하는 데 사용되는 주소와 자격 증명을 지정합니다.

   다음은 S3 외부 계정의 예입니다.

   ![유형이 AWS S3, 서버, AWS 액세스 키 ID 및 비밀 액세스 키 필드인 외부 계정 만들기 양식](assets/delivery_loadcontent_filetransfertexamples3.png)

1. 새 워크플로(예: **[!UICONTROL Profiles and Targets]** > **[!UICONTROL Jobs]** > **[!UICONTROL Targeting workflows]**&#x200B;에서)를 만드십시오.
1. 워크플로우에 **[!UICONTROL File transfer]** 활동을 추가하고 다음을 지정하여 구성하십시오.

   * S3 또는 (S)FTP 서버에 연결하는 데 사용할 외부 계정입니다.
   * S3 또는 (S)FTP 서버에 있는 파일의 경로입니다.

   ![외부 계정 및 HTML 파일에 대한 서버 폴더 경로를 사용하여 파일 다운로드로 설정된 파일 전송 활동](assets/delivery_loadcontent_filetransfertexample.png)

1. **[!UICONTROL Delivery]** 활동을 추가하고 **[!UICONTROL File transfer]** 활동의 아웃바운드 전환에 연결합니다. 다음과 같이 구성합니다.

   * 게재: 필요에 따라 시스템에서 이미 생성된 특정 게재 또는 기존 템플릿을 기반으로 하는 새 게재가 될 수 있습니다.
   * 수신자: 이 예제에서는 타겟이 게재 자체에 지정된 것으로 간주됩니다.
   * 컨텐츠: 이전 활동에서 컨텐츠를 가져왔더라도 **[!UICONTROL Specified in the delivery]**&#x200B;을(를) 선택하십시오. 원격 서버에 있는 파일에서 직접 콘텐츠를 가져오기 때문에 워크플로우에서 처리할 때 해당 콘텐츠에 대한 식별자가 없으며 인바운드 이벤트에서 온 것으로 식별할 수 없습니다.
   * 수행할 작업: **[!UICONTROL Save]**&#x200B;을(를) 선택하여 게재를 저장하고 워크플로우를 실행한 후 **[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]**&#x200B;에서 액세스할 수 있습니다.

   ![템플릿에서 새 게재를 사용한 게재 활동, 게재 및 작업 저장에 지정된 콘텐츠](assets/delivery_loadcontent_activityexample.png)

1. **[!UICONTROL Delivery]** 활동의 **[!UICONTROL Script]** 탭에서 다음 명령을 추가하여 가져온 파일의 내용을 게재에 로드합니다.

   ```
   delivery.content.html.source=loadFile(vars.filename)
   ```

   ![delivery.content.html.source=loadFile(vars.filename)](assets/delivery_loadcontent_script.png) 명령을 사용한 배달 활동의 스크립트 탭

1. 워크플로우를 저장하고 실행합니다. **[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]**&#x200B;에서 로드된 콘텐츠가 있는 새 게재가 만들어집니다.

