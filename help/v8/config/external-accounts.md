---
title: 캠페인 외부 계정
description: POP3, FDA 데이터베이스, CRM, 스토리지 및 Adobe 솔루션과 같은 외부 시스템에 Campaign을 연결하도록 외부 계정을 구성합니다.
feature: Application Settings, External Account
role: Admin
level: Beginner, Intermediate, Experienced
exl-id: 9634b576-2854-4ea9-ba0d-8efaab2c4aee
TQID: 'https://experienceleague.adobe.com/15Nn-l031JWcYJAEooiP6ZN4btvuwd9r1soU3a77Jqk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: ebf2bfe1-e099-5c32-ac1e-1865f8050ffc
    internal-label: External Account
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2333'
ht-degree: 1%
---
# 외부 계정 구성 {#config-external-accounts}

>[!BEGINSHADEBOX]

**이 페이지에서:** 외부 시스템과의 연결을 설정할 수 있도록 Campaign별 외부 계정, 외부 데이터베이스 계정 및 데이터를 전송하는 계정을 구성하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign에는 사전 정의된 외부 계정 집합이 포함되어 있습니다. 외부 시스템과의 연결을 설정하려면 새 외부 계정을 만들 수 있습니다.

외부 계정은 기술 워크플로 또는 캠페인 워크플로와 같은 기술 프로세스에서 사용됩니다. 예를 들어 워크플로우에서 파일 전송을 설정하거나 다른 애플리케이션(Adobe Target, Experience Manager 등)과의 데이터 교환을 설정할 때 외부 계정을 선택해야 합니다.

Adobe Campaign **[!UICONTROL Explorer]**&#x200B;에서 외부 계정에 액세스할 수 있습니다. **[!UICONTROL Administration]** `>` **[!UICONTROL Platform]** `>` **[!UICONTROL External accounts]**(으)로 이동합니다.

![일반 탭에서 Android 라우팅 계정을 연 상태로 관리 > 플랫폼 아래의 외부 계정 목록](assets/external-accounts.png)


>[!CAUTION]
>
>* Managed Cloud Services 사용자는 Adobe에서 인스턴스에 대해 외부 계정을 구성하므로 수정해서는 안 됩니다.
>
>* [엔터프라이즈(FFDA) 배포](../architecture/enterprise-deployment.md)의 컨텍스트에서 특정 **[!UICONTROL Full FDA]**(ffda) 외부 계정은 Campaign 로컬 데이터베이스와 클라우드 데이터베이스([!DNL Snowflake]) 간의 연결을 관리합니다.
>

## 캠페인별 외부 계정 {#ac-external-accounts}

Adobe Campaign에서는 특정 프로세스를 활성화하고 실행하는 데 다음 기술 계정을 사용합니다.

### 바운스 메일 {#bounce-mails-external-account}

>[!NOTE]
>
>POP3 기능에 대한 Microsoft Exchange Online OAuth 2.0 인증은 Campaign v8.3부터 사용할 수 있습니다. 버전을 확인하려면 [Campaign v8 호환성 매트릭스](../start/compatibility-matrix.md)를 참조하세요.
>

**바운스 메일** 외부 계정은 전자 메일 서비스에 연결하는 데 사용할 외부 POP3 계정을 지정합니다. POP3 액세스용으로 구성된 모든 서버는 반송 메일을 수신하는 데 사용할 수 있습니다.

[이 페이지](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/inbound-emails.html?lang=ko){target="_blank"}에서 인바운드 전자 메일에 대해 자세히 알아보세요.

![서버, 포트, 계정, 암호, 암호화 및 기능 필드가 있는 바운스 메일(POP3) 외부 계정](assets/bounce_external_1.png)

**[!UICONTROL Bounce mails (defaultPopAccount)]** 외부 계정을 구성하려면:

* **[!UICONTROL Server]** - POP3 서버의 URL입니다.

* **[!UICONTROL Port]** - POP3 연결 포트 번호입니다. 기본 포트는 110입니다.

* **[!UICONTROL Account]** - 사용자의 이름입니다.

