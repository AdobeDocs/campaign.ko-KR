---
product: campaign
title: 파일 압축 및 암호화
description: Campaign 워크플로우에서 내보낸 파일을 압축 및 암호화하고 가져온 파일의 압축을 풀고 해독하는 방법을 알아봅니다
feature: Data Management, Encryption
version: Campaign v8, Campaign Classic v7
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 4596638c-d75a-4e07-a2d8-5befcaad3430
TQID: 'https://experienceleague.adobe.com/mnkVYu3ibG6yFi1Zd5q1b1-CnzdheG8xvmM8q92-8vQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: d0dbac2b-cbd2-42b3-956e-60af02966728
    internal-label: Encryption
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1281'
ht-degree: 7%
---

# 파일 압축 및 암호화 {#compress-and-encrypt-files}

>[!BEGINSHADEBOX]

**이 페이지에서:** 데이터를 암호화된 파일로 SFTP 서버로 내보내고 외부 시스템에서 암호화된 데이터를 가져올 수 있도록 내보내기 전에 파일을 압축하거나 암호화하고 가져오기 전에 압축을 해제하거나 해독하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign을 사용하면 압축 또는 암호화된 파일을 내보내고 압축 또는 암호화된 파일을 가져올 수 있습니다. 파일을 내보낼 때 파일에 후처리를 적용하거나 파일을 로드하기 전에 전처리를 적용합니다.

## 필수 구성 요소 {#prerequisites}

파일을 압축, 압축 해제, 암호화 또는 해독하려면:

