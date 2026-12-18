---
title: Adobe Campaign 기본 제공 보고서
description: 기본 제공 보고서
feature: Reporting
role: User
level: Beginner
exl-id: b63e6905-3bd4-4de4-9e7e-7638e5fc1192
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RhCg7xBGV7zT23x2WGHFHDPhk3mYF9YB8GPqWLI5Hcs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1357'
ht-degree: 1%
---
# Adobe Campaign 기본 제공 보고서 {#ootb-reports}

>[!BEGINSHADEBOX]

**이 페이지에서:** Campaign 홈페이지와 보고서 탭에서 기본 제공 보고서를 열고 배달 데이터에 빠르게 액세스할 수 있도록 데이터 새로 고침 및 전자 메일 배달 비율을 이해하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

이 페이지에서는 Adobe Campaign 기본 제공 보고서, 해당 콘텐츠 및 컨텍스트 목록을 제공합니다. Adobe Campaign은 클라이언트 콘솔 또는 인터넷 브라우저로 액세스할 수 있는 다양한 기본 제공 보고서를 제공합니다.

다음 유형의 보고서를 사용할 수 있습니다.

* 전체 플랫폼에 대한 보고서입니다. [자세히 알아보기](global-reports.md).
* 게재 보고서. [자세히 알아보기](delivery-reports.md).

Campaign 홈페이지, 전용 보고서 대시보드 또는 게재 목록에서 기본 제공 보고서에 액세스할 수 있습니다. 보고서가 UI에 표시되는 방식은 컨텍스트에 따라 다릅니다.

주요 보고서 목록은 홈페이지에서 사용할 수 있으며, 이를 통해 게재 데이터에 빠르게 액세스할 수 있습니다. 이 목록은 필요에 따라 변경할 수 있습니다. **[!UICONTROL Reports]** 탭에 보고서를 추가하는 방법도 배울 수 있습니다.

이러한 사용자 지정 구성에 대한 자세한 내용은 [보고서에 대한 액세스 구성](configuring-access-to-the-report.md)을 참조하세요. 편집 중인 보고서에 대해 가능한 다른 작업은 [보고서에 대한 작업](actions-on-reports.md)에 자세히 설명되어 있습니다.


## 기본 제공 보고서 액세스 {#access-ootb-reports}

Campaign 기본 제공 보고서에 액세스하려면:

1. Adobe Campaign 인터페이스의 **[!UICONTROL Reports]** 탭을 선택합니다.

   ![Campaign 홈에서 강조 표시된 보고서 탭으로 기본 제공 보고서의 전역 보고서 목록을 표시합니다.](assets/reporting-access-from-home.png)

1. 검색 필드를 사용하여 표시된 보고서를 필터링합니다.

1. 그런 다음 표시할 보고서를 클릭합니다.

   ![예산에 검색 필드로 필터링된 전역 보고서 목록에서 일치하는 보고서를 열어 봅니다.](assets/edit-a-report.png)

1. 보고서 목록으로 돌아가려면 화면 상단의 **[!UICONTROL Back]** 링크를 클릭합니다.

   ![보고서 목록으로 돌아가려면 오른쪽 상단에 [뒤로] 단추가 강조 표시된 비용 분석 보고서입니다.](assets/back-button.png)

캠페인 또는 게재와 관련된 보고서는 해당 대시보드를 통해 액세스할 수 있습니다.

![보고서 링크가 강조 표시된 게재 대시보드로 게재 보고서를 나열합니다.](assets/reporting-on-delivery.png)

원칙은 아래와 같이 목록, 서비스, 오퍼 등에 대해 동일합니다.

![목록 보고서에 액세스하기 위해 보고서 링크가 강조 표시된 목록 대시보드입니다.](assets/reporting-on-offer.png)


## 데이터 신선도 및 이메일 게재율 {#data-freshness}

게재 보고서는 동시에 새로 고쳐지지 않는 게재 로그 및 카운터를 기반으로 합니다.

