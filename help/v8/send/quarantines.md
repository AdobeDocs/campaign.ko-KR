---
title: Campaign의 격리 관리
description: Adobe Campaign의 격리 관리 이해
feature: Profiles, Monitoring
role: User, Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 220b7a88-bd42-494b-b55b-b827b4971c9e
TQID: 'https://experienceleague.adobe.com/Qn4CWccz3NcanKq9l-Awt0N9JiVzWoyPMxhqs9TrOVA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1456'
ht-degree: 4%
---
# 격리 {#quarantine-management}

>[!BEGINSHADEBOX]

**이 페이지:**&#x200B;인터넷 액세스 공급자가 차단 목록에 추가하다에 추가되지 않도록 차단 목록, 전자 메일, 휴대폰 또는 장치가 격리되는 이유, 격리된 주소에 액세스하고 제거하는 방법을 알아봅니다.

>[!ENDSHADEBOX]

Adobe Campaign은 온라인 채널(이메일, SMS, 푸시 알림)에 대해 격리된 주소 목록을 관리합니다. 일부 인터넷 액세스 공급자는 잘못된 주소의 비율이 너무 높은 경우 이메일을 자동으로 스팸으로 간주합니다. 따라서 이러한 공급자에 의해 차단 목록에 추가하다에 추가되는 것을 피할 수 있습니다. 또한 격리를 통해 잘못된 전화번호를 게재에서 제외하면 SMS를 보내는 비용을 줄이는 데 도움이 됩니다.

주소 또는 전화번호가 격리되면 게재 분석 중에 수신자가 대상에서 제외됩니다. 이러한 연락처에게 자동화된 워크플로우 이메일을 포함한 마케팅 메시지를 보낼 수 없습니다. 격리된 주소도 목록에 있는 경우 해당 목록으로 보낼 때 제외됩니다. 예를 들어, 사서함이 가득 찼거나 주소가 존재하지 않거나 이메일 서버를 사용할 수 없는 경우 이메일 주소를 격리할 수 있습니다.

<!--For more on best practices to secure and optimize your deliveries, refer to [this page](../start/delivery-best-practices.md).-->

## 방역

**격리**&#x200B;은(는) **주소**, **전화 번호** 또는 **장치 토큰**&#x200B;에만 적용되며 프로필 자체에는 적용되지 않습니다. 예를 들어 이메일 주소가 격리된 프로필은 프로필을 업데이트하고 새 주소를 입력한 다음 게재 작업으로 다시 타겟팅될 수 있습니다. 마찬가지로, 두 프로필의 전화 번호가 같으면 해당 번호가 격리되면 둘 다 영향을 받습니다. 격리된 주소 또는 전화번호는 [제외 로그](#delivery-quarantines)(게재용) 또는 [격리 목록](#non-deliverable-bounces)(전체 플랫폼용)에 표시됩니다.

>[!NOTE]
>
>받는 사람이 메시지를 스팸으로 보고하거나 &quot;STOP&quot;과 같은 키워드를 사용하여 SMS 메시지에 회신하면 주소 또는 전화 번호가 **[!UICONTROL Denylisted]**(으)로 격리됩니다. 프로필이 그에 따라 업데이트됩니다.

반면 **프로필**&#x200B;은(는) 지정된 채널에 대해 구독 취소(옵트아웃) 등의 **차단 목록 후**&#x200B;에 있을 수 있습니다. 이는 해당 프로필이 더 이상 게재에 의해 타깃팅되지 않음을 의미합니다. 따라서 이메일 채널에 대한 차단 목록에 추가하다의 프로필에 두 개의 주소가 있는 경우 두 주소 모두 게재에서 제외됩니다. 프로필이 프로필의 **[!UICONTROL General]** 탭에 있는 **[!UICONTROL No longer contact]** 섹션에서 하나 이상의 채널에 대해 차단 목록에 추가하다에 있는지 확인할 수 있습니다. [자세히 알아보기](../audiences/view-profiles.md)

