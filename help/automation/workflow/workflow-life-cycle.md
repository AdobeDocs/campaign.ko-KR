---
product: campaign
title: 워크플로 수명 주기
description: 워크플로우의 라이프 사이클에 대해 자세히 알아보기
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 4356b90c-9d7c-49ef-88cd-716b2ccdb7f0
TQID: 'https://experienceleague.adobe.com/lrXuOzmsLhy3AfYLPzKfLd1-IVfB5r9xZZqoMdihYus'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 1%
---
# 워크플로 수명 주기 {#workflow-life-cycle}

>[!BEGINSHADEBOX]

**이 페이지에서:** 편집 중, 시작 및 완료 상태가 무엇을 의미하는지, 그리고 어떤 활동이 실행되었고 어떤 활동이 진행 중인지 식별할 수 있도록 워크플로 표시를 읽는 방법을 알아봅니다.

>[!ENDSHADEBOX]

워크플로우 주기에는 세 가지 주요 단계가 있습니다.

* **편집 중**

  초기 디자인 단계입니다. 이(가) 새 워크플로우를 만들면 상태는 &#39;편집 중&#39;입니다. 워크플로우는 아직 서버에서 처리되지 않으며 위험 없이 수정할 수 있습니다.

* **시작**

  초기 디자인 단계가 완료되면 워크플로우를 시작할 수 있습니다. 이 단계에서는 인스턴스가 서버에서 처리되고 개별 작업이 실행됩니다. 특정 예방 조치로 워크플로우를 수정할 수 있습니다.

* **완료됨**

  진행 중인 작업이 더 이상 없거나 연산자가 인스턴스를 명시적으로 중지한 경우 워크플로가 &#39;완료됨&#39;입니다.

예를 들어, 아래 워크플로우에서 **승인** 활동이 깜박이는 동안 **시작** 및 **게재** 활동의 윤곽이 표시됩니다.

![시작 및 게재 활동이 요약되어 있고 승인 활동이 실행 중인 워크플로우, 게재 제어 및 종료](assets/new-workflow-6.png)

즉, 처음 두 활동이 성공적으로 실행되었으며 승인이 진행 중입니다. 즉, 생성되었지만 아직 완료되지 않았습니다.

**Delivery** 활동 후 전환 위에 표시되는 **574 -Ok** 문자는 게재 준비가 574명의 수신자를 타겟팅하고 작업이 성공적으로 완료되었음을 의미합니다. 전환 실행 시 전환에 추가되는 이 정보는 데이터를 처리하는 활동에 의해 계산됩니다.

워크플로우가 시작되어 **승인** 활동에 지정된 그룹에 속한 연산자의 결정을 기다리는 중입니다. 그룹에 속하고 이메일 주소 또는 휴대폰 번호를 가진 운영자에게 알립니다.

워크플로우를 모니터링하는 방법에 대한 자세한 내용은 [워크플로우 실행 모니터링](monitor-workflow-execution.md)을 참조하십시오.