* 게재 로그는 매시간 중간 소싱 인스턴스에서 마케팅 인스턴스로 복사되며 카운터는 10분마다 업데이트됩니다. 따라서 보고서에 표시되는 데이터는 소스에 따라 약간 지연될 수 있습니다.
* 전자 메일 피드백이 [EFS(전자 메일 피드백 서비스)](../send/send.md#email-feedback-service)에 의해 처리되면 전자 메일 게재의 **[!UICONTROL Success]** 비율은 0%부터 시작되며 처음에는 숨겨질 수 있습니다. 이메일 서비스 공급자가 메시지 상태를 보고하면 증가합니다. 하드 바운스는 속도를 즉시 변경하지 않고(로그: **실패**), 임시 바운스도 변경하지 않으며, 성공한 재시도로 속도를 높입니다(로그: **전송됨**).

## 게재 보고서 {#reports-on-deliveries}

Adobe Campaign에서 제공하는 기본 제공 보고서는 아래 표에서 확인할 수 있습니다.

이러한 보고서의 내용에 대한 자세한 내용은 [Adobe Campaign 기본 제공 게재 보고서](delivery-reports.md)를 참조하세요.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>레이블 및 내부 이름</strong><br /> </td> 
   <td> <strong>설명</strong><br /> </td> 
   <td> <strong>스키마</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> 사용자 활동(recipientActivity)<br /> </td> 
   <td> 기간별 열람, 클릭 및 거래 분석.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 게재 처리량(처리량)<br /> </td> 
   <td> 게재 처리량 차트(메시지/시간 및 Mbits/초)<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 실패 및 바운스 수(오류)<br /> </td> 
   <td> 원인 및 도메인별 바운스 및 게재 불가.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 추적 표시기(deliveryFeedback)<br /> </td> 
   <td> 받는 사람 동작 추적을 위한 주요 지표의 요약입니다.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 추적 표시기(mobileAppDeliveryFeedback)<br /> </td> 
   <td> 모바일 응용 프로그램에 대한 게재의 지표 추적.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 브라우저(browserStatistics)<br /> </td> 
   <td> 메시지를 클릭한 수신자가 사용하는 브라우저에 대한 통계입니다.<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> 소셜 네트워크에 공유(deliveryForward)<br /> </td> 
   <td> 활동 및 메일 열기 통계를 공유하는 중입니다.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 핫 클릭(hoturl)<br /> </td> 
   <td> 메시지와 클릭률을 중첩하여 표시합니다.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 가설 보고서(deliveryHypothesis)<br /> </td> 
   <td> 게재 가설에 대한 측정값 요약을 표시합니다.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 게재 통계(statisticsPerDelivery)<br /> </td> 
   <td> 이메일 도메인당 통계(처리된 메시지, 배달된 메시지, 하드 바운스, 소프트 바운스, 클릭 수, 구독 취소).<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 활동 통계 공유(forwardActivities)<br /> </td> 
   <td> 기간별 공유 활동, 열기 및 구독 분석.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 추적 통계(trackingStatistics)<br /> </td> 
   <td> 실행, 클릭 및 거래 속도 보고서입니다.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 게재 요약(deliverySending)<br /> </td> 
   <td> 게재 지표 요약: 대상, 제외 및 보낸 메시지.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 게재 요약(deliveryStatistics)<br /> </td> 
   <td> 선택한 게재에 대한 요약 테이블: 타겟, 제외 및 보낸 메시지.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 운영 체제(osStatistics)<br /> </td> 
   <td> 메시지를 클릭한 수신자가 사용하는 운영 체제에 대한 통계입니다.<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> 반응성 비율(deliveryFeedbackSocial)<br /> </td> 
   <td> 게재 반응성 속도 및 반응 분석.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> URL 및 클릭 처리량(topUrlDelivery)<br /> </td> 
   <td> 대부분의 응답 URL 및 연결된 클릭 스트림입니다.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
 </tbody> 
</table>

## 캠페인에 대한 보고서 {#reports-on-campaigns}

캠페인에 대한 보고서는 **nms:operation** 테이블의 데이터와 관련이 있습니다.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>레이블 및 내부 이름</strong><br /> </td> 
   <td> <strong>설명</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> 사용자 활동(operationRecipientActivity)<br /> </td> 
   <td> 기간별 열기, 클릭 수 및 트랜잭션 분류는 Campaign에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 게재 처리량(operationThroughput)<br /> </td> 
   <td> 게재 처리량 차트(메일/시간 및 Mbits/초)는 Campaign에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 캠페인 경비(budgetOperationExpenses)<br /> </td> 
   <td> 캠페인 라인 항목을 자세히 표시합니다. Campaign에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 실패 및 바운스 수(operationErrors)<br /> </td> 
   <td> 원인 및 도메인별 바운스 및 비게재 항목은 캠페인에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 비용 라인 탐색(budgetExplorerOperation)<br /> </td> 
   <td> 비용 라인에 대한 설명 분석은 MRM에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 추적 표시기(operationFeedback)<br /> </td> 
   <td> 주요 추적 지표 개요: 열기, 클릭 수 및 트랜잭션 수는 캠페인에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 소셜 네트워크에 공유(operationForward)<br /> </td> 
   <td> 활동 및 메일 열기 통계 공유는 캠페인에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 가설 보고서(operationHypothesis)<br /> </td> 
   <td> 캠페인에 따라 캠페인 게재에 대한 가설 측정 요약을 표시합니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 활동 통계 공유(forwardActivityOpt)<br /> </td> 
   <td> 기간당 공유 활동, 열기 및 구독에 대한 분석은 캠페인에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 게재 요약(operationStatistics)<br /> </td> 
   <td> 캠페인 게재의 요약 차트: 타겟, 제외 및 보낸 메시지.<br /> </td> 
  </tr> 
  <tr> 
   <td> URL 및 클릭 처리량(operationTopUrlDelivery)<br /> </td> 
   <td> 대부분의 응답 URL 및 연결된 클릭 스트림은 Campaign에 따라 다릅니다.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## 서비스에 대한 보고서 {#reports-on-services}

서비스에 대한 보고서는 **nms:service** 테이블의 데이터와 관련이 있습니다.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>레이블 및 내부 이름</strong><br /> </td> 
   <td> <strong>설명</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Fan 획득(socialAcquisitionsByWebapp)<br /> </td> 
   <td> 잠재 고객 확보를 가능하게 한 웹 애플리케이션은 무엇입니까? 소셜 마케팅 추가 기능에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 구독 분류(mobileAppDistribution)<br /> </td> 
   <td> 모바일 응용 프로그램당 활성 구독의 분류는 모바일 앱 채널 추가 기능에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 구독 추적(subscriptionsProgress)<br /> </td> 
   <td> 정보 서비스 구독의 발전<br /> </td> 
  </tr> 
  <tr> 
   <td> 반응성 속도(socialReactionRate)<br /> </td> 
   <td> 최신 게재의 반응성 비율은 얼마입니까? 소셜 마케팅 추가 기능에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 반응성 비율(mobileAppReactivityRate)<br /> </td> 
   <td> 최신 게재에 대한 반응성 비율은 모바일 앱 채널 추가 기능에 따라 다릅니다.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## 예산 보고서 {#budget-reports}

Adobe Campaign에서 제공하는 기본 제공 보고서는 아래 표에서 확인할 수 있습니다.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>레이블 및 내부 이름</strong><br /> </td> 
   <td> <strong>설명</strong><br /> </td> 
   <td> <strong>스키마</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> 프로그램에 연결된 비용(budgetProgramCost)<br /> </td> 
   <td> 프로그램 비용 분류입니다.<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> 예산 진화(budgetEvolution)<br /> </td> 
   <td> 약정 수준별 예산 비용 진화.<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> 예산의 누적 진화(budgetCumulativeEvolution)<br /> </td> 
   <td> 약정 수준별로 분류된 누적 예산 비용의 발전. </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> 비용 라인 탐색(budgetExplorerBudget)<br /> </td> 
   <td> 비용 라인에 대한 설명 분석입니다.<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> 비용 라인 탐색(budgetExplorer)<br /> </td> 
   <td> 비용 라인에 대한 설명 분석입니다.<br /> </td> 
   <td> nms:costLine<br /> </td> 
  </tr> 
  <tr> 
   <td> 비용 라인 탐색(budgetExplorerPlan)<br /> </td> 
   <td> 비용 라인에 대한 설명 분석입니다.<br /> </td> 
   <td> nms:plan<br /> </td> 
  </tr> 
  <tr> 
   <td> 비용 라인 탐색(budgetExplorerProgram)<br /> </td> 
   <td> 비용 라인에 대한 설명 분석입니다.<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> 예산 요약(예산)<br /> </td> 
   <td> 기본 비용, 경비 범주 및 예산에 대한 스냅숏입니다.<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
 </tbody> 
</table>

## 시뮬레이션에 대한 보고서 {#reports-on-simulations}

시뮬레이션에 대한 보고서는 **nms:simulation** 테이블의 데이터와 관련이 있습니다.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>레이블 및 내부 이름</strong><br /> </td> 
   <td> <strong>설명</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> 시뮬레이션 제외 세부 정보(dlvSimuLossDetail)<br /> </td> 
   <td> 모든 제외 원인에 대한 자세한 테이블입니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 등급별 오퍼 분류(offerSimulationRanking)<br /> </td> 
   <td> 시뮬레이션에서의 오퍼를 등급별로 분류합니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 시뮬레이션 요약(dlvSimuLossSummary)<br /> </td> 
   <td> 시뮬레이션 볼륨 및 제외에 대한 요약입니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 중복 통계(dlvSimuOverlapping)<br /> </td> 
   <td> 게재 대상 중복 볼륨입니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 시뮬레이션으로 인한 제외 요약(dlvSimuLossSimu)<br /> </td> 
   <td> 시뮬레이션으로 인한 제외 테이블입니다.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## 웹 애플리케이션에 대한 보고서 {#reports-on-web-applications}

웹 응용 프로그램에 대한 보고서는 **nms:WebApp** 테이블의 데이터와 관련이 있습니다.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>레이블 및 내부 이름</strong><br /> </td> 
   <td> <strong>설명</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> 설명서(surveyDictionary)<br /> </td> 
   <td> 설문 조사 구조에 대한 설명은 설문 조사 관리자 추가 기능에 따라 다릅니다.<br /> </td> 
  </tr> 
  <tr> 
   <td> 주(surveyProperties)<br /> </td> 
   <td> 설문 조사 속성<br /> </td> 
  </tr> 
  <tr> 
   <td> 응답 분류(surveyDistribution)<br /> </td> 
   <td> 질문에 대한 응답 분석.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## 기타 ootb 보고서 {#other-ootb-reports}

다음 보고서도 기본으로 제공됩니다. 자세한 내용은 관련 기능에 대한 문서를 참조하십시오.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>레이블 및 내부 이름</strong><br /> </td> 
   <td> <strong>설명</strong><br /> </td> 
   <td> <strong>스키마</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> 오퍼 분석(offerAnalysis)<br /> </td> 
   <td> 날짜 및 채널당 오퍼 분석은 상호 작용 추가 기능에 따라 다릅니다.<br /> </td> 
   <td> nms:offer<br /> </td> 
  </tr> 
  <tr> 
   <td> 리마케팅 효율성(remarketingEffect)<br /> </td> 
   <td> 리마케팅 효율성 측정<br /> </td> 
   <td> nms:webEvent<br /> </td> 
  </tr> 
  <tr> 
   <td> 소셜 잠재 고객 확보 기록(socialVisitorStatistics)<br /> </td> 
   <td> X(이전 Twitter) 및 Facebook 잠재 고객 확보 기록은 소셜 마케팅 추가 기능에 따라 다릅니다.<br /> </td> 
   <td> nms:visitor<br /> </td> 
  </tr> 
  <tr> 
   <td> 최근 제안 추적(recentPropositions)<br /> </td> 
   <td> 실시간 제안 추적<br /> </td> 
   <td> nms:propositionRcp<br /> </td> 
  </tr> 
 </tbody> 
</table>
