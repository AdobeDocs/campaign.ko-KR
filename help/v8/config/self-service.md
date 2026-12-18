---
title: Campaign 컨트롤 패널
description: Campaign 컨트롤 패널 시작
feature: Control Panel, Monitoring
role: Admin
level: Beginner
exl-id: b8aa89ac-19f4-4df3-9f36-860aca61bea3
TQID: 'https://experienceleague.adobe.com/cAHOzLoUPZ4sRNzKa1MYQg8E5zaBB3XuBdTxrSTBlPU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 78%
---
# Campaign 컨트롤 패널 {#ac-control-panel}

>[!BEGINSHADEBOX]

**이 페이지에서:** Campaign Campaign 컨트롤 패널에 액세스하여 이를 사용하여 SFTP를 관리하고, 하위 도메인 및 인증서를 모니터링하며, Adobe에 연결하지 않고 설정을 변경할 수 있도록 인스턴스 설정을 관리하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Campaign 컨트롤 패널을 통해 각 인스턴스의 사용법을 추적하고 설정을 관리하여 Adobe Campaign의 제품 관리자로서 작업 효율을 높일 수 있습니다. 컨트롤 패널의 직관적인 인터페이스를 활용하면 주요 자산의 사용을 손쉽게 모니터링할 수 있을 뿐만 아니라 허용 목록에 IP 주소 추가, SFTP 스토리지 모니터링, 키 관리 등의 관리 작업도 수행할 수 있습니다.

컨트롤 패널에서 제공되는 주요 이점은 다음과 같습니다.

* Adobe에 문의하지 않고도 직접 설정을 빠르게 변경할 수 있습니다.
* 상황별로 다양한 비즈니스 요구 사항에 따라 설정을 구성할 수 있습니다.
* 필요에 따라 액세스 설정을 제어하여 보안을 강화할 수 있습니다.

또한 Campaign Campaign 컨트롤 패널을 사용하여 IP 허용 목록, URL 권한 등 인스턴스 설정을 구성하고 인스턴스에 대한 정보를 검색할 수 있습니다.

자세한 내용은 [Campaign Campaign 컨트롤 패널 설명서](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=ko){target="_blank"}를 참조하세요.

## 컨트롤 패널에는 어떻게 액세스하나요? {#ac-control-panel-access}

Campaign 컨트롤 패널은 [!DNL Adobe CX Enterprise]에서 바로 사용할 수 있습니다. 관리자에게만 액세스할 수 있습니다.

>[!IMPORTANT]
>
>기본적으로 컨트롤 패널에는 &quot;관리자&quot; 제품 프로필에 속하는 관리자 사용자가 액세스할 수 있습니다. 조직 구성에 따라 제품 프로필의 이름을 다르게 지정할 수 있습니다(&quot;admin&quot;, &quot;admins&quot;, &quot;approval admin&quot; 등). **이름에 &quot;admin&quot;이라는 단어가 포함된 모든 제품 프로필은 자동으로 컨트롤 패널 액세스 권한을 부여합니다.**
>
>권한이 있는 사용자만 컨트롤 패널에 액세스하도록 하기 위해 Admin Console에서 제품 프로필 이름을 주의 깊게 검토해야 합니다.

자세한 정보를 보려면 [여기를 클릭](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/accessing-control-panel.html?lang=ko){target="_blank"}하십시오.

## 컨트롤 패널 FAQ {#ac-control-faq}

[여기를 클릭](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=ko#control-panel){target="_blank"}하여 Campaign 컨트롤 패널 FAQ에 액세스합니다.

## SFTP 관리 {#ac-control-sftp}

컨트롤 패널에서 액세스 권한이 있는 Campaign 인스턴스에 연결된 모든 SFTP 서버와 상호 작용할 수 있습니다. 저장소 용량을 모니터링하고, 허용 목록의 IP 주소 및 공개 SSH 키를 관리할 수 있습니다. 자세한 정보를 보려면 [여기를 클릭](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/about-sftp-management.html?lang=ko#sftp-management){target="_blank"}하십시오.

## 하위 도메인 및 인증서 {#ac-control-subdomain}

하위 도메인과 그 인증서를 모니터링하는 방법을 알아봅니다.

* [하위 도메인 모니터링](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-subdomains.html?lang=ko){target="_blank"}
* [새 하위 도메인 설정](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=ko){target="_blank"}
* [하위 도메인의 SSL 인증서 모니터링](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-ssl-certificates.html?lang=ko){target="_blank"}

## 성능 모니터링

컨트롤 패널은 인스턴스를 모니터링하고 최적의 성능을 보장하는 데 도움이 되는 몇 가지 기능을 제공합니다. [여기를 클릭하세요](https://experienceleague.adobe.com/docs/control-panel/using/performance-monitoring/about-performance-monitoring.html?lang=ko){target="_blank"}

Campaign v8 Managed Cloud Services의 경우 Adobe은 귀하를 대신하여 인프라, 플랫폼 및 소프트웨어 프로세스를 모니터링합니다. [Adobe 관리 모니터링](../start/monitor.md#adobe-cloud-monitoring)에 대해 자세히 알아보세요.


## 인스턴스 설정

Campaign 컨트롤 패널에서 Campaign 인스턴스 설정을 관리하는 방법을 알아봅니다.
* [허용 목록의 IP](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/ip-allow-listing-instance-access.html?lang=ko){target="_blank"}
* [URL 권한](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/url-permissions.html?lang=ko){target="_blank"}
* [인스턴스 세부 사항](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/instance-details.html?lang=ko){target="_blank"}
* [GPG 키 관리](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=ko){target="_blank"}