* **[!UICONTROL Password]** - 사용자 계정 암호입니다.

* **[!UICONTROL Encryption]** - **[!UICONTROL By default]**, **[!UICONTROL POP3 + STARTTLS]**, **[!UICONTROL POP3]** 또는 **[!UICONTROL POP3S]** 중에서 선택한 암호화 유형입니다.

* **[!UICONTROL Function]** - 인바운드 전자 메일 또는 SOAP 라우터

![Microsoft OAuth 2.0이 있는 외부 계정을 확인하여 Azure 테넌트, 클라이언트 ID, 암호 및 URL 필드를 표시하는 바운스 메일](assets/bounce_external_2.png)

>[!CAUTION]
>
>Microsoft OAuth 2.0을 사용하여 POP3 외부 계정을 구성하기 전에 먼저 Azure 포털에 애플리케이션을 등록해야 합니다. 자세한 정보는 이 [페이지](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app){target="_blank"}를 참조하십시오.
>

Microsoft OAuth 2.0을 사용하여 POP3 외부 계정을 구성하려면 **[!UICONTROL Microsoft OAuth 2.0]** 옵션을 선택하고 다음 필드를 채우십시오.

* **[!UICONTROL Azure tenant]** - Azure ID(또는 디렉터리(테넌트) ID)는 Azure 포털에 있는 응용 프로그램 개요의 **Essentials** 드롭다운에서 찾을 수 있습니다.

* **[!UICONTROL Azure Client ID]** - 클라이언트 ID(또는 애플리케이션(클라이언트) ID)는 Azure 포털에 있는 애플리케이션 개요의 **Essentials** 드롭다운에서 찾을 수 있습니다.

* **[!UICONTROL Azure Client secret]** - 클라이언트 암호 ID는 Azure 포털에 있는 응용 프로그램의 **인증서 및 암호** 메뉴에 있는 **클라이언트 암호** 열에서 찾을 수 있습니다.

* **[!UICONTROL Azure Redirect URL]** - 리디렉션 URL은 Azure 포털에 있는 응용 프로그램의 **인증** 메뉴에서 찾을 수 있습니다. `nl/jsp/oauth.jsp` 구문(예: `https://redirect.adobe.net/nl/jsp/oauth.jsp`)으로 끝나야 합니다.

자격 증명을 입력한 후 **[!UICONTROL Setup the connection]**&#x200B;을(를) 클릭하여 외부 계정 구성을 완료합니다.

### 라우팅 {#routing}

**[!UICONTROL Routing]** 외부 계정을 사용하면 설치된 패키지에 따라 Adobe Campaign에서 사용할 수 있는 각 채널을 구성할 수 있습니다.

