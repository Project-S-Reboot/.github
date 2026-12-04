# Media over QUIC Streaming Platform

**Media over QUIC(MoQ)** 프로토콜을 기반으로 동작하는 실시간 스트리밍 플랫폼입니다.

**Claude Code** 및 다양한 AI 툴을 사용하는 프로젝트 입니다.

### 주요 구성
* **`relay`** — QUIC/WebTransport 기반 미디어 수신 및 팬아웃(Fan-out) 배포 엔진
* **`control-plane`** — 릴레이 노드 라우팅 및 트래픽 분산 제어
* **`api`** — 방송 세션 관리, 인증 및 스트림 키 발급
* **`worker`** — 비동기 미디어 파이프라인 및 백그라운드 작업 처리

### Core Stack
* **Protocol:** QUIC, WebTransport, MoQT (Media over QUIC Transport)
* **Media:** WebCodecs, LOC / CMAF