1. [Campaign 컨트롤 패널](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=ko){target="_blank"}을(를) 사용하여 GPG 키를 관리합니다.

   * 내보낸 데이터를 **암호화**&#x200B;하려면 인스턴스의 GPG 키 쌍을 설치하십시오. [자세히 알아보기](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=ko#encrypting-data){target="_blank"}
   * 가져온 데이터를 **해독**&#x200B;하려면 공개/개인 키 쌍을 생성하십시오. [자세히 알아보기](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=ko#decrypting-data){target="_blank"}

   >[!NOTE]
   >
   >Campaign 컨트롤 패널은 관리자 사용자만 액세스할 수 있습니다. 사용자에게 관리자 권한을 부여하는 단계는 [이 페이지](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=ko#discover-control-panel){target="_blank"}에 자세히 설명되어 있습니다. [Campaign 컨트롤 패널에 대해 자세히 알아보기](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/key-features.html?lang=ko){target="_blank"}.

1. 서버에 필요한 유틸리티(예: GPG 또는 GZIP)를 설치하려면 [Adobe 고객 지원 센터](https://helpx.adobe.com/kr/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html){target="_blank"}에 문의하십시오.

## 내보내기 전에 파일 압축 또는 암호화 {#zipping-or-encrypting-a-file}

Adobe Campaign을 사용하면 압축 또는 암호화된 파일을 내보낼 수 있습니다. **[!UICONTROL Data extraction (file)]** 활동을 통해 내보내기를 정의할 때 파일을 압축하거나 암호화하는 후 처리를 정의할 수 있습니다.

그런 다음 활동의 **[!UICONTROL Script]** 탭 또는 **[!UICONTROL JavaScript code]** 활동에서 명령 또는 코드를 사용할 수 있습니다. 아래 사용 사례에 예가 나와 있습니다.

**관련 항목:**

* [가져오기 전에 파일 압축 풀기 또는 암호 해독](#unzipping-or-decrypting-a-file-before-processing)
* [데이터 추출(파일) 활동](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=ko){target="_blank"}

### 사용 사례: Campaign 컨트롤 패널에 설치된 키를 사용하여 데이터 암호화 및 내보내기 {#use-case-gpg-encrypt}

이 사용 사례에서는 Campaign 컨트롤 패널에 설치된 키를 사용하여 데이터를 암호화하고 내보내기 위한 워크플로우를 빌드합니다.

![](assets/how-to-video.png) [비디오에서 이 기능 살펴보기](#video-encrypt)

이 사용 사례를 수행하는 단계는 다음과 같습니다.

1. GPG 유틸리티를 사용하여 GPG 키 쌍(공개/비공개)을 생성한 다음 공개 키를 Campaign 컨트롤 패널에 설치합니다. 자세한 단계는 [Campaign 컨트롤 패널 설명서](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=ko#encrypting-data)에서 확인할 수 있습니다.

1. Campaign에서 데이터를 내보내는 워크플로우를 빌드하고 Campaign 컨트롤 패널을 통해 설치된 개인 키를 사용하여 암호화합니다. 이를 위해 다음과 같은 워크플로우를 빌드합니다.

   ![](assets/gpg-workflow-encrypt.png)

   * **[!UICONTROL Query]** 활동: 이 예제에서는 내보내려는 데이터베이스의 데이터를 대상으로 하는 쿼리를 실행하려고 합니다.
   * **[!UICONTROL Data extraction (file)]** 활동: 데이터를 파일로 추출합니다.
   * **[!UICONTROL JavaScript code]** 활동: 추출할 데이터를 암호화합니다.
   * **[!UICONTROL File transfer]** 활동: 외부 소스(이 예에서는 SFTP 서버)로 데이터를 보냅니다.

1. 데이터베이스에서 원하는 데이터를 타겟팅하도록 **[!UICONTROL Query]** 활동을 구성하십시오. [Campaign v8 설명서](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=ko){target="_blank"}를 참조하세요.

1. **[!UICONTROL Data extraction (file)]** 활동을 연 다음 필요에 따라 구성합니다. 활동을 구성하는 방법에 대한 전체적인 개념은 [Campaign v8 설명서](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=ko){target="_blank"}에서 확인할 수 있습니다.

   ![](assets/gpg-data-extraction.png)

1. **[!UICONTROL JavaScript code]** 활동을 연 다음 아래의 명령을 복사하여 붙여 넣어 추출할 데이터를 암호화합니다.

   >[!IMPORTANT]
   >
   >명령의 **fingerprint** 값을 Campaign 컨트롤 패널에 설치된 공개 키의 지문으로 바꾸십시오.

   ```
   var cmd='gpg ';
   cmd += ' --trust-model always';
   cmd += ' --batch --yes';
   cmd += ' --recipient fingerprint';
   cmd += ' --encrypt --output ' + vars.filename + '.gpg ' + vars.filename;
   execCommand(cmd,true);
   vars.filename=vars.filename + '.gpg'
   ```

   ![](assets/gpg-script.png)

1. **[!UICONTROL File transfer]** 활동을 연 다음 파일을 보낼 SFTP 서버를 지정합니다. 활동을 구성하는 방법에 대한 전체적인 개념은 [Campaign v8 설명서](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=ko){target="_blank"}에서 확인할 수 있습니다.

   ![](assets/gpg-file-transfer.png)

1. 이제 워크플로우를 실행할 수 있습니다. 실행되면 쿼리의 데이터 대상이 SFTP 서버로 암호화된 .gpg 파일로 내보내집니다.

### 튜토리얼 비디오 {#video-encrypt}

이 비디오는 GPG 키를 사용하여 데이터를 암호화하는 방법을 보여 줍니다.

>[!VIDEO](https://video.tv.adobe.com/v/41333?captions=kor&quality=12)

## 가져오기 전에 파일 압축 풀기 또는 암호 해독 {#unzipping-or-decrypting-a-file-before-processing}

Adobe Campaign을 사용하면 압축 또는 암호화된 파일을 가져올 수 있습니다. [데이터 로드(파일)](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=ko){target="_blank"}) 활동에서 읽기 전에 압축 풀기 또는 파일 해독 전처리를 정의할 수 있습니다.

>[!IMPORTANT]
>
>4Gb보다 큰 압축 파일은 압축을 풀 수 없습니다.

그런 다음 워크플로우에서 원하는 전처리 명령을 사용할 수 있습니다.

1. 워크플로우에서 **[!UICONTROL File transfer]** 활동을 추가하고 구성합니다.
1. **[!UICONTROL Data loading (file)]** 활동을 추가하고 파일 형식을 정의합니다.
1. **[!UICONTROL Pre-process the file]** 옵션을 선택합니다.
1. 적용할 전처리 명령을 선택합니다.
1. 다른 활동을 추가하여 파일에서 오는 데이터를 관리합니다.
1. 워크플로우를 저장하고 실행합니다.

아래 사용 사례에 예가 나와 있습니다.

**관련 항목:**

* [데이터 로드(파일) 활동](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=ko){target="_blank"}.
* [내보내기 전에 파일 압축 또는 암호화](#zipping-or-encrypting-a-file)

### 사용 사례: Campaign 컨트롤 패널에서 생성한 키를 사용하여 암호화된 데이터 가져오기 {#use-case-gpg-decrypt}

이 사용 사례에서는 Campaign 컨트롤 패널에서 생성된 키를 사용하여 외부 시스템에서 암호화된 데이터를 가져오기 위한 워크플로우를 빌드합니다.

![](assets/how-to-video.png) [비디오에서 이 기능 살펴보기](#video-decrypt)

이 사용 사례를 수행하는 단계는 다음과 같습니다.

1. Campaign 컨트롤 패널을 사용하여 키 쌍(공개/비공개)을 생성합니다. 자세한 단계는 [Campaign 컨트롤 패널 설명서](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=ko#decrypting-data)에서 확인할 수 있습니다.

   * 공개 키는 외부 시스템과 공유되며, 외부 시스템은 이 키를 사용하여 Campaign으로 전송할 데이터를 암호화합니다.
   * 개인 키는 Campaign에서 들어오는 암호화된 데이터를 해독하는 데 사용됩니다.

   ![](assets/gpg_generate.png)

1. 외부 시스템에서는 Campaign 컨트롤 패널에서 다운로드한 공개 키를 사용하여 데이터를 암호화하여 Campaign으로 가져옵니다.

1. Campaign에서 암호화된 데이터를 가져오고 Campaign 컨트롤 패널을 통해 설치된 개인 키를 사용하여 해독하는 워크플로우를 빌드합니다. 이를 위해 다음과 같은 워크플로우를 빌드합니다.

   ![](assets/gpg_import_workflow.png)

   * **[!UICONTROL File transfer]** 활동: 외부 소스에서 Campaign으로 파일을 전송합니다. 이 예에서는 SFTP 서버에서 파일을 전송하려고 합니다.
   * **[!UICONTROL Data loading (file)]** 활동: 파일에서 데이터베이스로 데이터를 로드하고 Campaign 컨트롤 패널에서 생성된 개인 키를 사용하여 암호를 해독합니다.

1. **[!UICONTROL File transfer]** 활동을 연 다음 암호화된 .gpg 파일을 가져올 외부 계정을 지정합니다.

   ![](assets/gpg_key_transfer.png)

   활동을 구성하는 방법에 대한 전체적인 개념은 [Campaign v8 설명서](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=ko){target="_blank"}에서 확인할 수 있습니다.


1. **[!UICONTROL Data loading (file)]** 활동을 연 다음 필요에 따라 구성합니다. 활동을 구성하는 방법에 대한 전체적인 개념은 [Campaign v8 설명서](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=ko){target="_blank"}에서 확인할 수 있습니다.

   들어오는 데이터를 해독하기 위해 활동에 전처리 단계를 추가합니다. 이렇게 하려면 **[!UICONTROL Pre-process the file]** 옵션을 선택한 다음 **[!UICONTROL Command]** 드롭다운 목록에서 **[!UICONTROL Decrypt]**&#x200B;을(를) 선택합니다.

   ![](assets/gpg_load.png)

   >[!NOTE]
   >
   >사용 가능한 명령을 변경해야 하는 경우 [Adobe 고객 지원 센터](https://helpx.adobe.com/kr/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html)에 연락하여 preProcessCommand 설정을 조정할 수 있습니다.

1. **[!UICONTROL OK]**&#x200B;을(를) 클릭하여 활동 구성을 확인합니다.

1. 이제 워크플로우를 실행할 수 있습니다. 일단 실행되면 워크플로우 로그에서 암호 해독이 실행되었고 파일의 데이터를 가져왔는지 확인할 수 있습니다.

   ![](assets/gpg_run.png)

### 튜토리얼 비디오 {#video-decrypt}

이 비디오는 GPG 키를 사용하여 데이터를 해독하는 방법을 보여 줍니다.

>[!VIDEO](https://video.tv.adobe.com/v/41364?captions=kor&quality=12)