[게재 실행 분할](../architecture/architecture.md#split)에서 외부 계정 관리 및 게재 실행에 대해 자세히 알아보세요.

### 실행 인스턴스 {#execution-instance}

트랜잭션 메시지의 컨텍스트에서 실행 인스턴스는 제어 인스턴스에 연결되어 이를 연결합니다. 트랜잭션 메시지 템플릿이 실행 인스턴스에 배포됩니다. [메시지 센터 아키텍처](../architecture/architecture.md#transac-msg-archi)에서 메시지 센터 아키텍처에 대해 자세히 알아보세요.

## 외부 시스템 외부 계정에 액세스 {#external-syst-external-accounts}

### FDA(Federated Data Access) {#fda-external-accounts}

**외부 데이터베이스** 유형 외부 계정은 FDA(Federated Data Access)를 통해 외부 데이터베이스에 연결하는 데 사용됩니다. [Campaign 및 외부 데이터베이스(FDA) 작업](../connect/fda.md)에서 FDA(Federated Data Access) 옵션에 대해 자세히 알아보세요.

>[!NOTE]
>
>Adobe Campaign v8과 호환되는 외부 데이터베이스는 [호환성 매트릭스](../start/compatibility-matrix.md)에 나열되어 있습니다. FDA 연결은 ODBC 드라이버를 사용합니다. Adobe Campaign Managed Cloud Services의 경우 ODBC 드라이버와 외부 계정 구성은 Adobe에 의해 설정됩니다.

외부 계정 구성 설정은 데이터베이스 엔진에 따라 다릅니다. Adobe Campaign Managed Cloud Services을 사용하면 Adobe에서 외부 계정 구성을 수행합니다.

Campaign 웹 사용자 인터페이스(v8)의 경우 다음을 참조하십시오.

* [외부 계정 만들기](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/create-external-account){target="_blank"}
* [외부 데이터베이스 계정](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database){target="_blank"}

Campaign 웹 UI 페이지에서는 다음을 포함하여 **외부 데이터베이스** 공급자 유형의 보다 포괄적인 목록을 제공합니다.

* **[Amazon Redshift](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift){target="_blank"}** / **[Amazon Redshift(기존)](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift-legacy){target="_blank"}** - AWS Redshift 클라우드 데이터 웨어하우스 환경에 Campaign 연결
* **[Azure Synapse Analytics](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#azure-synapse-analytics){target="_blank"}** - Microsoft Azure Synapse 전용 SQL 풀에 Campaign 연결.
* **[Databricks](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#databricks){target="_blank"}** - Campaign을 Databricks SQL 및 Lakehouse 워크로드에 연결합니다.
* **[Google BigQuery](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#google-bigquery){target="_blank"}** - Campaign을 Google Cloud BigQuery 분석 데이터 세트에 연결합니다.
* **[Microsoft SQL Server](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#microsoft-sql-server){target="_blank"}** - Campaign을 온-프레미스 또는 호스팅된 SQL Server 데이터베이스에 연결합니다.
* **[MySQL](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#mysql){target="_blank"}** - 통합 쿼리 및 워크플로를 위해 Campaign을 MySQL 데이터베이스에 연결합니다.
* **[Netezza](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#netezza){target="_blank"}** - IBM Netezza/성능 서버 시스템에 캠페인을 연결합니다.
* **[ODBC(Sybase ASE, Sybase IQ)](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#odbc-sybase-ase-sybase-iq){target="_blank"}** - ODBC를 통해 Campaign을 Sybase 데이터베이스 엔진에 연결합니다.
* **[원격 데이터베이스에 대한 HTTP 릴레이](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#http-relay-to-remote-database){target="_blank"}** - HTTP 릴레이 끝점을 통해 원격 데이터베이스에 연결합니다.
* **[Oracle](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#oracle){target="_blank"}** - 페더레이션 액세스 사용 사례를 위해 Campaign을 Oracle 데이터베이스에 연결합니다.
* **[PostgreSQL](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#postgresql){target="_blank"}** - FDA 외부 계정을 사용하여 Campaign을 PostgreSQL 데이터베이스에 연결합니다.
* **[SAP HANA](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#sap-hana){target="_blank"}** - Campaign을 SAP HANA 메모리 내 데이터베이스 환경에 연결합니다.
* **[Snowflake](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#snowflake){target="_blank"}** - Snowflake 클라우드 데이터 플랫폼 환경에 Campaign을 연결합니다.
* **[Teradata](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#teradata){target="_blank"}** - Teradata 엔터프라이즈 데이터 웨어하우스 시스템에 Campaign을 연결합니다.
* **[Vertica Analytics](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#vertica-analytics){target="_blank"}** - OpenText Vertica 분석 데이터베이스에 Campaign을 연결합니다.
* **[Microsoft 패브릭](https://experienceleague.adobe.com/ko/docs/campaign-web/v8/conf/external-accounts/external-account-database#fabric){target="_blank"}** - Microsoft 패브릭 SQL 및 저장소 서비스에 Campaign을 연결합니다.

기존 클라이언트 콘솔 세부 정보 및 추가 참조에 대해서는 [Adobe Campaign Classic v7 설명서](https://experienceleague.adobe.com/ko/docs/campaign-classic/using/installing-campaign-classic/accessing-external-database/external-accounts){target="_blank"}를 참조하십시오.

#### 데이터 블록 외부 계정 {#databricks-external-accounts}

Databricks FDA 연결은 Databricks ODBC 드라이버를 사용합니다. Campaign v8.9.1부터 Databricks 외부 계정은 서비스 주체(비대화형 클라이언트 자격 증명 흐름)를 통한 OAuth2 인증을 지원하여 페더레이션 데이터 액세스에 대한 보안 인증을 제공합니다.

[Microsoft 설명서](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals){target="_blank"}에서 서비스 주체에 대해 자세히 알아보세요.

Campaign의 서비스 사용자를 통해 OAuth2 인증을 구성하려면 다음 작업을 수행하십시오.

1. Databricks 작업 영역 관리자는 Databricks 작업 영역에서 서비스 주도자를 활성화하고 자격 증명을 생성합니다. OAuth를 통해 Azure Databricks 리소스에 대한 액세스를 승인하려면 OAuth 비밀(인증을 위한 OAuth 액세스 토큰을 생성하는 데 사용됨)을 만듭니다.
2. Adobe Campaign에서 Databricks 외부 계정을 만들거나 편집하고 **OAuth** 탭을 엽니다.
3. 자격 증명을 Databricks 외부 계정의 OAuth 탭의 필드에 붙여넣습니다.
4. **[!UICONTROL Test the connection]**&#x200B;을(를) 사용하여 구성의 유효성을 검사합니다.

#### Snowflake 외부 계정 {#snowflake-external-accounts}

Snowflake FDA 연결은 Snowflake ODBC 드라이버를 사용합니다. Campaign v8.9.1부터 Snowflake 외부 계정은 OAuth2 인증을 지원하므로 페더레이션 데이터 액세스에 대한 보안 인증을 제공합니다.

[Snowflake 설명서](https://docs.snowflake.com/en/user-guide/oauth-intro){target="_blank"}에서 Snowflake의 OAuth에 대해 자세히 알아보세요.

먼저 Snowflake에서 다음 단계를 수행해야 합니다.

1. OAuth 2.0을 사용하여 Snowflake 외부 계정을 구성하기 전에 먼저 Snowflake에서 OAuth 보안 통합을 만들어야 합니다. 보안 통합을 만들려면 **ACCOUNTADMIN** 역할이 필요합니다.

   [Snowflake 설명서](https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-oauth-snowflake){target="_blank"}에서 OAuth 보안 통합을 만드는 방법에 대해 자세히 알아보세요.

1. 그런 다음 다음을 사용하여 클라이언트 ID와 클라이언트 암호를 쿼리할 수 있습니다.

   ```sql
   select system$show_oauth_client_secrets('OAUTH_INTEGRATION_ABC'); // use uppercase letters
   ```

Campaign에서 OAuth2 인증을 구성하려면 다음 단계를 수행하십시오.

1. Adobe Campaign에서 Snowflake 외부 계정을 만들거나 편집하고 **[!UICONTROL Use OAuth 2.0]** 옵션을 선택합니다.

1. 서버, 데이터베이스 및 스키마를 설정하고 **[!UICONTROL OAuth]** 탭을 엽니다.

1. **[!UICONTROL Client ID]**, **[!UICONTROL Client Secret]** 및 **[!UICONTROL Redirect URL]** 보안 통합 매개 변수를 설정합니다. 이러한 매개 변수는 Snowflake OAuth 보안 통합에서 가져옵니다. [Snowflake 설명서](https://docs.snowflake.com/en/user-guide/oauth-custom){target="_blank"}를 참조하세요.

1. 수동 로그인을 수행하려면 **[!UICONTROL Proceed to Sign in]**&#x200B;을(를) 클릭하십시오. Snowflake 사용자 자격 증명을 입력하라는 메시지가 표시되는 새 브라우저 창이 열립니다.

1. 인증 프로세스를 완료한 후, Snowflake OAuth 보안 통합에 정의된 일 수 동안 계정이 인증됩니다(`OAUTH_REFRESH_TOKEN_VALIDITY` 매개 변수 사용). 새로 고침 토큰은 외부 계정에 저장됩니다.

>[!CAUTION]
>
>리디렉션 URL은 항상 HTTPS(포트 443)를 통해 Campaign 응용 프로그램 서버 컴퓨터의 `oauth.jsp`을(를) 대상으로 해야 합니다. 또한 OAuth를 사용할 때 밑줄이 있는 서버 도메인은 지원되지 않습니다. OAuth를 사용하려면 밑줄 없이 서버 도메인을 사용하십시오.

### X(이전 Twitter라고 함) {#twitter-external-account}

**Twitter** 유형 외부 계정은 Campaign을 X 계정에 연결하여 귀하를 대신하여 메시지를 게시하는 데 사용됩니다. [Campaign과 X(Twitter)를 사용하여 작업](../connect/ac-tw.md)에서 X 통합에 대해 자세히 알아보세요.

## Adobe 솔루션 통합 외부 계정 {#adobe-integration-external-accounts}

* **Adobe Experience Cloud** - **[!UICONTROL Adobe Experience Cloud]** 외부 계정은 Adobe Campaign에 연결하기 위해 Adobe IMS(Identity Management Service)를 구현하는 데 사용됩니다. [Adobe Campaign에 로그온](../start/connect.md#logon-to-ac)에서 Adobe Identity Management 서비스(IMS)에 대해 자세히 알아보세요.

* **웹 분석** - **[!UICONTROL Web Analytics (Adobe Analytics)]** 외부 계정은 Adobe Analytics에서 Adobe Campaign으로 데이터 전송을 구성하는 데 사용됩니다. [Campaign 및 Adobe Analytics과 작업](../connect/ac-aa.md)에서 Adobe Campaign - Adobe Analytics 통합에 대해 자세히 알아보세요.

* **Adobe Experience Manager** - **[!UICONTROL AEM]** 외부 계정을 사용하면 전자 메일 게재의 콘텐츠와 양식을 Adobe Experience Manager에서 직접 관리할 수 있습니다. [Campaign 및 Adobe Experience Manager과 작업](../connect/ac-aem.md)에서 Adobe Campaign - Adobe Experience Manager 통합에 대해 자세히 알아보세요.


## CRM 커넥터 외부 계정 {#crm-external-accounts}

* **Microsoft Dynamics CRM** - **[!UICONTROL Microsoft Dynamics CRM]** 외부 계정을 사용하여 Microsoft Dynamics 데이터를 Adobe Campaign으로 가져오고 내보낼 수 있습니다. [Campaign 및 Microsoft Dynamics과 작업](../connect/ac-ms-dyn.md)에서 Adobe Campaign - Microsoft Dynamics CRM 통합에 대해 자세히 알아보세요.

* **Salesforce.com** - **[!UICONTROL Salesforce CRM]** 외부 계정을 사용하여 Salesforce 데이터를 Adobe Campaign으로 가져오고 내보낼 수 있습니다. [Campaign 및 SFDC과 작업](../connect/ac-sfdc.md)에서 Adobe Campaign - Salesforce.com CRM 통합에 대해 자세히 알아보세요.

## 외부 계정 데이터 전송 {#transfer-data-external-accounts}

이러한 외부 계정은 **[!UICONTROL Transfer file]** 워크플로우 활동을 사용하여 Adobe Campaign으로 데이터를 가져오거나 내보내는 데 사용할 수 있습니다. [이 페이지](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=ko){target="_blank"}에서 워크플로우의 **파일 전송**&#x200B;에 대해 자세히 알아보세요.

* **FTP 및 SFTP** - **FTP** 외부 계정을 사용하여 Adobe Campaign 외부의 서버에 대한 액세스를 구성하고 테스트할 수 있습니다. 파일 전송에 사용되는 SFTP 또는 FTP 서버와 같은 외부 시스템과의 연결을 설정하려면 고유한 외부 계정을 만들 수 있습니다.

  이렇게 하려면 이 외부 계정에서 SFTP 또는 FTP 서버에 연결하는 데 사용되는 주소와 자격 증명을 지정합니다.

  >[!NOTE]
  >
  >이제 릴리스 8.5부터 SFTP 외부 계정을 구성할 때 개인 키를 사용하여 안전하게 인증할 수 있습니다. [키 관리에 대해 자세히 알아보세요](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/key-management.html?lang=ko){target="_blank"}.

* **Amazon Simple Storage Service(S3)** - **AWS S3** 커넥터를 사용하여 **[!UICONTROL Transfer file]** 워크플로우 활동을 사용하여 데이터를 Adobe Campaign으로 가져오거나 내보낼 수 있습니다. 이 외부 계정을 설정할 때 다음 세부 정보를 제공해야 합니다.

  * **[!UICONTROL AWS S3 Account Server]**: `<S3bucket name>.s3.amazonaws.com/<s3object path>` 형식의 서버 URL입니다.

  * **[!UICONTROL AWS access key ID]**: [Amazon 설명서](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}에서 AWS 액세스 키 ID를 찾는 방법에 대해 알아봅니다.

  * **[!UICONTROL Secret access key to AWS]**: [Amazon 설명서](https://aws.amazon.com/fr/blogs/security/wheres-my-secret-access-key/){target="_blank"}에서 AWS에 대한 비밀 액세스 키를 찾는 방법에 대해 알아봅니다.

  * **[!UICONTROL AWS Region]**: [AWS 설명서](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/){target="_blank"}에서 Amazon 지역에 대해 자세히 알아보세요.

  * **[!UICONTROL Use server-side encryption]** 확인란을 사용하면 파일을 S3 암호화 모드로 저장할 수 있습니다. [Amazon 설명서](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}에서 액세스 키 ID 및 비밀 액세스 키를 찾는 방법에 대해 알아봅니다.

* **Azure Blob 저장소** - **Azure** 외부 계정을 사용하여 **[!UICONTROL Transfer file]** 워크플로우 활동을 통해 데이터를 Adobe Campaign으로 가져오거나 내보낼 수 있습니다. Adobe Campaign에서 작동하도록 **Azure** 외부 계정을 구성하려면 다음 세부 정보를 제공해야 합니다.

  * **[!UICONTROL Server]**: Azure Blob 저장소 서버의 URL입니다.

  * **[!UICONTROL Encryption]**: 암호화 유형: **[!UICONTROL None]** 또는 **[!UICONTROL SSL]**.

  * **[!UICONTROL Access key]**: [Microsoft 설명서](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage?tabs=azure-portal){target="_blank"}에서 **[!UICONTROL Access key]**&#x200B;을(를) 찾는 방법에 대해 알아보세요.

  >[!NOTE]
  >
  >Azure Blob 저장소는 패턴이 아닌 이름 접두사로 파일을 필터링합니다. 파일 마스크에서 끝에 있는 별표(`*`)가 제거되므로 `TEST_EXPORT_AZURE_*`은(는) `TEST_EXPORT_AZURE_`(으)로 시작하는 모든 파일과 일치합니다. `TEST_EXPORT_AZURE_*.csv`에서와 같이 별표 뒤에 오는 문자는 지원되지 않습니다. [Microsoft 설명서에서 자세히 알아보기](https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs){target="_blank"}.

* **Microsoft 패브릭** - **Microsoft 패브릭** 외부 계정을 사용하면 **[!UICONTROL Transfer file]** 워크플로우 활동을 사용하여 Microsoft 패브릭과 Adobe Campaign 간에 데이터를 가져오고 내보낼 수 있습니다. 이 통합을 구성하려면 다음 세부 정보를 제공합니다.

  * **[!UICONTROL Server]**: Microsoft 패브릭 저장소 서버의 URL입니다.

  * **[!UICONTROL Application ID]**: Microsoft Fabric 리소스를 인증하고 액세스하는 데 사용되는 응용 프로그램의 고유 식별자입니다.

  * **[!UICONTROL Client secret]**: Microsoft Fabric에 안전하게 연결하는 데 필요한 응용 프로그램과 연결된 인증 키 또는 암호입니다.
