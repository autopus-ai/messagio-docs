# 메시지오 개발자 문서 · Messagio developer guides

메시지오를 처음 연결한다면 [발송 없는 첫 미리보기](quickstart.md)로 API 키와 메시지 구성을 확인하세요. AI 도구에서 시작한다면 [원격 MCP로 폼과 이메일 초안 만들기](mcp.md)를 따라 하세요.

**English** · Start with a [message preview](quickstart.md#english) that does not submit a send, inspect the [HTTP API reference](api.md) or prepare a [form and welcome email using MCP](mcp.md#english). The table below links to source repositories. Check each project's release notes and registry for availability before installing.

[개발자 문서 읽기](https://messag.io/developers) · [MDX 원고](developers) · [문서 작성 및 수정 가이드](AUTHORING.md)

## 설치 파일 · Downloads

[Node.js·브라우저·React Native SDK 0.2.0 및 MCP 0.3.0 다운로드](https://github.com/autopus-ai/messagio-docs/releases/tag/sdk-2026-12-22) · [공식 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.autopus-ai%2Fmessagio/versions/latest)

Node.js, 브라우저, React Native, n8n, 로컬 MCP는 위 GitHub 릴리스에서 받으세요. [Python·Ruby·Java 설치 파일](https://github.com/autopus-ai/messagio-docs/releases/tag/sdk-2026-12-15)도 계속 내려받을 수 있습니다. SHA256SUMS를 함께 제공합니다. [로컬 MCP 설치](mcp.md#로컬-mcp-설치)를 참고하세요. 다른 언어의 소스는 아래의 저장소에 있습니다. 목록의 레지스트리 열은 대상 서비스이며, 개별 등록 상태는 각 레지스트리에서 확인하세요.

- Go 모듈 · `go get github.com/autopus-ai/messagio-go@v0.1.0`
- Swift Package Manager · `https://github.com/autopus-ai/messagio-ios`, version `0.1.0`
- 원격 MCP · `https://api.messag.io/v2/mcp` (OAuth)

**English** · Use the GitHub release for direct downloads, including both the Node SDK and the local MCP package. Verify the checksums before installing. The registry column below lists distribution targets, not a guarantee of availability.

## 작업별 안내

| 하고 싶은 일 | 시작점 |
| --- | --- |
| 서버에서 메시지 미리보기 | [Node.js와 Python으로 시작하기](quickstart.md) |
| 요청 권한, 응답 코드, 중복 접수 확인 | [API 레퍼런스](api.md) |
| 상담 폼 준비, 승인 전 자동화 검토 | [MCP 연결과 초안 교환](mcp.md) |
| 연동 예제와 에이전트용 스킬 살펴보기 | [예제](https://github.com/autopus-ai/messagio-examples) · [스킬](https://github.com/autopus-ai/messagio-skills) |

## SDK와 연동 도구 · Source repositories

아래는 소스 저장소와 배포 대상입니다. 저장소 공개와 패키지 게시는 시점이 다를 수 있습니다. 설치 전 해당 저장소의 릴리스와 레지스트리에서 버전을 확인하세요. 사용할 수 있는 기능은 계정 권한과 워크스페이스의 채널 설정에 따라 달라집니다.

| 저장소 | 패키지 또는 모듈 | 배포 대상 |
| --- | --- | --- |
| [Node.js SDK](https://github.com/autopus-ai/messagio-node) | `@messagio/sdk` | npm |
| [Browser SDK](https://github.com/autopus-ai/messagio-browser) | `@messagio/sdk-browser` | npm |
| [React Native SDK](https://github.com/autopus-ai/messagio-react-native) | `@messagio/sdk-react-native` | npm |
| [MCP server (local stdio)](https://github.com/autopus-ai/messagio-mcp) | `@messagio/mcp` | npm |
| [n8n community node](https://github.com/autopus-ai/n8n-nodes-messagio) | `n8n-nodes-messagio` | npm |
| [Python SDK](https://github.com/autopus-ai/messagio-python) | `messagio-sdk` | PyPI |
| [Go SDK](https://github.com/autopus-ai/messagio-go) | `github.com/autopus-ai/messagio-go` | Go modules |
| [Java SDK](https://github.com/autopus-ai/messagio-java) | `io.messag:messagio-java` | Maven Central |
| [Kotlin SDK](https://github.com/autopus-ai/messagio-kotlin) | `io.messag:messagio-kotlin` | Maven Central |
| [Android SDK](https://github.com/autopus-ai/messagio-android) | `io.messag:messagio-android` | Maven Central |
| [Ruby SDK](https://github.com/autopus-ai/messagio-ruby) | `messagio` | RubyGems |
| [Rust SDK](https://github.com/autopus-ai/messagio-rust) | `messagio` | crates.io |
| [PHP SDK](https://github.com/autopus-ai/messagio-php) | `messagio/messagio-php` | Packagist |
| [.NET SDK](https://github.com/autopus-ai/messagio-dotnet) | `Messagio` | NuGet |
| [iOS SDK](https://github.com/autopus-ai/messagio-ios) | `Messagio (SPM) · MessagioCDP, MessagioPush (CocoaPods)` | SwiftPM · CocoaPods |
| [Flutter SDK](https://github.com/autopus-ai/messagio-flutter) | `messagio` | pub.dev |

## 문의와 기여

[개발자 센터](https://messag.io/developers) · [콘솔](https://messag.io/console) · [문의](https://messag.io/contact)

문서에 잘못된 내용이 있으면 재현 단계와 사용한 SDK 버전을 알려 주세요. 공개 이슈에는 API 키, 쿠키, 전화번호, 이메일 주소나 메시지 원문을 올리지 마세요. 보안 문제는 [비공개 신고 안내](SECURITY.md)를 확인하세요.
