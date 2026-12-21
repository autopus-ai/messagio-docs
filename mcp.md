# 원격 MCP 연결과 초안 검토

메시지오의 원격 MCP를 연결해 상담 신청 폼과 안내 메일 초안을 준비합니다. 아래 요청 예시는 MCP 호스트에서 각 도구의 **arguments**로 전달하는 JSON입니다. 이 절차에서는 실제 고객을 대상으로 발송하거나 자동화를 활성화하지 않습니다.

## 로컬 MCP 설치

Node.js 22.13 이상에서 [GitHub 설치 파일](https://github.com/autopus-ai/messagio-docs/releases/tag/sdk-2026-12-22) 중 아래 두 패키지와 SHA256SUMS를 같은 폴더에 저장하세요. 체크섬이 일치하는지 확인한 다음 두 패키지를 함께 설치합니다.

```sh
npm install --ignore-scripts ./messagio-sdk-0.2.0.tgz ./messagio-mcp-0.3.0.tgz
```

MCP 호스트에서 `node`를 실행하고 설치 위치의 `node_modules/@messagio/mcp/dist/stdio.js`를 절대 경로로 전달하세요. 기본 설정에서는 네트워크 호출과 발송을 허용하지 않습니다. [멤버 세션 및 환경 변수](https://github.com/autopus-ai/messagio-mcp/blob/main/docs/REFERENCE.md#configuration)를 참고하세요. 아래 OAuth 연결은 원격 서버를 사용하는 경우에 적용됩니다.

## 고객 문의 확인

담당자로 배정된 문의를 멤버 세션으로 확인하세요. `get_customer_inbox_metrics`는 집계를, `list_customer_inbox_tickets`와 `get_customer_inbox_ticket`은 목록과 상태를 보여 줍니다. `preview_customer_inbox_draft`는 답변을 저장하거나 보내지 않습니다. 원문 확인과 최종 발송은 콘솔에서 진행하세요.

## OAuth 연결

1. MCP 호스트에 원격 서버 주소 `https://api.messag.io/v2/mcp`를 등록합니다. 호스트는 [보호 리소스 메타데이터](https://api.messag.io/.well-known/oauth-protected-resource/v2/mcp)에서 인가 서버를 확인할 수 있습니다.
2. 메시지오에 로그인하고 작업할 워크스페이스를 확인합니다. 클라이언트 ID 메타데이터 문서(CIMD)를 지원하는 호스트는 주소로 연결할 수 있습니다. 동적 등록(DCR)은 지원하지 않습니다. 사전 등록이 필요한 호스트는 [문의](https://messag.io/contact)로 요청하세요.
3. 워크스페이스의 첫 연결은 소유자 또는 관리자가 승인합니다. 필요한 권한만 선택하고 연결된 호스트의 도구 목록에서 사용하려는 도구가 보이는지 확인합니다. OAuth 토큰은 호스트가 관리하며 대화나 도구 인수에 붙여 넣지 않습니다.

| 작업 | 공통 `mcp:invoke` 외에 필요한 권한 |
| --- | --- |
| 폼 조회, 제출 건수 집계, 폼 초안 준비 | `crm:read` |
| 이메일 초안 작성과 발송 전 점검 | `email:send` |
| 자동화 조회와 미리 실행 | `automation:read` |
| 자동화 초안 저장 또는 변경 | `automation:write` |

원격 폼 초안을 만들거나 검증하려면 소유자 또는 관리자 역할이 필요합니다. `email:send`는 실제 이메일 발송에도 쓰이는 권한입니다. 호스트에서 발송과 활성화 도구는 실행 전 확인하도록 설정하세요.

## 1. 상담 신청 폼

`crm_forms`에 아래 인수로 템플릿을 검색합니다.

```json
{"action":"list_form_templates","query":"상담"}
```

결과에서 `consult`를 확인한 뒤 같은 도구로 초안을 만듭니다.

```json
{"action":"create_form_draft","template_id":"consult","form":{"name":"도입 상담 신청"}}
```

응답의 `draft` 객체를 복사합니다. [웹 폼](https://messag.io/console#crm-forms)에서 **새 폼 만들기 → MCP 초안 → 초안 검토 → 편집기에 적용**을 선택하고, 필요한 질문과 필수 여부, CRM 저장 위치, 개인정보 수집 문구와 보관 기간, 제출 허용 사이트를 확인합니다. 편집기에 적용해도 폼은 공개되지 않습니다. 검토를 마친 뒤 직접 저장하세요.

직접 만든 질문을 검증할 때는 다음처럼 `validate_form`에 정의를 전달합니다. 두 번째 질문은 앞에서 ‘기타’를 선택한 경우에만 새 단계에 나타납니다. `maps_to`가 `none`인 답변은 이번 제출에만 보관합니다.

```json
{
  "action": "validate_form",
  "form": {
    "name": "문의 유형",
    "fields": [
      {"key":"topic","label":"문의 유형","type":"select","options":["이용 방법","기타"],"maps_to":"none","required":true},
      {"key":"detail","label":"문의 내용","type":"text","maps_to":"none","required":true,"page_break":true,"show_if":{"key":"topic","value":"기타"}}
    ],
    "style": {"thanks_title":"문의가 접수됐어요","thanks_message":"접수해 주셔서 감사합니다."}
  }
}
```

| `crm_forms` 동작 | 활용 |
| --- | --- |
| `list_forms`, `get_form` | 저장된 폼의 ID를 찾고 정의를 확인합니다. |
| `list_form_templates`, `create_form_draft` | 템플릿으로 초안을 준비합니다. |
| `update_form_draft` | 기존 폼에서 편집용 복사본을 만듭니다. 배열을 전달하면 해당 배열 전체가 교체됩니다. |
| `validate_form`, `preview_form` | 정의를 검증하거나 질문과 단계를 확인합니다. |
| `get_form_share_link` | 접수 중인 폼의 공개 링크를 가져옵니다. |
| `get_form_metrics` | 원격 서버에서 개별 응답 내용 없이 전체 상태별 건수를 확인합니다. |
| `create_workflow_from_form` | 해당 폼의 제출만 대상으로 하는 자동화 시작 조건을 준비합니다. |

## 2. 안내 메일

원격 `draft_email`에 제목과 내용을 전달하세요.

```json
{
  "subject": "상담 신청을 받았습니다",
  "brief": {
    "heading": "신청해 주셔서 감사합니다",
    "paragraphs": ["담당자가 확인한 뒤 안내드리겠습니다."]
  }
}
```

`brief` 또는 지원하는 블록을 사용하면 편집용 `draft` 객체가 포함됩니다. [이메일 작성](https://messag.io/console/email/compose)에서 **디자인 → MCP 초안**으로 가져와 검토하세요. 수신자와 첨부 파일은 초안에 포함되지 않습니다. 원본 HTML만 사용한 경우에는 블록 초안이 반환되지 않습니다.

## 3. 후속 자동화

저장한 폼에 대해 `list_forms`에서 확인한 ID를 아래 예시의 `<FORM_ID>`와 바꿔 주세요.

```json
{"action":"create_workflow_from_form","form_id":"<FORM_ID>"}
```

결과에는 해당 폼의 제출 조건과 종료 단계가 있습니다. 아직 저장된 워크플로는 없습니다. [자동화 화면](https://messag.io/console#automation)에서 검토하거나, 에이전트로 작업할 경우 필요한 단계를 설정하고 `create_workflow_draft`에 `name`, `definition`, `idempotency_key`를 전달해 초안을 저장하세요. 저장 후에는 `preview_workflow`에서 대상, 예상 비용과 발송 조건을 확인합니다. 활성화는 별도 작업이며 정책에 따라 콘솔 승인이 필요합니다. 상담 폼 제출만으로 광고 수신 동의를 부여하지 마세요.

## 로컬 MCP를 선택할 때

로컬 호스트가 stdio 프로세스를 시작하는 환경에서는 [Messagio MCP](https://github.com/autopus-ai/messagio-mcp)를 사용하세요. 로컬 어댑터는 멤버 세션과 워크스페이스 설정이 필요하며 원격 OAuth 연결과 인증 방식이 다릅니다. `email_editor`로 메일 초안을, `automation_templates`로 자동화 예시를 구성할 수 있습니다. 로컬 `get_form_metrics`는 최근 응답 한 페이지에 한정됩니다.

## English

Connect an OAuth-capable MCP host to `https://api.messag.io/v2/mcp`. Select the intended workspace and the minimum scopes for your tools. With `mcp:invoke` and `crm:read`, an owner or administrator can use `crm_forms` to find a template, generate a draft and validate the questions. Copy the returned `draft` object into the form editor for review. Use `draft_email` with a brief to prepare a separate editable email. Preview automation before requesting activation. Preparing a draft does not send a message or activate a workflow.

[개발자 문서 홈](README.md) · [API 레퍼런스](api.md)
