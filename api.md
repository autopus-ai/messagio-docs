# HTTP API · 주요 요청과 응답

기본 주소는 `https://api.messag.io`입니다. 아래 표는 서버에서 워크스페이스 API 키로 호출하는 주요 경로입니다. 사용 가능한 채널 및 작업은 워크스페이스 설정과 권한에 따라 달라집니다.

| 메서드와 경로 | 필요한 권한 | 성공 응답 | 목적 |
| --- | --- | --- | --- |
| `GET /v1/senders` | `sender:read` | 200 | 발신번호 목록 조회 |
| `POST /v1/messages/preview` | `message:send` | 200 | 문자 유형과 내용 미리보기 |
| `POST /v1/messages` | `message:send` | 202 | 실제 문자 발송 접수 |
| `GET /v1/messages/{message_id}` | `message:read` | 200 | 접수한 메시지의 상태 확인 |
| `GET /v1/messages` | `message:read` | 200 | 메시지 목록 조회 |
| `POST /v1/emails` | `email:send` | 200 | 실제 이메일 발송 요청 |
| `GET /v1/emails` | `email:read` | 200 | 이메일 목록 조회 |

## 문자 미리보기

서버에서 `Authorization: Bearer <API_KEY>` 헤더를 설정합니다. POST 요청의 본문은 `Content-Type: application/json`으로 보냅니다. 아래 예제의 꺾쇠괄호 부분을 실제 값으로 교체해야 합니다. 운영 키는 런타임에서 불러오세요.

```http
POST /v1/messages/preview HTTP/1.1
Host: api.messag.io
Authorization: Bearer <API_KEY>
Content-Type: application/json

{
  "sender_id": "<SENDER_ID>",
  "recipient": "<AUTHORIZED_E164_NUMBER>",
  "classification": "TRANSACTIONAL",
  "mode": "NORMAL",
  "requested_type": "SMS",
  "body": "Your appointment is confirmed."
}
```

`resolved_type`은 실제 구성된 유형, `body_bytes`는 본문 바이트 수, `composition_digest`는 구성 결과를 식별하는 값입니다. 발송 요청과 미리보기는 별도 작업입니다. 실행 가능한 예제는 [첫 미리보기](quickstart.md)에 있습니다.

## 발송과 상태 확인

1. 내용, 발신번호, 수신자, 광고 여부와 비용을 확인한 후 발송을 승인하세요. `TEST` 모드도 비용이 발생할 수 있습니다.
2. 같은 발송 의도에 사용할 고유한 `Idempotency-Key`를 요청 전에 생성해 서버에 보관합니다. 실제 전송은 `POST /v1/messages`로 접수합니다.
3. 202 응답의 `message_id`를 저장하고 `GET /v1/messages/{message_id}`로 진행 상황을 확인합니다. 접수 성공만으로 수신자에게 전달됐다고 표시하지 마세요.
4. 응답이 끊겨 결과가 불확실하면 같은 키와 원래 본문을 보존하고 상태를 확인합니다. 새 키로 무작정 다시 보내면 중복 접수가 발생할 수 있습니다. 멱등 키는 요청 접수의 중복을 제한하며 최종 전달 횟수는 보장하지 않습니다.

## 오류 확인 순서

| 응답 | 먼저 확인할 것 |
| --- | --- |
| 400 | 입력 형식, 필수 필드 및 요청 유형 |
| 401 | 발급받은 자격 증명의 종류와 유효 상태 |
| 403 | 해당 작업의 권한과 워크스페이스 설정 |
| 409 | 이미 처리 중인 요청 또는 기존 키와 다른 본문 여부 |
| 429 | 서버가 지정한 대기 시간과 작업별 요청 한도 |
| 5xx 또는 네트워크 오류 | 변경 요청의 접수 여부와 기존 요청 키 |

모든 경로에서 같은 오류 집합을 반환하지는 않습니다. 장애 문의에는 발생 시각, 요청 ID와 오류 코드를 포함하고 키와 본문은 제외하세요.

## English

Use a workspace API key as a bearer token from your server. The table lists the required scopes and success status for each route. The sample previews a transactional SMS. A successful preview does not send. For a real message, persist an idempotency key before submitting, keep the original request if its outcome is uncertain and use the returned message ID to check delivery separately.

[Node.js 레퍼런스](https://github.com/autopus-ai/messagio-node/blob/main/docs/REFERENCE.md) · [개발자 문서 홈](README.md)
