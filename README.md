<div align="center">

<img src="./docs/hero/hero-concert.png.png" width="900" alt="VStage Artist">

# VStage Artist

### VR 트래커로 아바타를 조종하고 관객과 실시간으로 공연을 나누는 Host Client

**Unity · Photon Fusion 기반 Artist / Host Performance Client**

🏆 **2025 K-디지털 챌린지 가상융합서비스 개발자 경진대회 우수상** · 오프라인 전시 시연 <sub>(자세한 내용은 [Award · Exhibition](#award--exhibition))</sub>

<br>

<a href="https://youtu.be/li5ZXuARi1g"><img src="./docs/hero/full-demo-thumbnail-gif1.gif" width="390" alt="VStage Full Demo thumbnail 1"></a>
<a href="https://youtu.be/li5ZXuARi1g"><img src="./docs/hero/full-demo-thumbnail-gif2.gif" width="390" alt="VStage Full Demo thumbnail 2"></a>

<sub>실제 공연 장면 · <a href="https://youtu.be/li5ZXuARi1g">전체 데모 영상 보기 ▶</a></sub>

<br><br>

![Unity](https://img.shields.io/badge/Unity-6000.1.2f1-000000?style=flat-square&logo=unity&logoColor=white)
![CSharp](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![VIVE](https://img.shields.io/badge/HTC_VIVE-OpenXR-00B2FF?style=flat-square)
![OpenXR](https://img.shields.io/badge/OpenXR-XR-5C2D91?style=flat-square)
![Photon Fusion](https://img.shields.io/badge/Photon-Fusion-004480?style=flat-square)
![URP](https://img.shields.io/badge/Unity-URP-222222?style=flat-square)

</div>

---

# Contents

1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Team Members & Roles](#team-members--roles)
4. [Technology Stack](#technology-stack)
5. [System Architecture](#system-architecture)
6. [AI Communication Sequence](#ai-communication-sequence)
7. [Technical Challenges](#technical-challenges)
8. [Core Code](#core-code)
9. [Project Structure](#project-structure)
10. [Development Environment](#development-environment)
11. [Known Limitations](#known-limitations)
12. [Award · Exhibition](#award--exhibition)
13. [Related Repository / Notice](#related-repository--notice)

---

# Project Overview

## Problem

VR 콘서트에서 공연자(아티스트)가 실제로 몸을 움직이고 표정을 지어도, 그 움직임이 관객 클라이언트에 자연스럽고 지연 없이 전달되지 않으면 "같은 공연을 보고 있다"는 몰입이 깨집니다. VStage Artist는 다음 질문에서 출발했습니다.

> **한 명의 공연자가 VR 트래커로 만든 퍼포먼스를 여러 관객에게 동시에, 같은 타이밍으로 전달할 수 있을까?**

## Solution

VStage Artist는 호스트(공연자) 한 명이 VR 트래커와 얼굴 추적 장비로 아바타를 직접 조작하고, Photon Fusion으로 본 회전값과 표정 데이터를 모든 클라이언트에 실시간 복제합니다. 공연 시작·타임라인 재생·AI 키워드 표시 시점도 네트워크 Tick 기준으로 동기화합니다.

```text
VR 트래커 (Head / Hand / Waist / Foot)
      ↓
FinalIK VRIK Full-Body Solve
      ↓
VIVE Facial Tracking (Lip Blendshape)
      ↓
Photon Fusion Networked Bone / Facial Data
      ↓
Host Space 입력 → 공연 시작 Tick 공유 → Timeline 재생
      ↓
AI Trigger → 키워드/감정 RPC → Audience UI
```

| 항목 | 내용 |
| --- | --- |
| 프로젝트 | VStage - Virtual Concert Platform |
| 클라이언트 | Artist / Host Performance Client |
| 주요 플랫폼 | PC VR (HTC VIVE, OpenXR) |
| Engine | Unity 6 (6000.1.2f1) |
| Language | C# |
| Network | Photon Fusion (Host-Authoritative) |
| Communication | NativeWebSocket, Newtonsoft.Json, UnityWebRequest |

---

# Key Features

<table>
<tr>
<td width="360" valign="middle">

<img src="docs/features/host-avatar-sync.gif" width="340" />

</td>
<td valign="top">

### 01. Host Avatar Sync (VRIK Full-Body)

호스트 한 명의 전신 움직임을 여러 클라이언트가 동일하게 관전할 수 있어야 했습니다.

* FinalIK VRIK가 VR 트래커(Head/Hand, 옵션 Waist/Foot) 데이터로 전신 IK를 계산
* 루트 위치·회전과 최대 100개 슬롯 `NetworkArray<Quaternion>`으로 본 회전값을 `FixedUpdateNetwork()`에서 송신
* Client는 VRIK/Animator를 비활성화하고 수신한 회전값을 `Transform.rotation`에 직접 적용해 연산 충돌 없이 포즈만 재현
* NaN/Infinity 및 쿼터니언 정규화 여부를 검증해 유효하지 않은 데이터는 적용하지 않음

`Assets/03_Scripts/Photon/VRIKNetworkPlayer.cs`

</td>
</tr>
<tr>
<td width="360" valign="middle">

<img src="docs/features/automated-vr-calibration.jpg" width="340" />

</td>
<td valign="top">

### 02. Automated VR Calibration

트래커마다 다른 사용자의 신체 비율과 바닥 높이를 매번 수동으로 맞추기 어려웠습니다.

* `FullyAutomatedVRCalibration`이 사용자 신체 치수를 측정해 아바타 비율과 추적 대상을 보정
* `VRIKGroundConstraint`로 지면 높이를 실시간 조절 (`Q`/`E` 증가·감소, `R` 초기화)
* `Space` 보정 시작, `Escape` 진행 중 취소, `R` 초기화로 재시도 가능
* `PersistentCalibrationData`(ScriptableObject)에 보정값 보관

`Assets/03_Scripts/Calibration/FullyAutomatedVRCalibration.cs` · `Assets/03_Scripts/Calibration/VRIKGroundConstraint.cs` · `Assets/03_Scripts/Calibration/PersistentCalibrationData.cs`

</td>
</tr>
<tr>
<td width="360" valign="middle">

<img src="docs/features/networked-performance-timing.jpg" width="340" />

</td>
<td valign="top">

### 03. Networked Performance Timing

호스트가 공연을 시작한 시점과 각 클라이언트가 그 신호를 수신하는 시점 사이에 네트워크 지연이 있어, 그대로 재생하면 타임라인이 어긋납니다.

* 호스트가 `Space`를 누르면 `PerformanceController`가 현재 `Runner.Tick`을 `StartShowRPC`로 전체에 전파
* `TimelineController`는 공유된 시작 Tick + 5초 지연 목표 Tick을 계산하고, 이미 지난 시간만큼 `timeline.time`을 앞당겨 재생해 지연을 보정
* 공연 시작 후 33초에 호스트가 AI 서버로 키워드 분석을 요청하고, 34초(씬에 따라 39초)에 전체 클라이언트로 텍스트 표시 RPC를 전송

`Assets/03_Scripts/Photon/PerformanceSync/PerformanceController.cs` · `Assets/03_Scripts/TimelineController.cs` · `Assets/03_Scripts/Photon/TimeLineBinding.cs`

</td>
</tr>
<tr>
<td width="360" valign="middle">

<img src="docs/features/ai-keyword-relay-display.gif" width="340" />

</td>
<td valign="top">

### 04. AI Keyword Relay & Display

외부 AI 서버의 분석 결과를 호스트가 대표로 받아 모든 관객에게 동일하게 전달해야 했습니다.

* 공연 33초 시점에 `WebSocketVoiceClient`가 `/ws/trigger`로 `gauge_full` 신호 전송 (버튼으로 수동 트리거도 가능 - `GaugeTriggerButton`)
* 응답으로 받은 `keywords`/`emotions` 배열을 `Newtonsoft.Json`으로 역직렬화해 `AIResponseStore`에 저장
* 최대 20쌍까지 인덱스 단위로 하나씩 RPC 전송 (`SendSingleAIDataRPC`)해 배열 길이 불일치를 방지
* `DisplayAITextRPC` 수신 시 `TMP_PRO`가 키워드를 순차 표시하고, `EmotionColorMapper`가 감정 문자열을 색상으로 변환

`Assets/03_Scripts/Api/WebSocketVoiceClient.cs` · `Assets/03_Scripts/Api/AIResponseStore.cs` · `Assets/03_Scripts/Api/TMP_PRO.cs` · `Assets/03_Scripts/AudienceReactDisplay/EmotionColorMapper.cs`

</td>
</tr>
</table>

> Photon Fusion 기본 세션 구조와 VRIK 전신 IK 기반은 [VStage Audience](https://github.com/Virtual-Idol-Concert-Platform/VStage_Audience)와 공유하는 팀 공동 시스템 위에서 확장되었습니다.

---

# Team Members & Roles

VStage는 여러 저장소와 여러 작성자가 참여한 팀 프로젝트입니다. 아래 역할은 Git history와 팀에서 확인한 담당 영역을 기준으로 정리했습니다.

| 프로필 | 팀원 | 주요 파트 | 역할 |
| --- | --- | --- | --- |
| [<img src="https://github.com/carlton368.png" width="60">](https://github.com/carlton368) | 이원진 | 아티스트용 앱 및 관객용 앱 그래픽 | 아티스트용 앱 개발 · 관객용 앱 렌더링 및 전체 그래픽 조정 |
| [<img src="https://github.com/TaeyeongHan2.png" width="60">](https://github.com/TaeyeongHan2) | 한태영 | 관객용 앱 개발 | Vision Pro·Meta Quest 3 XR R&D · OpenXR Hand Tracking 연구 및 관객 인터랙션 적용 · 음성·AI 응답 연동 · 응원봉·Recording Feedback |
| [<img src="https://github.com/rkdql.png" width="60">](https://github.com/rkdql) | 이선아 | 아트·VFX | 무대 모델링 · VFX 제작 · 캐릭터 조정 |
| [<img src="https://github.com/MinJuuu91923.png" width="60">](https://github.com/MinJuuu91923) | 박도빈 | AI 서버 | AI 서버 개발 및 클라이언트 응답 연동 협의 |

---

# Technology Stack

버전은 [Packages/manifest.json](Packages/manifest.json)과 [ProjectSettings/ProjectVersion.txt](ProjectSettings/ProjectVersion.txt) 기준입니다.

## Engine / Language

| Technology | Version | 사용 목적 |
| --- | --- | --- |
| Unity | 6000.1.2f1 | Host Client 및 공연 Runtime |
| C# | - | Interaction, Network, Avatar, Runtime Logic |

## XR

| Technology | Version | 사용 목적 |
| --- | --- | --- |
| XR Interaction Toolkit | 3.1.2 | XR Interaction 기반 |
| HTC VIVE OpenXR | 로컬 2.5.1 `.tgz` 참조 | VIVE 트래킹 및 얼굴 추적 |
| Input System | 1.14.0 | 입력 처리 |

## Networking / Communication

| Technology | Version | 사용 목적 |
| --- | --- | --- |
| Photon Fusion | `Assets/Photon` | 호스트 권한 기반 아바타·공연 동기화 |
| NativeWebSocket | `Assets/Plugins/NativeWebSocket` | AI 서버 음성/트리거 WebSocket 통신 |
| Newtonsoft.Json | 3.2.1 | 키워드/감정 JSON 역직렬화 |
| UnityWebRequest | Unity 내장 | `/process-form` HTTP POST (실험적 경로) |

## Graphics / Animation

| Technology | Version | 사용 목적 |
| --- | --- | --- |
| Universal Render Pipeline | 17.1.0 | 무대 렌더링 |
| Visual Effect Graph | 17.1.0 | Particle/VFX |
| Timeline | 1.8.7 | 공연 시퀀스 |
| Cinemachine | 3.1.4 | 공연 카메라 |
| FinalIK (VRIK) | `Assets/Plugins` 내 포함 | 전신 역운동학 |
| MagicaCloth2 / lilToon | `Assets/MagicaCloth2`, `Packages/jp.lilxyzw.liltoon` | 천 시뮬레이션 및 캐릭터 셰이더 |

Volumetric Light(`com.cqf.urpvolumetricfog`)와 Easy Text Effects(`com.qiaozhilei.easy-text-effects`)는 Git URL 패키지로 참조하므로, 패키지 복원에는 해당 저장소 접근이 필요합니다.

---

# System Architecture

```mermaid
flowchart TD
    Host["Artist / Host<br/>VR Tracker + VIVE Facial Tracking"]

    subgraph Client["VStage Artist Client"]
        VRIK["FinalIK VRIK<br/>Full-Body Solve"]
        Facial["SimpleShinanoFacialTracking<br/>Lip Blendshape"]
        NetPlayer["VRIKNetworkPlayer<br/>Bone / Facial Networked Data"]
        Perf["PerformanceController<br/>Show Start Tick"]
        Timeline["TimelineController<br/>Delay-Compensated Playback"]
        WS["WebSocketVoiceClient<br/>gauge_full Trigger"]
    end

    Fusion["Photon Fusion Session<br/>(TestRoom)"]
    Audience["Audience Spectator Clients"]
    TriggerWS["External AI Trigger WebSocket"]
    Store["AIResponseStore"]
    UI["TMP_PRO + EmotionColorMapper"]

    Host --> VRIK
    Host --> Facial
    VRIK --> NetPlayer
    Facial --> NetPlayer
    NetPlayer -->|"Root/Bone Quaternion, Facial 6ch"| Fusion
    Fusion --> Audience

    Perf -->|"Space → StartShowRPC(Tick)"| Fusion
    Fusion --> Timeline
    Perf -->|"33s: gauge_full"| WS
    WS <-->|"keywords / emotions JSON"| TriggerWS
    WS --> Store
    Perf -->|"34s(default): DisplayAITextRPC"| Fusion
    Fusion --> UI
    Store --> UI
```

기본 Build Settings에서 활성화된 씬은 `Assets/01_Scenes/TextFuncCheck.unity`입니다. AI 서버 내부의 STT·감정 분석 알고리즘은 이 저장소에 포함되어 있지 않습니다.

---

# AI Communication Sequence

```mermaid
sequenceDiagram
    actor Host as Artist / Host
    participant Perf as PerformanceController
    participant WS as WebSocketVoiceClient
    participant TriggerWS as AI Trigger WebSocket
    participant Store as AIResponseStore
    participant Fusion as Photon Fusion
    participant UI as Audience UI (TMP_PRO)

    Host->>Perf: Space 입력 (공연 시작)
    Perf->>Fusion: StartShowRPC(Runner.Tick)
    Fusion-->>Perf: 전 클라이언트 Tick 동기화
    Note over Perf: 경과 33초
    Perf->>WS: SendGaugeSignal()
    WS->>TriggerWS: "gauge_full" 전송
    TriggerWS-->>WS: keywords / emotions JSON
    WS->>Store: EmotionKeywordData 저장
    Perf->>Fusion: SendSingleAIDataRPC (index별, 최대 20개)
    Note over Perf: 경과 34초 (씬별 상이, 최대 39초)
    Perf->>Fusion: DisplayAITextRPC
    Fusion-->>UI: 키워드 순차 표시 + 감정 색상 적용
```

AI Response(키워드·감정)와 Host Avatar Sync(본·표정)는 서로 다른 네트워크 경로로 동작하는 별개의 흐름입니다.

---

# Technical Challenges

| 문제 | 해결 방식 |
| --- | --- |
| 여러 클라이언트가 하나의 공연 시작 시점을 정확히 공유해야 함 | 호스트가 `Runner.Tick`을 RPC로 전파하고, 각 클라이언트가 Tick 차이만큼 `timeline.time`을 앞당겨 재생 시작점을 보정 |
| 네트워크 환경에서 VRIK 풀바디 IK를 클라이언트마다 계산하면 충돌·비용이 큼 | 호스트에서만 IK를 계산하고, 클라이언트는 VRIK/Animator를 비활성화한 채 수신한 Root/Bone 회전값을 `Transform.rotation`에 직접 적용 |
| 네트워크 데이터 유실·초기화 이전 값 적용 시 아바타가 T-pose 등으로 깨짐 | `IsDataInitialized` 플래그와 NaN/Infinity/쿼터니언 정규화 유효성 검증을 통과한 데이터만 적용 |
| AI 키워드·감정 응답을 배열째 한 번에 보내면 클라이언트별 배열 길이가 어긋날 위험 | 인덱스 단위로 하나씩 `SendSingleAIDataRPC`를 호출해 최대 20개까지 순차 전송 |
| VR 트래커 대상(Head/Hand/Waist/Foot)이 씬마다 존재 여부가 달라 초기화가 실패할 수 있음 | 이름 기반 자동 탐색 후 탐색된 대상 개수를 로그로 남기고, 없는 대상은 VRIK 기본 동작으로 대체 |

---

# Core Code

| 기능 | 코드 | 역할 |
| --- | --- | --- |
| Host/Client 스폰 | [BasicSpawner.cs](Assets/03_Scripts/Photon/BasicSpawner.cs) | 자동 호스트 접속(5초), 세션 시작, 호스트 아바타 생성/제거 |
| Avatar Sync | [VRIKNetworkPlayer.cs](Assets/03_Scripts/Photon/VRIKNetworkPlayer.cs) | 호스트 본/표정 데이터 송신, 클라이언트 포즈 직접 적용 및 유효성 검증 |
| VR 보정 | [FullyAutomatedVRCalibration.cs](Assets/03_Scripts/Calibration/FullyAutomatedVRCalibration.cs) | 신체 측정·비율 계산·보정 상태 관리 |
| 지면 보정 | [VRIKGroundConstraint.cs](Assets/03_Scripts/Calibration/VRIKGroundConstraint.cs) | 바닥 높이 실시간 조절 |
| 얼굴 추적 | [SimpleShinanoFacialTracking.cs](Assets/03_Scripts/Facial/SimpleShinanoFacialTracking.cs) | VIVE Lip Expression → 블렌드셰이프 매핑 |
| 공연 진행 | [PerformanceController.cs](Assets/03_Scripts/Photon/PerformanceSync/PerformanceController.cs) | 공연 시작, AI 요청/표시 타이밍, 키워드 RPC |
| 타임라인 지연 보정 | [TimelineController.cs](Assets/03_Scripts/TimelineController.cs) | 공유 시작 Tick 기준 지연 보정 재생 |
| 별도 타임라인 바인딩 | [TimeLineBinding.cs](Assets/03_Scripts/Photon/TimeLineBinding.cs) | 태그·트랙 이름 기반 자동 바인딩 및 수동 재생 제어 |
| AI WebSocket | [WebSocketVoiceClient.cs](Assets/03_Scripts/Api/WebSocketVoiceClient.cs) | `gauge_full` 트리거 전송, 키워드/감정 수신 |
| AI 저장소 | [AIResponseStore.cs](Assets/03_Scripts/Api/AIResponseStore.cs) | 수신 키워드·감정 저장 및 갱신 이벤트 |
| 키워드 UI | [TMP_PRO.cs](Assets/03_Scripts/Api/TMP_PRO.cs) | 키워드 순차 표시 및 텍스트 효과 |
| 감정 색상 | [EmotionColorMapper.cs](Assets/03_Scripts/AudienceReactDisplay/EmotionColorMapper.cs) | 감정 문자열 → 색상 매핑 |

---

# Project Structure

```text
VStage_Artist/
├── Assets/
│   ├── 01_Scenes/                 # 공연·네트워크·텍스트 테스트 씬
│   ├── 02_Prefabs/                # 프리팹
│   ├── 03_Scripts/
│   │   ├── Api/                   # WebSocket, AI 데이터 저장, 텍스트 표시
│   │   ├── AudienceReactDisplay/  # 감정별 색상 매핑
│   │   ├── Calibration/           # 신체 측정, VRIK 보정, 보정 UI
│   │   ├── Facial/                # VIVE 얼굴 추적 → 블렌드셰이프
│   │   ├── LyricsData/            # 공연 큐 데이터
│   │   ├── Photon/                # 세션, 아바타 및 공연 동기화
│   │   ├── TextAnimation/         # 텍스트 연출
│   │   └── UI/                    # UI 표현
│   ├── Art/                       # 캐릭터, 무대, VFX 등
│   ├── Audio/                     # 오디오 에셋
│   ├── Timeline/, Timelines/      # 타임라인 에셋
│   ├── Photon/, Plugins/          # 네트워크 및 외부 플러그인
│   └── XR/, XRI/                  # XR 관련 에셋과 설정
├── Packages/                      # 패키지 의존성
└── ProjectSettings/                # 에디터, 입력, XR, 빌드 설정
```

---

# Development Environment

이 저장소는 포트폴리오 공개용 Unity 프로젝트입니다. 전체 공연 실행에는 다음 외부 요소가 필요할 수 있습니다.

* Unity 6000.1.2f1
* HTC VIVE 및 OpenXR 지원 PC VR 환경
* Photon Fusion App ID 및 Network 설정
* Audience Client (VStage Audience)
* 외부 AI Trigger WebSocket 서버

> **Asset License Notice**: 이 저장소에는 캐릭터·무대 텍스처 등 `Assets/Art`, `Assets/Photon`, `MagicaCloth2` 하위의 일부 유료/서드파티 에셋이 포트폴리오 시연 목적으로 함께 커밋되어 있습니다. 해당 에셋을 재배포·재사용할 계획이라면 원 배포처의 라이선스 조건을 먼저 확인해야 합니다.

## Getting Started

1. Unity Hub에서 **Unity 6000.1.2f1** 설치 후 `Assets`, `Packages`, `ProjectSettings`가 있는 `VStage_Artist` 폴더를 프로젝트로 엽니다.
2. `Packages/manifest.json`의 `com.htc.upm.vive.openxr`는 로컬 `.tgz` 경로를 참조합니다. HTC VIVE OpenXR 2.5.1 패키지를 준비해 Package Manager에서 tarball로 추가하거나 `file:` 경로를 실제 위치로 교체합니다.
3. 사용 장비에 맞는 OpenXR 런타임과 XR Plug-in Management 설정을 확인하고, 얼굴 추적을 사용할 경우 VIVE Facial Tracking 기능이 지원되는 장비를 연결합니다.
4. `Assets/Photon/Fusion/Resources/PhotonAppSettings.asset`에 Photon Fusion App ID를 입력하고, `BasicSpawner._hostAvatarPrefab`에 네트워크 아바타 프리팹을 연결합니다. 세션 이름은 코드에 `TestRoom`으로 고정되어 있어 변경하려면 `BasicSpawner.cs`를 직접 수정해야 합니다.
5. `WebSocketVoiceClient`의 `audioWebSocketUrl` / `triggerWebSocketUrl`을 실행할 AI 서버 주소로 교체합니다. 씬에 직렬화된 Inspector 값도 함께 확인합니다. 키워드를 수신하는 공연자 측은 `isHost`를 켭니다.
6. Build Settings에서 실행할 씬(`TextFuncCheck.unity` 등)이 활성 상태인지 확인한 뒤 Windows 대상으로 Build & Run합니다.
7. VStage Audience Client와 동일한 Photon Room Name으로 접속합니다.

AI Trigger WebSocket 서버와 Audience Client 없이는 VR 아바타 동기화와 타임라인 재생만 로컬에서 확인할 수 있습니다.

## 조작 방법

| 입력 | 담당 컴포넌트 | 동작 |
| --- | --- | --- |
| `Space` | `PerformanceController` | 호스트 공연 시작 |
| `Space` / `Escape` / `R` | `FullyAutomatedVRCalibration` | 보정 시작 / 진행 중 취소 / 초기화 |
| `Q` / `E` / `R` | `VRIKGroundConstraint` | 높이 증가 / 감소 / 설정 초기화 |
| `N` | `CameraToggle` | 지정 카메라 활성화 토글 |
| `S` / `Shift+S` | `NetworkedTimeLineBinding` | 별도 타임라인 경로의 호스트 재생·정지 / 즉시 바인딩 시도 |
| `D` / `T` | `NetworkedTimeLineBinding` | 타임라인 상태 / 아바타 Transform 로그 |

보정과 공연 시작에 `Space`가 중복되므로, 같은 씬에서 두 컴포넌트가 함께 활성화되어 있으면 동시에 반응할 수 있습니다.

---

# Known Limitations

이 저장소를 코드 기준으로 분석하며 확인한 미완성/주의 사항입니다.

* `Api/MicRecorder.cs`는 전체가 주석 처리되어 있어 자체 녹음 컴포넌트로 동작하지 않습니다.
* `Api_Reaction.cs`는 응답의 `trigger`/`effect`를 로그로만 출력하며, 실제 이펙트 실행은 구현되어 있지 않습니다. 요청 주소도 코드에 고정되어 있습니다.
* `BasicSpawner`는 호스트 이전(Host Migration) 콜백에서 로그만 남기므로, 자동 재접속·호스트 이전 복구가 완성된 것으로 가정하면 안 됩니다.
* 공연 제어는 1회 시작 중심으로, 반복 공연을 위한 상태 초기화 흐름은 별도 점검이 필요합니다.
* `aiDisplayTime` 기본값은 코드상 34초지만, `Artist_app_final` 등 일부 씬에는 39초로 저장되어 있어 씬별로 실제 표시 시점이 다를 수 있습니다.
* 성능 수치, 최소·권장 PC 사양, 지원 장비 전체 목록은 실측 검증 자료가 없어 별도로 명시하지 않습니다.

---

# Award · Exhibition

<table>
<tr>
<td width="50%" align="center">

<img src="./docs/achievements/award.jpg" width="100%" alt="가상융합서비스개발자경진대회 우수상">

**2025 K-디지털 챌린지: 가상융합서비스 개발자 경진대회 우수상**
<br><sub>주최·주관: 과학기술정보통신부 · 정보통신산업진흥원 · 한국전파진흥협회</sub>

</td>
<td width="50%" align="center">

<img src="./docs/achievements/exhibition-booth.jpg" width="100%" alt="VStage 전시 부스">

**오프라인 전시 부스 운영**
<br><sub>관람객 대상 XR 콘서트 시스템 시연 · 2025 대한민국 가상융합산업대전(KMF2025), 2025.11.12–14, 킨텍스</sub>

</td>
</tr>
</table>

관련 기사: [뉴스핌 — 2025 대한민국 가상융합산업대전(KMF2025)](https://www.newspim.com/news/view/20251112001232)

---

# Related Repository / Notice

## VStage Audience

관객 측 XR Interaction Client입니다.

[VStage Audience Repository](https://github.com/Virtual-Idol-Concert-Platform/VStage_Audience)

<!-- TODO: docs 이미지(hero, features, achievements) 실제 촬영본으로 교체 -->
