# 개발자 문서에 기여하기

[메시지오 개발자 문서](https://messag.io/developers)의 원고는 [developers](developers) 폴더에 있습니다. 수정할 파일을 열고 편집한 뒤 Pull Request를 보내 주세요. 예제에는 실제 API 키와 고객 정보를 넣지 마세요. 검토와 웹 배포를 거치면 사이트에 반영됩니다.

## 새 문서 만들기

영문 소문자와 숫자, 하이픈으로 파일 이름을 정합니다. 예를 들어 `developers/events.mdx`는 `/developers/events`에서 읽고 `/developers/events.md`에서 Markdown으로 내려받습니다. 시작 문서는 `index.mdx`입니다.

```md
---
title: 이벤트 수신하기
label: 이벤트 수신
group: 발송과 운영
intro: 웹훅으로 발송 결과를 받는 방법을 알아봅니다.
order: 55
updated: "2026-12-16"
terms: webhook 수신
---

## 수신 주소 준비 {#endpoint}

콘솔에서 이벤트를 받을 HTTPS 주소를 등록하세요.
```

목차는 두 번째 수준 제목으로 만듭니다. 외부에서 연결한 제목의 앵커는 유지하세요. 표, 체크리스트, 취소선과 각주를 쓸 수 있습니다. 각주와 참조 링크 정의는 문서 끝에 모아도 됩니다. 링크에는 HTTPS 주소 또는 슬래시로 시작하는 사이트 경로를 사용하세요. 이미지는 사이트 내 경로를 사용합니다.

## 코드와 그림

코드 펜스 첫 줄에 언어를 쓰고 필요한 경우 `title="사용 예"`와 `highlight="1,3"`을 붙입니다. Mermaid는 흐름도, 시퀀스, 상태, 클래스, ER 다이어그램을 지원합니다. 독자가 그림 없이도 이해할 수 있도록 핵심 내용을 글로 설명해 주세요.

```mermaid
flowchart LR
  A[요청 접수] --> B[이벤트 수신]
```

## MDX 구성 요소

일반 Markdown에는 `.md`를 사용합니다. `.mdx`에서는 다음 블록을 추가로 쓸 수 있습니다. 각 태그를 별도 줄에 적습니다. 자바스크립트 표현식과 모듈 가져오기, 임의 HTML은 허용하지 않습니다.

```mdx
<Callout title="참고">
예제는 테스트 수신 주소를 사용합니다.
</Callout>

<Details title="응답 확인">
이벤트에 포함된 메시지 ID를 확인하세요.
</Details>

<Tabs>
<Tab title="Node.js">
Node.js에서 호출하는 예제
</Tab>
<Tab title="Python">
Python에서 호출하는 예제
</Tab>
</Tabs>
```

로컬 동영상에는 `<Video src="/media/example.mp4" title="설정 안내" />`를 사용합니다. 페이지에 표시되는 대화형 도구는 웹 화면에서 이용하세요.
