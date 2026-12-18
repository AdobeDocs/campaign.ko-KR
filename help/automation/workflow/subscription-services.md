---
product: campaign
title: 구독 서비스
description: 구독 서비스 워크플로우 활동에 대해 자세히 알아보기
feature: Workflows, Targeting Activity, Subscription Services Activity
version: Campaign v8, Campaign Classic v7
exl-id: 919630ed-b39f-40e5-b893-f3a203713b15
TQID: 'https://experienceleague.adobe.com/JT5ZcURy2sxP9UclzGhhwJgaSpcv3Exi2X6FRUmCNc0'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
  - id: 2454f09c-f028-5647-8fef-1e986ec2d4e5
    internal-label: Subscription Services Activity
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '468'
ht-degree: 1%
---
# 구독 서비스{#subscription-services}

>[!BEGINSHADEBOX]

**이 페이지에서:** 구독 서비스 활동을 구성하고, 구독 또는 구독 취소 작업을 선택하고, 확인 메시지를 보내어 받는 사람에게 서비스 구독 또는 구독 취소를 알리는 방법을 알아봅니다.

>[!ENDSHADEBOX]

**구독 서비스** 유형 활동을 사용하면 전환에 지정된 모집단에 대한 정보 서비스 구독을 만들거나 삭제할 수 있습니다.

이를 구성하려면 다음 예와 같이 활동을 편집하고 해당 레이블을 입력한 다음 실행할 작업(구독 또는 구독 취소)과 관련 서비스를 선택합니다.

![등록 또는 구독 취소가 포함된 구독 서비스 활동, 확인 메시지 옵션 및 서비스 목록](assets/edit_service_inscription.png)

1. 활동의 레이블을 입력합니다.
1. 실행 종료 시 전환을 만들려면 **[!UICONTROL Generate an outbound transition]**&#x200B;을(를) 선택합니다.

   일반적으로 타겟의 정보 서비스 구독은 타겟팅 워크플로의 끝을 표시하므로 옵션이 기본적으로 활성화되지 않습니다.

1. 선택한 정보 서비스에 지정된 모집단을 구독하거나 구독하지 않으려면 **[!UICONTROL Subscription]** 또는 **[!UICONTROL Unsubscription]**&#x200B;을(를) 클릭합니다.
1. 받는 사람에게 서비스를 구독 또는 구독 취소했음을 알리려면 **[!UICONTROL Send a confirmation message]**&#x200B;을(를) 선택하십시오.

   이 메시지의 내용은 정보 서비스와 관련된 게재 템플릿에 지정됩니다.

## 예: 뉴스레터에 수신자 목록 구독 {#example--subscribe-a-list-of-recipients-to-a-newsletter}

다음 워크플로에서는 한 번의 작업으로 뉴스레터를 받을 수 있는 수신자 목록을 만들어 파리에 거주하는 직장인을 대상으로 구독하도록 합니다.

이렇게 하려면 이미 구독한 수신자도 제외해야 합니다.

>[!CAUTION]
>
>수신자를 서비스에 수동으로 가입하기 전에 이러한 수신자가 사용자의 통신 수신에 동의하는지 확인하십시오.

![3개의 쿼리가 교차를 제공한 다음 목록 업데이트 및 구독 서비스 활동을 제공합니다](assets/subscription_services_example.png)

1. 다음 세 개의 쿼리를 추가합니다.

   * 18세에서 60세 사이의 수신자 타겟팅 1명.
   * 두 번째 타겟은 파리에 거주하는 수신자입니다.
   * 현재 뉴스레터를 구독하지 않는 세 번째 타겟팅 수신자입니다.

1. 교차 활동을 추가하여 다른 결과를 상호 참조합니다.
1. 원하는 경우 목록 업데이트를 삽입하여 최신 구독자 목록을 최신 상태로 유지합니다.
1. 구독 서비스 활동을 삽입한 다음 이를 두 번 클릭하여 구성합니다.
1. 활동 레이블을 입력하고 **[!UICONTROL Subscription]**&#x200B;을(를) 선택합니다.

   원하는 경우 **[!UICONTROL Send a confirmation message]** 상자를 선택하여 수신자에게 뉴스레터 구독을 알릴 수 있습니다.

1. 뉴스레터가 속한 폴더를 선택한 다음 표시되는 목록에서 뉴스레터를 선택합니다.
1. **[!UICONTROL Generate outbound transition]**&#x200B;을(를) 선택하지 않은 상태로 두면 이 활동이 워크플로의 끝을 표시하고 **[!UICONTROL Ok]**&#x200B;을(를) 클릭합니다.

워크플로우 실행 중에 세 가지 쿼리 모두에 해당하는 수신자가 목록에 추가되고 뉴스레터를 구독합니다.

수신자의 **[!UICONTROL Subscription]** 탭으로 이동하여 구독이 성공했는지 확인할 수 있습니다.

## 입력 매개 변수 {#input-parameters}

* tableName
* 스키마

각 인바운드 이벤트는 이러한 매개 변수로 정의된 대상을 지정해야 합니다.
