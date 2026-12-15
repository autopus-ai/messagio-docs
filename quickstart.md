# 발송 없는 첫 메시지 미리보기

이 예제는 `POST /v1/messages/preview`만 호출합니다. 수신자에게 발송 요청을 접수하지 않습니다. 미리보기에는 `message:send` 권한이 필요합니다. 이 권한으로 실제 발송도 가능하므로 서버에서만 키를 사용하세요.

## 준비

1. [콘솔](https://messag.io/console)에서 사용할 워크스페이스와 문자 채널의 이용 가능 여부를 확인합니다. 사용할 수 있는 발신번호가 있어야 합니다.
2. 개발자 메뉴에서 `message:send` 권한이 있는 API 키를 만들고, 발신번호 목록에서 사용할 발신번호의 ID를 확인합니다.
3. 다음 세 값을 서버 실행 환경에 넣습니다. 예제는 아래 이름으로 환경 변수를 읽습니다.

| 변수 | 값 |
| --- | --- |
| `MESSAGIO_API_KEY` | 발급받은 API 키 전체 |
| `MESSAGIO_SENDER_ID` | 승인된 발신번호의 ID |
| `MESSAGIO_RECIPIENT` | 미리보기용으로 사용을 허가받은 E.164 형식의 번호 |

[SDK 목록](README.md)에서 설치할 언어를 선택하세요. 아직 레지스트리에서 패키지를 찾을 수 없다면 아래 소스 설치 방법을 이용하세요. 팀 프로젝트에는 검토한 릴리스 버전을 고정하는 편이 좋습니다.

## Node.js

Node.js 22.13 이상과 npm이 필요합니다. 예제 폴더에서 다음을 실행합니다.

```sh
git clone https://github.com/autopus-ai/messagio-node.git
(cd messagio-node && npm install && npm run build)
npm install ./messagio-node
```

다음 내용을 `preview.mjs`에 저장하고 `node preview.mjs`를 실행하세요.

```js
import { MsgmcpClient } from "@messagio/sdk";

const origin = "https://api.messag.io";
const client = new MsgmcpClient({
  publicBaseURL: origin,
  p5BaseURL: origin,
  apiKey: process.env.MESSAGIO_API_KEY,
});

const result = await client.preview({
  sender_id: process.env.MESSAGIO_SENDER_ID,
  recipient: process.env.MESSAGIO_RECIPIENT,
  classification: "TRANSACTIONAL",
  mode: "NORMAL",
  requested_type: "SMS",
  body: "Your appointment is confirmed.",
});
console.log(result.resolved_type, result.body_bytes);
```

## Python

Python 3.9 이상에서 가상 환경을 만들고 다음을 실행합니다. 아래 실행 경로는 macOS와 Linux 기준입니다.

```sh
git clone https://github.com/autopus-ai/messagio-python.git
python3 -m venv .venv
.venv/bin/python -m pip install ./messagio-python
```

다음 내용을 `preview.py`에 저장한 뒤 `.venv/bin/python preview.py`를 실행하세요. 패키지 이름은 `messagio-sdk`이고 Python에서 불러올 이름은 `msgmcp`입니다.

```python
import os
from msgmcp import Composition, MsgmcpClient

origin = "https://api.messag.io"
client = MsgmcpClient(origin, origin, os.environ["MESSAGIO_API_KEY"])
message = Composition(
    sender_id=os.environ["MESSAGIO_SENDER_ID"],
    recipient=os.environ["MESSAGIO_RECIPIENT"],
    classification="TRANSACTIONAL",
    mode="NORMAL",
    requested_type="SMS",
    body="Your appointment is confirmed.",
)
result = client.preview(message)
print(result.resolved_type, result.body_bytes)
```

## 결과 확인

두 예제는 최종 메시지 유형과 본문 바이트 수만 출력합니다. 응답이 거절되면 [오류 확인 순서](api.md#오류-확인-순서)를 따라가세요. 미리보기가 성공해도 실제 전송 결과는 별도로 확인해야 합니다.

## English

Use an approved sender and a workspace with SMS enabled. Put a server-side API key with the `message:send` scope in `MESSAGIO_API_KEY`, the approved sender ID in `MESSAGIO_SENDER_ID` and an authorized E.164 number in `MESSAGIO_RECIPIENT`. Follow the source installation steps and save the corresponding sample as `preview.mjs` or `preview.py`. Run `node preview.mjs` or `.venv/bin/python preview.py`. Both samples print the resolved message type and body length in bytes. They only request a preview. The key can also authorize real sends. Keep it out of client applications.

[개발자 문서 홈](README.md) · [HTTP API](api.md)