>[!NOTE]
>
>[&quot;mailto&quot; List-Unsubscribe 메서드](https://experienceleague.adobe.com/ko/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations#mailto-list-unsubscribe){target="_blank"}를 통해 구독 취소된 수신자는 격리로 전송되지 않습니다. 게재에 대해 정의된 서비스가 없는 경우 게재와 연결된 [서비스](../start/subscriptions.md)을(를) 구독하거나 게재를 취소(프로필 **[!UICONTROL No longer contact]** 섹션에 표시됨)하는 차단 목록에 추가하다로 전송됩니다.

<!--For the mobile app channel, device tokens are quarantined.-->

## 이메일, 전화 또는 장치가 격리로 전송되는 이유 {#quarantine-reason}

Adobe Campaign은 게재 실패 유형 및 이유에 따라 격리를 관리합니다. 오류 메시지 자격 조건 중에 할당됩니다. 이 페이지에서 [게재 오류 관리에 대해 자세히 알아보세요](delivery-failures.md).

두 가지 유형의 오류를 캡처할 수 있습니다.

* **하드 오류**: 전자 메일 주소, 전화 번호 또는 장치가 즉시 격리됩니다.
* **소프트 오류**: 소프트 오류는 오류 카운터를 증가시키고 전자 메일, 전화 번호 또는 장치 토큰을 격리할 수 있습니다. Campaign에서 [다시 시도](delivery-failures.md#retries) 수행: 오류 카운터가 제한 임계값에 도달하면 주소, 전화 번호 또는 장치 토큰이 격리됩니다. [자세히 알아보기](delivery-failures.md#retries).

격리된 주소 목록에서 **[!UICONTROL Error reason]** 필드는 선택한 주소가 격리된 이유를 나타냅니다. [자세히 알아보기](#non-deliverable-bounces).


사용자가 이메일을 스팸 처리하면 메시지는 Adobe에서 관리하는 기술 사서함으로 자동 리디렉션됩니다. 그러면 사용자의 이메일 주소가 자동으로 **[!UICONTROL Denylisted]** 상태로 격리됩니다. 이 상태는 주소만 참조하고, 프로필은 푸시 차단 목록에 있지 않으므로 SMS 메시지와 알림을 계속 수신하게 됩니다. [게재 모범 사례 안내서](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/transition-process/infrastructure.html?lang=ko#feedback-loops){target="_blank"}에서 피드백 루프에 대해 자세히 알아보세요.

>[!NOTE]
>
>Adobe Campaign의 격리는 대소문자를 구분합니다. 이메일 주소를 소문자로 가져와야 이후에 다시 타겟팅되지 않습니다.

## 소프트 오류 관리 {#soft-error-management}

하드 오류와 달리 소프트 오류는 주소를 즉시 격리하지 않고, 대신 오류 카운터를 증가시킵니다. 오류 카운터가 제한 임계값에 도달하면 주소가 격리됩니다. [게재 실패 이해](delivery-failures.md)에서 다시 시도 및 오류 유형에 대해 자세히 알아보세요.

10일 이상 전에 마지막으로 중요한 오류가 발생한 경우 오류 카운터가 다시 초기화됩니다. 그러면 주소 상태가 **[!UICONTROL Valid]**(으)로 변경되고 **[!UICONTROL Database cleanup]** 워크플로에 의해 격리 목록에서 삭제됩니다. [기술 워크플로우에 대해 자세히 알아보세요](../config/workflows.md).

## 격리된 주소 액세스 {#access-quarantined-addresses}

특정 게재 또는 플랫폼 전체에 대해 격리된 주소를 표시할 수 있습니다.

### 게재 격리{#delivery-quarantines}

격리된 주소는 게재 준비 단계 동안 게재 대시보드의 게재 로그에 나열됩니다.

각 게재에 대해 **[!UICONTROL Delivery summary]** 보고서를 확인할 수도 있습니다. 이 보고서는 게재 대상에 격리된 주소 수를 표시하고 다음을 표시합니다.

* 게재 분석 중 격리된 주소 수
* 게재 작업 후 격리된 주소 수입니다.

[Adobe Campaign 보고 도구 시작](../reporting/gs-reporting.md)에서 게재 보고서에 대해 자세히 알아보세요.

### 비게재 항목 및 바운스 주소{#non-deliverable-bounces}

Campaign 관리자는 **[!UICONTROL Administration > Campaign Management > Non deliverables Management > Non deliverables and addresses]**(으)로 이동하여 전체 플랫폼 **에 대해 격리된 주소**&#x200B;을(를) 볼 수 있습니다. 이 섹션에는 **전자 메일**, **SMS** 및 **푸시 알림** 채널에 대해 격리된 요소가 나열됩니다.

![격리 상태, 오류 이유, 오류 텍스트 및 게재 작업으로 격리된 주소 레코드](assets/tech-quarantine.png)

>[!NOTE]
>
>격리 횟수는 시간이 지남에 따라 증가합니다. 예를 들어 이메일 주소의 수명을 3년으로 보고 수신자 표가 매년 50%씩 증가하는 경우 다음과 같이 격리 증가를 계산할 수 있습니다.
>
>1년말: (1&#42;0.33)/(1+0.5)=22%
>
>2년말: ((1.22&#42;0.33)+0.33)/(1.5+0.75)=32.5%

또한 이 홈 페이지의 **보고서** 섹션에서 사용할 수 있는 **[!UICONTROL Non-deliverables and bounces]** 기본 제공 보고서에는 격리된 주소, 발생한 오류 유형 및 도메인별 오류 분류에 대한 정보가 표시됩니다. 특정 게재에 대한 데이터를 필터링하거나 필요에 따라 이 보고서를 사용자 지정할 수 있습니다.

[전달성 모범 사례 안내서](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/metrics-for-deliverability/bounces.html?lang=ko){target="_blank"}에서 바운스 주소에 대해 자세히 알아보세요.

### 격리된 이메일 주소 {#quarantined-recipient}

모든 수신자의 이메일 주소 상태를 조회할 수 있습니다.

이렇게 하려면 받는 사람 프로필을 선택하고 **[!UICONTROL Deliveries]** 탭을 클릭합니다. 해당 수신자에 대한 모든 게재에 대해 주소가 실패했는지, 분석 중에 격리되었는지 등을 확인할 수 있습니다.

각 폴더에 대해 아래와 같이 **[!UICONTROL Quarantined email address]** 기본 제공 필터를 사용하여 전자 메일 주소가 격리된 수신자만 표시할 수 있습니다.

![격리된 전자 메일 주소 기본 제공 필터가 강조 표시된 받는 사람 목록 필터 메뉴](assets/quarantine-filter.png)


## 격리된 주소 제거 {#remove-a-quarantined-address}

### 자동 업데이트 {#unquarantine-auto}

특정 조건과 일치하는 주소는 **[!UICONTROL Database cleanup]** 기본 제공 워크플로우에 의해 격리 목록에서 자동으로 삭제됩니다.

다음과 같은 경우 주소가 격리 목록에서 자동으로 제거됩니다.

* **[!UICONTROL With errors]** 상태의 주소는 성공적으로 배달되면 격리 목록에서 제거됩니다.
* 마지막 소프트 바운스가 10일 이상 전에 발생한 경우 **[!UICONTROL With errors]** 상태의 주소가 격리 목록에서 제거됩니다. 소프트 오류 관리에 대한 자세한 내용은 [소프트 오류 관리](#soft-error-management)를 참조하십시오.
* **[!UICONTROL Mailbox full]** 오류와 함께 반송된 **[!UICONTROL With errors]** 상태의 주소는 30일 후 격리 목록에서 제거됩니다.

상태가 **[!UICONTROL Valid]**(으)로 변경됩니다.

>[!CAUTION]
>
>주소가 **[!UICONTROL Quarantine]** 또는 **[!UICONTROL Denylisted]** 상태인 수신자는 이메일을 수신하더라도 제거되지 않습니다.

### 수동 업데이트 {#unquarantine-manual}

격리 목록에서 주소를 수동으로 제거할 수도 있습니다. 격리에서 주소를 수동으로 제거하려면 **[!UICONTROL Administration > Campaign Management > Non deliverables Management > Non deliverables and addresses]** 노드에서 해당 상태를 **[!UICONTROL Valid]**(으)로 변경할 수 있습니다.

![상태 드롭다운 목록이 열려 있고 올바른 상태가 선택된 주소 레코드를 격리에서 제거하기 위해 선택합니다](assets/tech-quarantine-status.png)

### 벌크 업데이트 {#unquarantine-bulk}

이메일이 수신자에게 성공적으로 전달될 수 없기 때문에 이메일이 바운스로 잘못 표시되는 ISP 중단과 같은 특정 상황에서 격리 목록에 대한 대량 업데이트를 수행해야 할 수 있습니다.

벌크 갱신을 수행하려면

1. 워크플로우를 만들고 격리 테이블(**[!UICONTROL nms:address]**)에 쿼리를 추가하여 영향을 받는 수신자를 필터링합니다
2. 쿼리 조건을 사용하여 다음과 같이 격리 해제해야 하는 주소를 식별합니다.
   * **전자 메일 도메인(@domain)**&#x200B;이 영향을 받는 ISP 도메인과 같습니다.
   * 작동 중지 시간 내에 **상태 업데이트(@lastModified)**
   * **상태(@status)**&#x200B;이(가) 격리 상태와 같음
3. **[!UICONTROL Update data]** 활동을 추가하여 주소 상태를 **[!UICONTROL Valid]**(으)로 설정합니다.

그러면 **[!UICONTROL Database cleanup]** 워크플로우에 의해 주소가 격리 목록에서 자동으로 제거되며 이후 게재에 포함될 수 있습니다.

## 관련 항목

* [게재 실패 이해](delivery-failures.md) - 다양한 유형의 게재 실패와 Campaign에서 바운스를 처리하는 방법에 대해 알아봅니다.
* [게재 모니터링](delivery-dashboard.md) - 게재 로그에 액세스하고 게재 성능을 모니터링합니다.
* [게재 모범 사례](../start/delivery-best-practices.md) - 배달 가능성을 유지하고 격리를 피하기 위한 모범 사례

