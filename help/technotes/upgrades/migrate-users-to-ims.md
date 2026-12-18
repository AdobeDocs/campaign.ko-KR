---
title: 캠페인 운영자를 Adobe Identity Management System(IMS)으로 마이그레이션
description: Campaign 연산자를 Adobe Identity Management System(IMS)으로 마이그레이션하는 방법에 대해 알아봅니다.
exl-id: 58c130d8-8ba8-42ce-9ab4-a697125d3f85
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1628'
ht-degree: 2%
---
# 캠페인 운영자를 Adobe Identity Management System(IMS)으로 마이그레이션 {#migrate-users-to-ims}

>[!BEGINSHADEBOX]

**이 페이지에서:** 영향을 받았는지 여부를 확인하고, 주요 마이그레이션 단계를 따르며, 기본 연산자에 전자 메일을 추가하여 환경을 Adobe Identity Management 시스템에서 안전하고 표준화하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

Campaign v8.6부터 Campaign v8에 대한 인증 프로세스가 개선되고 있습니다. 모든 연산자는 [IMS(Adobe Identity Management System)를 사용합니다](https://helpx.adobe.com/kr/enterprise/using/identity.html){target="_blank"} **전용**. 사용자/암호(즉, 기본 인증)와의 연결은 더 이상 허용되지 않습니다. Adobe에서는 Campaign v8.5.2에서 이 마이그레이션을 수행하여 Campaign v8.6으로 원활하게 마이그레이션할 수 있도록 권장합니다.

Campaign Classic v7 Managed Services 고객은 Campaign v8로 마이그레이션하는 경우 이 절차가 또한 적용됩니다.

이 문서에서는 Adobe Developer 콘솔에서 기술 연산자를 기술 계정으로 마이그레이션하는 데 필요한 단계에 대해 자세히 설명합니다.

## 변경 사항{#move-to-ims-changes}

Campaign v8을 사용하면 모든 일반 사용자가 이미 Adobe IMS(Identity Management System)를 통해 Adobe ID을 사용하여 Adobe Campaign 클라이언트 콘솔에 연결해야 합니다. 그러나 일부 이전 구성에서는 사용자/암호 연결을 계속 사용할 수 있었습니다. **Campaign v8.6.**&#x200B;을(를) 시작할 수 없습니다.

또한 보안 및 인증 프로세스를 강화하기 위한 노력의 일환으로 이제 Adobe Campaign 클라이언트 애플리케이션이 IMS 기술 계정 토큰을 사용하여 Campaign API를 직접 호출합니다. 기술 운영자에 대한 마이그레이션은 전용 문서에 자세히 설명되어 있습니다. [기술 사용자를 Adobe Developer 콘솔로 마이그레이션](ims-migration.md)에서 확인할 수 있습니다.

이 변경 사항은 Campaign v8.5.2부터 적용되며 Campaign v8.6부터 **필수**&#x200B;입니다.

## 영향을 받습니까?{#migrate-ims-impacts}

조직의 운영자가 로그인/암호(예: )를 사용하여 Campaign 클라이언트 콘솔에 연결하는 경우 기본 인증)을 사용하는 경우 영향을 받게 되며 아래에 자세히 설명된 대로 이러한 연산자를 Adobe IMS로 마이그레이션해야 합니다.

