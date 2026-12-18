---
product: campaign
title: Adobe Experience Manager 통합 구성
description: Campaign-AEM 통합 구성 방법 알아보기
feature: Experience Manager Integration
version: Campaign v8, Campaign Classic v7
audience: integrations
content-type: reference
exl-id: 54ee88b2-e646-4fb9-abec-957f0096f15f
TQID: 'https://experienceleague.adobe.com/9IREhm2ZwMGCGIMbTQYOpSA4PiLxoJOVPQty4WreUWY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 4%
---
# Campaign-AEM 통합 구성{#configuring-the-integration}

>[!BEGINSHADEBOX]

**이 페이지에서:** AEM 통합 패키지를 설치하고, 외부 계정을 구성하고, AEM 리소스를 필터링하여 Adobe Campaign에서 사용하도록 특별히 설계된 Experience Manager 콘텐츠를 검색하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

## Adobe Campaign의 구성 단계 {#configuring-in-adobe-campaign}

이 두 솔루션을 함께 사용하려면 서로 연결하도록 구성해야 합니다.

Adobe Campaign에서 구성을 시작하려면 아래 단계를 따르십시오.

1. [Adobe Campaign에서 AEM 통합 패키지 설치](#install-the-aem-integration-package-in-adobe-campaign)
1. [외부 계정 구성](#configure-the-external-account)
1. [AEM 리소스 필터링 구성](#configure-aem-resources-filtering)

개인화 필드 및 블록 관리와 같은 고급 구성용. Adobe Experience Manager [설명서](https://helpx.adobe.com/kr/experience-manager/6-5/sites/administering/using/campaignonpremise.html)를 참조하세요.

### Adobe Campaign에서 AEM 통합 패키지 설치 {#install-the-aem-integration-package-in-adobe-campaign}

먼저 **[!UICONTROL AEM integration]** 패키지를 설치해야 합니다.

1. Adobe Campaign 인스턴스의 위쪽 도구 모음에서 **[!UICONTROL Tools]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL Tools > Advanced > Import package...]**&#x200B;을(를) 선택합니다.

   ![](assets/aem_config_1.png)

1. **[!UICONTROL Install a standard package]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL AEM integration]**&#x200B;을(를) 선택한 다음 **[!UICONTROL Next]** 단추를 클릭합니다.

   ![](assets/aem_config_2.png)

1. 다음 창에서 **[!UICONTROL Start]** 단추를 클릭하여 패키지 설치를 시작합니다. 설치가 완료되면 창을 닫습니다.

### AEM 연산자에 대한 보안 영역 구성 {#configure-the-security-zone-for-aem-operator}

**[!UICONTROL AEM integration]** 패키지는 Campaign에서 **[!UICONTROL aemserver]** 연산자를 설정합니다. 이 연산자는 Adobe Experience Manager 서버를 Adobe Campaign에 연결하는 데 사용됩니다.

Adobe Experience Manager을 통해 Adobe Campaign에 연결하려면 이 연산자에 대한 보안 영역을 구성해야 합니다.

[Adobe 고객 지원 센터](https://helpx.adobe.com/kr/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html) 팀에 문의하여 보안 영역을 구성하고 Adobe Experience Manager에서 로그인 및 암호를 사용하여 Adobe Campaign에 연결할 수 있도록 하십시오. AEM 전용 보안 영역을 만드는 것이 좋습니다.

### 외부 계정 구성 {#configure-the-external-account}

**[!UICONTROL AEM integration]** 패키지가 Adobe Experience Cloud에 대한 외부 계정을 만들었습니다. 이제 Adobe Experience Manager 인스턴스와 연결하도록 구성해야 합니다.

AEM 외부 계정을 구성하려면 아래 단계를 수행합니다.

1. **[!UICONTROL Explorer]** 버튼을 클릭합니다.

   ![](assets/aem_config_3.png)

1. **[!UICONTROL Administration > Platform > External accounts]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL External account]** 목록에서 **[!UICONTROL AEM instance]**&#x200B;을(를) 선택합니다.
1. AEM 작성 인스턴스에 대한 매개 변수를 입력합니다.

   * **[!UICONTROL Server]**
   * **[!UICONTROL Account]**
   * **[!UICONTROL Password]**

   >[!NOTE]
   >
   >**[!UICONTROL Server]** 주소가 뒤쪽 슬래시로 끝나지 않아야 합니다.

   ![](assets/aem_config_4.png)

1. **[!UICONTROL Enabled]** 상자를 선택합니다.
1. **[!UICONTROL Save]** 버튼을 클릭합니다.

### AEM 리소스 필터링 구성 {#configure-aem-resources-filtering}

**AEMResourceTypeFilter** 옵션은 Adobe Campaign에서 사용할 수 있는 Experience Manager 리소스 유형을 필터링하는 데 사용됩니다. 이를 통해 Adobe Campaign은 Adobe Campaign에서만 사용하도록 특별히 설계된 Experience Manager 콘텐츠를 검색할 수 있습니다.

**[!UICONTROL AEMResourceTypeFilter]** 옵션이 구성되어 있는지 확인하려면:

1. **[!UICONTROL Explorer]** 버튼을 클릭합니다.
1. **[!UICONTROL Administration > Platform > Options]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL Options]** 목록에서 **[!UICONTROL AEMResourceTypeFilter]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL Value (text)]** 필드의 경로는 다음과 같아야 합니다.

   ```
   mcm/campaign/components/newsletter,mcm/campaign/components/campaign_newsletterpage,mcm/neolane/components/newsletter
   ```

   또는 경우에 따라:

   ```
   mcm/campaign/components/newsletter
   ```

   ![](assets/aem_config_5.png)

## Adobe Experience Manager의 구성 단계 {#configuring-in-adobe-experience-manager}

Adobe Experience Manager에서 구성을 시작하려면 아래 단계를 따르십시오.

1. AEM 작성 인스턴스에서 AEM 게시 인스턴스로 복제하도록 **복제**&#x200B;를 구성합니다.

   복제를 구성하는 방법에 대해 알아보려면 Adobe Experience Manager [설명서](https://helpx.adobe.com/kr/experience-manager/6-5/sites/deploying/using/replication.html)를 참조하세요.

1. 전용 **Cloud Service**&#x200B;을(를) 구성하여 Adobe Experience Manager을 Adobe Campaign에 연결합니다.

   Cloud Services를 통해 두 솔루션을 연결하는 방법에 대해 알아보려면 Adobe Experience Manager [설명서](https://helpx.adobe.com/kr/experience-manager/6-5/sites/administering/using/campaignonpremise.html#ConfiguringAdobeExperienceManager) 를 참조하십시오.

1. **외부화 서비스**&#x200B;를 구성하십시오.

   구성 방법에 대해 알아보려면 Adobe Experience Manager [설명서](https://helpx.adobe.com/kr/experience-manager/6-5/sites/developing/using/externalizer.html)를 참조하세요.
