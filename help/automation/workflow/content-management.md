---
product: campaign
title: 콘텐츠 관리
description: 콘텐츠 관리
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9b225f78-1959-4e4f-aa4e-ff8a63051154
TQID: 'https://experienceleague.adobe.com/7owt-TM494cZq-Knz55qMpCAAtGhlpaKOlf2iXXeqo4'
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
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 1%
---
# 콘텐츠 관리{#content-management}

>[!BEGINSHADEBOX]

**이 페이지에서:** 콘텐츠를 만들고 조작하고 이 콘텐츠를 기반으로 파일을 생성할 수 있도록 콘텐츠를 선택하고, 제목 또는 XML 콘텐츠를 업데이트하고, 저장하거나 생성하는 방법에 대해 알아봅니다.

>[!ENDSHADEBOX]

**콘텐츠 관리** 활동을 사용하면 콘텐츠를 만들고 조작하고 이 콘텐츠를 기반으로 파일을 생성할 수 있습니다. 그런 다음 &#39;게재&#39; 활동을 통해 이 콘텐츠를 게재할 수 있습니다.

>[!CAUTION]
>
>컨텐츠 관리는 선택적 Adobe Campaign 모듈입니다. 사용권 계약을 확인하십시오.

>[!NOTE]
>
>Adobe Campaign 웹 사용자 인터페이스를 사용하면 콘텐츠에 콘텐츠 조각을 사용할 수 있습니다. 이를 통해 마케팅 사용자는 하나 이상의 메시지에서 참조할 수 있는 재사용 가능한 구성 요소 덕분에 여러 사용자 지정 콘텐츠 블록을 사전 빌드할 수 있으므로 향상된 디자인 프로세스에서 메시지 콘텐츠를 신속하게 조합할 수 있습니다. 콘텐츠 조각에 대한 자세한 내용은 [Adobe Campaign 웹 UI 설명서](https://experienceleague.adobe.com/en/docs/campaign-web/v8/content/manage-reusable-content/fragments/fragments){target=_blank}를 참조하세요.

활동의 속성은 다음 세 단계로 나뉘어 있습니다.

* **콘텐츠 선택**: 콘텐츠를 이전에 만들었거나 활동을 통해 만들 수 있습니다.
* **콘텐츠 업데이트**: 작업에서 콘텐츠 제목을 수정하거나 모든 XML 콘텐츠를 가져올 수 있습니다.
* **작업**: 결과 콘텐츠를 저장하거나 생성할 수 있습니다.

  ![콘텐츠 관리 활동, 섹션 및 아웃바운드 전환을 수행하기 위한 콘텐츠 및 작업 업데이트](assets/content_mgmt_edit.png)

1. **컨텐츠**

   * **[!UICONTROL Specified in the transition]**

     이 옵션을 사용하면 전환에 지정된 콘텐츠를 사용할 수 있습니다. 즉, 콘텐츠 관리를 활성화하는 이벤트에는 **[!UICONTROL contentId]** 변수가 포함되어야 합니다. 이 변수는 이전 콘텐츠 관리 또는 모든 스크립트에 의해 설정할 수 있습니다.

   * **[!UICONTROL Explicit]**

     이 옵션을 사용하면 **[!UICONTROL Content]** 필드를 통해 이미 만들어진 콘텐츠를 선택할 수 있습니다. 이 필드는 **[!UICONTROL Explicit]** 옵션을 선택한 경우에만 표시됩니다.

     ![명시적 옵션이 선택되어 있고 콘텐츠 필드가 기존 콘텐츠로 설정된 콘텐츠 섹션](assets/content_mgmt_explicit.png)

   * **[!UICONTROL Calculated by a script]**

     콘텐츠 식별자는 스크립트에 의해 계산됩니다. **[!UICONTROL Script]** 필드를 사용하면 콘텐츠의 식별자(기본 키)를 평가하는 JavaScript 템플릿을 정의할 수 있습니다. 이 필드는 **[!UICONTROL Calculated by a script]** 옵션을 선택한 경우에만 표시됩니다.

     ![스크립트로 계산됨 및 스크립트 필드가 표시된 콘텐츠 섹션](assets/content_mgmt_script.png)

   * **[!UICONTROL New, created from a publication template]**

     게시 템플릿에서 새 컨텐츠를 만듭니다. 이 새 콘텐츠는 **[!UICONTROL String]** 필드에 지정된 파일에 저장됩니다. **[!UICONTROL Template]** 필드는 콘텐츠를 만드는 데 사용할 게시 템플릿을 지정합니다.

     ![선택한 게시 템플릿과 템플릿 및 채널 필드에서 새로 만든 콘텐츠 섹션](assets/content_mgmt_new.png)

1. **콘텐츠 업데이트**

   * **[!UICONTROL Subject]**

     이 필드에서는 콘텐츠의 제목을 수정할 수 있습니다.

   * **[!UICONTROL Access to data from an XML feed]**

     이 옵션을 사용하면 XSL 스타일시트를 통해 다운로드한 XML 문서에서 컨텐트를 만들 수 있습니다. 이 옵션을 선택하면 **[!UICONTROL URL]** 필드에 XML 콘텐츠 다운로드 URL이 지정됩니다. **[!UICONTROL XSL stylesheet]**&#x200B;에서 다운로드한 XML 문서를 변환하는 데 사용할 스타일시트를 지정할 수 있습니다. 이 속성은 선택 사항입니다.

     ![URL 및 XSL 스타일 시트 필드를 표시하는 XML 피드의 데이터에 대한 액세스를 검사하여 콘텐츠 섹션을 업데이트합니다](assets/content_mgmt_xmlcontent.png)

1. **실행할 작업**

   * **[!UICONTROL Save]**

     이 옵션은 생성되거나 수정된 콘텐츠를 저장합니다.

     아웃바운드 전환은 **[!UICONTROL contentId]** 변수에 저장된 콘텐츠를 매개 변수로 사용하여 한 번만 활성화됩니다.

   * **[!UICONTROL Generate]**

     이 옵션은 콘텐츠를 저장한 다음 &#39;파일&#39; 유형 게시로 각 변환 템플릿에 대한 출력 파일을 생성합니다.

     ![생성을 선택하고 게시 폴더 필드가 표시된 섹션을 수행하는 작업](assets/content_mgmt_generate.png)

     **[!UICONTROL contentId]** 변수에 저장된 콘텐츠의 식별자를 매개 변수로 사용하고 **[!UICONTROL filename]** 변수에 파일 이름을 사용하여 생성된 각 파일에 대해 아웃바운드 전환이 활성화됩니다.

## 입력 매개 변수 {#input-parameters}

* contentId

**[!UICONTROL Specified in the transition]** 옵션이 활성화된 경우 사용할 콘텐츠의 식별자입니다.

## 출력 매개 변수 {#output-parameters}

* contentId

  콘텐츠 식별자.

* 파일 이름

  선택한 작업이 **[!UICONTROL Generate]**&#x200B;인 경우 생성된 파일의 전체 이름입니다.