[IMS(Adobe Identity Management System)](https://helpx.adobe.com/kr/enterprise/using/identity.html){target="_blank"}(으)로 마이그레이션은 다른 [!DNL Adobe CX Enterprise] 솔루션과 앱 대부분이 이미 IMS에 있으므로 환경을 안전하고 표준화하기 위해 반드시 필요한 보안입니다.

>[!IMPORTANT]
>
>**Campaign 컨트롤 패널 액세스 영향**
>
>사용자를 IMS로 마이그레이션한 후에는 Adobe Admin Console의 제품 프로필에 이름에 &quot;admin&quot;이라는 단어가 포함되어 있는지 확인하십시오(예: &quot;Administrators&quot;, &quot;admin&quot;, &quot;admins&quot;, &quot;approval admin&quot; 등). 는 Campaign Campaign 컨트롤 패널에 대한 액세스 권한을 자동으로 부여합니다. Campaign 컨트롤 패널은 Campaign 인스턴스를 크게 변경할 수 있는 셀프서비스 도구입니다.
>
>제품 프로필 이름 지정 규칙을 주의 깊게 검토하여 승인된 사용자만 Campaign 컨트롤 패널에 액세스할 수 있도록 합니다. [Campaign 컨트롤 패널 설명서](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=ko){target="_blank"}에서 Campaign 컨트롤 패널 권한 관리에 대해 자세히 알아보세요.

## 마이그레이션 방법{#ims-migration-procedure}

### 필수 구성 요소{#ims-migration-prerequisites}

마이그레이션 프로세스를 시작하기 전에 Adobe 기술 팀이 기존 운영자 그룹 및 명명된 권한을 Adobe Identity Management System(IMS)으로 마이그레이션할 수 있도록 Adobe 담당자(전환 관리자)에게 연락해야 합니다.

### 주요 단계 {#ims-migration-steps}

이 마이그레이션에 대한 주요 단계는 아래에 나와 있습니다.

1. Adobe은 환경을 Campaign v8.5.2로 업그레이드합니다.
1. 업그레이드 후에도 기본 사용자 또는 IMS와 같은 두 가지 방법을 사용하여 새 사용자를 만들 수 있습니다.
1. 내부 Campaign 관리자는 Campaign 클라이언트 콘솔의 모든 기본 사용자에게 고유한 이메일을 추가하고, 완료되면 Adobe 전환 관리자에게 확인해야 합니다. 이 단계는 [현재 기본 사용자의 전자 메일을 추가하는 방법](#ims-migration-id)에 자세히 설명되어 있습니다.
1. Adobe과 협력하여 Adobe이 비기술 사용자(운영자) 및 제품 프로필에 대해 자동 마이그레이션을 실행할 수 있는 날짜를 확보하십시오. 이 단계에는 인스턴스에 대한 가동 중지 시간 없이 1시간 기간이 필요합니다.
1. 내부 Campaign 관리자가 이러한 변경 사항을 확인하고 승인을 제공합니다. 이 마이그레이션 후에는 더 이상 이 로그인 및 암호로 인증하는 연산자를 만들지 않아야 합니다.

이제 [이 기술 문서](ims-migration.md)에 설명된 대로 기술 연산자를 Adobe Developer Console으로 마이그레이션할 수 있습니다. Campaign API를 사용하는 경우 이 단계는 필수입니다.

이 마이그레이션이 완료되면 Adobe 전환 관리자에게 문의하십시오. Adobe은 마이그레이션을 완료로 표시하고 새로운 기본 사용자 생성 및 기본 사용자 로그인을 차단합니다. 그런 다음 환경을 보호하고 표준화합니다.

## 자주 묻는 질문 {#ims-migration-faq}

### 언제 마이그레이션을 시작할 수 있습니까? {#ims-migration-start}

[IMS(Adobe Identity Management System)](https://helpx.adobe.com/kr/enterprise/using/identity.html){target="_blank"}(으)로 마이그레이션하기 위한 필수 조건은 환경을 Campaign v8.5.2로 업그레이드하는 것입니다.

Campaign v8.5.2로 업그레이드한 후 프로덕션 환경을 위한 계획을 수립하면 스테이징 환경에서 IMS 마이그레이션을 시작할 수 있습니다.

### Campaign v8.5.2로 빌드 업그레이드 후 어떻게 됩니까? {#ims-migration-after-upgrade}

환경이 Campaign v8.5.2로 업그레이드되면 [Adobe IMS(Identity Management System)](https://helpx.adobe.com/kr/enterprise/using/identity.html){target="_blank"}(으)로 전환을 시작할 수 있습니다.

IMS 마이그레이션이 완료될 때까지 새 기본 사용자 생성이 계속 허용됩니다.

### 마이그레이션이 언제 완료됩니까? {#ims-migration-end}

Adobe IMS(Identity Management System)로의 최종 사용자 마이그레이션 및 기술 사용자 마이그레이션이 완료되면 Adobe에서 마이그레이션을 완료로 표시하고 클라이언트 콘솔에서 사용자 생성을 차단하며 기본 사용자 로그인을 비활성화할 수 있도록 Adobe 전환 관리자에게 문의해야 합니다.


### 마이그레이션 후 사용자를 만드는 방법 {#ims-migration-native}

전체 IMS 마이그레이션이 완료되면 Adobe에서 제한을 적용하여 새로운 기본 사용자 생성을 차단합니다. 이러한 제한 사항은 IMS 마이그레이션이 완료될 때까지 적용되지 않습니다.

신규 고객의 경우 - 처음부터 새로운 기본 사용자 생성이 허용되지 않습니다.

Campaign 관리자는 Adobe Admin Console 및 Campaign 클라이언트 콘솔을 통해 조직의 사용자에게 권한을 부여할 수 있습니다. 사용자가 Adobe ID으로 Adobe Campaign에 로그온합니다. 자세한 내용은 [이 설명서](../../v8/start/gs-permissions.md)를 참조하세요.

### 현재 기본 사용자의 이메일을 추가하는 방법 {#ims-migration-id}

Campaign 관리자는 클라이언트 콘솔에서 모든 기본 사용자에게 이메일 ID를 추가해야 합니다. 이렇게 하려면 아래 단계를 수행합니다.

1. 클라이언트 콘솔에 연결하고 **관리 > 액세스 관리 > 연산자**&#x200B;로 이동합니다.
1. 연산자 목록에서 업데이트할 연산자를 선택합니다.
1. 연산자 양식의 **연락처** 섹션에 연산자의 전자 메일을 입력합니다.
1. 변경 내용을 저장합니다.

워크플로우 감독자 또는 캠페인 관리자로서 워크플로우로 연산자를 대량으로 업데이트할 수도 있습니다.

+++워크플로우로 연산자를 업데이트하는 주요 단계

기본 연산자의 대량 업데이트를 수행하려면 다음 단계를 수행합니다.

1. 기본 인증 모드로 Campaign에 연결하는 모든 연산자를 CSV 파일로 추출할 워크플로우를 만듭니다. **쿼리** 활동 및 **데이터 추출(파일)** 활동을 사용하여 CSV 파일을 만드십시오. 각 연산자의 프로필 데이터를 기반으로 다음 열을 내보낼 수 있습니다. `Name, Label`.

   [이 페이지](../../automation/workflow/query.md)에서 **쿼리** 활동에 대해 자세히 알아보기

   [데이터 추출(파일)](../../automation/workflow/extraction-file.md)에서 **데이터 추출(파일)** 활동에 대해 자세히 알아보기

1. 연산자의 이메일이 포함된 새 열로 CSV 파일을 업데이트합니다.

1. 워크플로우에서 **데이터 로드(파일)** 활동 및 **데이터 업데이트** 활동을 사용하여 업데이트된 데이터를 가져올 워크플로우를 만드십시오.

   ![연산자 업데이트 워크플로우: 데이터 업데이트 활동에 연결된 데이터 로드(파일) 활동입니다.](assets/update-operators-wf.png){width="70%"}

1. **데이터 로드(파일)** 활동을 편집하고 아래 샘플에 따라 업데이트된 CSV 파일을 로드하도록 설정을 정의합니다.

   ![데이터 로드(파일) 활동 설정: 샘플 파일, 레이블, 이름 및 전자 메일 열, 파일 이름으로 미리 보기.](assets/data-loading-activity.png){width="70%"}

   [데이터 로드(파일)](../../automation/workflow/data-loading-file.md)에서 **데이터 로드(파일)** 활동에 대해 자세히 알아보기

1. **데이터 업데이트** 활동을 편집하고 아래 샘플에 따라 설정을 정의합니다. **업데이트된 차원**&#x200B;이 `Operators (xtk)`(으)로 변경되었습니다.

   ![연산자 차원의 조정 키로 데이터 활동을 업데이트하여 @email 및 @name 필드를 업데이트합니다.](assets/update-data-activity.png){width="70%"}

   [이 페이지](../../automation/workflow/update-data.md)에서 **데이터 업데이트** 활동에 대해 자세히 알아보기

1. 워크플로우를 실행하고 결과를 확인합니다. 운영자의 프로필에 이메일 주소를 추가했습니다.

   ![연락처 지점의 전자 메일 필드가 강조 표시된 운영자 프로필로 추가된 전자 메일 주소를 표시합니다.](assets/updated-operator.png){width="70%"}

+++


### IMS를 통해 Campaign에 로그인하는 방법 {#ims-migration-log}

[Campaign v8에 연결](../../v8/start/connect.md)에서 Adobe ID으로 Campaign에 연결하는 방법을 알아봅니다.

### 이 마이그레이션 도중 중단 시간이 발생합니까? {#ims-migration-downtime}

마이그레이션을 완료하려면(사용자 및 제품 프로필 마이그레이션) Adobe에는 인스턴스(워크플로 등)에 대한 가동 중지 시간 없이 1시간의 기간이 필요합니다.

이 기간 동안 IMS로의 마이그레이션이 완료되면 모든 Campaign 사용자는 로그오프한 후 Adobe ID으로 다시 로그인해야 합니다.

### IMS 사용자 마이그레이션 중에 로그인한 사용자는 어떻게 됩니까? {#ims-migration-log-off}

Adobe은 마이그레이션 기간 동안 모든 사용자를 로그오프할 것을 강력히 권장합니다.

### 조직의 사용자가 이미 IMS를 사용하고 있습니다. IMS 마이그레이션을 수행해야 합니까?{#ims-migration-needed}

이 마이그레이션에는 최종 사용자 마이그레이션과 기술 사용자 마이그레이션(사용자 지정 코드의 API에 사용됨)의 두 가지 측면이 있습니다.

모든 사용자(Campaign 운영자)가 IMS에 있는 경우 이 마이그레이션을 수행할 필요가 없습니다. 하지만 사용자 지정 코드에서 사용했을 수 있는 기술 사용자를 계속 마이그레이션해야 합니다. [기술 사용자를 Adobe Developer 콘솔로 마이그레이션](ims-migration.md)에서 자세히 알아보세요.

이 마이그레이션이 완료되면 Adobe에서 마이그레이션을 완료할 수 있도록 Adobe 전환 관리자에게 문의해야 합니다.

### 운영자의 인증 유형을 보는 방법

Campaign에서 연산자의 인증 유형을 보는 방법을 알아봅니다.

1. **탐색기**&#x200B;에서 **관리** `>` **액세스 관리** `>` **연산자**&#x200B;에 액세스합니다.

1. 머리글 행을 마우스 오른쪽 단추로 클릭하고 **목록 구성** 메뉴를 선택합니다.

   마우스 오른쪽 단추 클릭 메뉴가 열리고 목록 구성 옵션이 강조 표시된 ![연산자 목록입니다.](assets/ims_2.png)

1. **계정 사용 안 함** 및 **인증 유형**&#x200B;을(를) **출력 열**(으)로 추가하십시오.

   ![계정이 비활성화되고 인증 유형이 출력 열에 추가된 목록 구성입니다.](assets/ims_1.png)

이제 **연산자** 목록과 해당 **인증 유형**&#x200B;을 볼 수 있습니다.

인증 유형 열이 강조 표시된 ![연산자 목록에서 각 연산자에 대해 네이티브 또는 IMS를 표시합니다.](assets/ims_3.png)

## 유용한 링크 {#ims-useful-links}

* [기술 사용자를 Adobe Developer 콘솔로 마이그레이션](ims-migration.md)
* [Adobe Campaign v8에 연결하는 방법](../../v8/start/connect.md)
* [Adobe Campaign v8의 액세스 및 권한](../../v8/start/gs-permissions.md)
* [Adobe Campaign v8 릴리스 노트](../../v8/start/release-notes.md)
* [IMS(Adobe Identity Management System)란 무엇입니까?](https://helpx.adobe.com/kr/enterprise/using/identity.html){target="_blank"}
