# 💼 포트폴리오

> **"-"**<br><br>

<br>

##  Tech Stack
| **Languages** | ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) |
| :--- | :--- |
| **Engines** | ![Unreal](https://img.shields.io/badge/Unreal_Engine-313131?style=flat-square&logo=unrealengine&logoColor=white) |
| **Tools** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

<br>

## 📄 Projects

### 1. Project_Nayuta <sub>(사이드 프로젝트)</sub>
> **요약:** "언리얼 엔진을 사용한 멀티(리슨) 로그라이크 게임"

| Preview & Info |
| :---: |
| <img src="./images/Project_Nayuta.gif" width="600"> |
| <br>**개발 기간:** `2026.05 ~ 진행중`<br><br> **인원:** `1명`<br><br> **사용 기술:** `C++`, `UE5`, `Steam OSS`<br><br> **Repo:** [링크](https://github.com/1frbottom/UE5_Project_Nayuta)<br><br> **Youtube:** [링크](https://youtu.be/VkQyTnjKNqA)<br><br> |

#### 핵심 기여
1. 대규모 몬스터 처리 구조<br><br>
    - 이동 복제 대신 활성화 시 시드-타겟-스폰 위치만 복제해 각 머신이 같은 경로를 직접 계산. Object Pool과 `NetDormancy`로 대기 몬스터 관리.<br><br>
2. 서버 권위 멀티플레이 구조<br><br>
    - 서버: 전투-웨이브-보상 판정 처리, 클라이언트에게 받은 RPC로 행동 요청을 검증.<br><br>
    - 클라이언트: 행동은 Server RPC로 요청만 전송, 이동은 CMC 예측 (스프린트는 `SavedMove`로 동기화).<br><br>

#### 트러블슈팅

<ul>
<details>
<summary> 대규모 몬스터 처리 부하 및 이동 동기화 <em>—( click )</em></summary>

<br>

>**문제 상황:**
>
>- `800`마리 스폰 테스트에서 프레임타임이 마릿수에 비례해 급증하여 스터터링 발생.
>
><br><br>
>
>**원인 분석:**
>
>- 매 스폰 `SpawnActor()` → 할당/GC 부하.<br><br>
>- 이동 Sweep, 피격 오버랩, 체력바 위젯이 마릿수에 비례.<br><br>
>- `ReplicateMovement`로 트랜스폼을 전부 동기화하며 대역폭 포화.
>
><br><br>
>
>**해결 과정:**
>
>- 1차 (2026.05): 풀링, 이동 Sweep OFF, 공격은 distance로 판정, 체력바는 Material CPD로 교체.<br><br>
>- 2차 (2026.06): 이동 복제 OFF, 활성화 시 시드-타겟-스폰 위치만 복제해 각 머신이 직접 계산. `NetDormancy`, `NetCullDistance` 적용.<br><br>
>- 3차 (2026.08): 경사-계단 대응 전용 `UPawnMovementComponent`(바닥은 라인 트레이스, 수평 이동만 Sweep), `ShouldTick()`으로 틱 차단.<br><br>
>- 4차 (2026.11): 머신마다 몬스터가 밀려난 위치가 달라지는 문제 → 캡슐은 고정, 메시만 밀려 보이게 변경.
>
><br><br>
>
>**프로파일링:**
>
>- 2026.08 (클라, [영상](https://youtu.be/UQ7nFVs-mc0)): `100`마리 `7.46ms` → `800`마리 `30.84ms`, GPU `5.24` → `6.13ms`로 유지 → 병목은 게임 스레드.<br><br>
>- 2026.11 (Unreal Insights, [캡처](./images/Host(PC)_2_20261129.png)): 게임 스레드의 `61%`가 몬스터 Tick, 그중 `70%`가 이동(캡슐 Sweep, 오버랩 갱신 등). 약 `1,000`마리까지 송신 평균 `5.4KB/s`.<br><br>
>- 2026.12 (Unreal Insights, [캡처](./images/Host(PC)_2_20261213.png)): 회전을 이동 Sweep에 합쳐 몬스터 Tick당 이동 호출 `2.76` → `1.95`회(`−29%`), Tick당 시간은 `36.3` → `37.0µs`로 변화 없음 → 비용은 호출 수가 아닌 Sweep·오버랩 자체. 최적화 진행중.
<br><br>

</details>

<details>
<summary> 클라이언트 위치 보정 (러버밴딩) <em>—( click )</em></summary>

<br>

>**문제 상황:**
>
>- 클라이언트에서 스프린트하거나 몬스터와 겹칠 시 플레이어가 이전 위치로 튀는 현상 발생.
>
><br><br>
>
>**원인 분석:**
>
>- 기본 CMC는 클라이언트가 입력으로 먼저 움직이고, 서버 시뮬과 다르면 위치를 보정함.<br><br>
>- 스프린트: 속도 변경을 이동 패킷(`SavedMove`)이 아닌 `PlayerState` 복제에 의존해, 전환 시점에 서버-클라 간 적용 속도가 달라짐.<br><br>
>- 몬스터 겹침: 겹침 분리를 서버에서만 직접 위치를 옮겨 처리해, 클라 예측 경로에는 해당 이동이 반영되지 않음.
>
><br><br>
>
>**해결 과정:**
>
>- 스프린트 여부를 `SavedMove` 커스텀 플래그로 보내고, `GetMaxSpeed()`에서 양쪽이 같은 속도를 쓰게 함.<br><br>
>- 몬스터로부터 밀어내는 처리는 `AddMovementInput()`으로 전환해 양쪽에서 같은 입력을 재생하도록 함.<br><br>
>- 결과: 2인 플레이(클라 핑 최대 `270ms`)에서 서버 보정 `0`회.

</details>
</ul>

<br>
<hr>

### 2. Project_Kobeni <sub>(사이드 프로젝트, 개발 중)</sub>
> **요약:** "DX11 렌더링과 IOCP 서버를 직접 구현 중인 2D 벨트스크롤 멀티플레이 데모"

| Info |
| :---: |
| <br>**개발 기간:** `2026.12 ~ 진행중`<br><br> **인원:** `1명`<br><br> **사용 기술:** `C++`, `DX11`, `Winsock(IOCP)`, `Win32 API`<br><br> **Repo:** [링크](https://github.com/1frbottom/ProjectKobeni)<br><br> **Youtube:** <br><br> |

#### 구현 내용
1. DX11 렌더링<br><br>
    - 단위 사각형 버퍼를 공유하고, 오브젝트별 위치·크기·색은 상수 버퍼로 전달.<br><br>
2. IOCP 서버<br><br>
    - Accept 스레드와 워커 스레드 2개로 최대 4명 수신 처리. 세션당 수신을 1개만 걸어 패킷 조립 버퍼를 락 없이 사용.<br><br>
    - TCP 스트림을 `[Size][Type][Payload]` 기준으로 패킷 단위로 분리.<br><br>

#### 진행 예정
1. 서버 이동 동기화<br>
2. 서버 권위 히트 판정<br>
3. 경직·히트스톱<br><br>

<br>
<hr>

### 3. Horror <sub>(사이드 프로젝트)</sub>
> **요약:** "언리얼 엔진을 사용한 싱글 인도어 호러게임"

| Preview & Info |
| :---: |
| <img src="./images/Horror.gif" width="600"> |
| <br>**개발 기간:** `2025.03 ~ 2025.09`<br><br> **인원:** `2명` ( 1 Designer, **`1 Programmer`** )<br><br> **사용 기술:** `UE5`, `C++`<br><br> **Repo:** [링크](https://github.com/1frbottom/UE5_Horror)<br><br> **Youtube:** [링크](https://youtu.be/4RwZF5kehHY)<br><br> |

#### 핵심 기여
1. 인터페이스 기반 상호작용 시스템<br><br>
    - 플레이어는 인터페이스로만 실행 요청해 문·서랍·아이템 BP와 결합도를 낮춤.<br><br>
    - 근접 감지(Overlap) → 시선 판정(Line Trace) 2단계로 상호작용 대상을 선정, 근접한 대상이 있을 때만 트레이스 수행.<br><br>
2. `AIPerception`, `Behavior Tree` 기반 고스트 AI<br><br>
    - 시각·청각 감지를 `Blackboard`에 갱신해 추적 → 소리 확인 → 순찰로 전환.<br><br>
    - 공격 `BTTask`를 애니메이션 종료 델리게이트로 끝내 행동이 겹치지 않도록 동기화.<br><br>

#### 트러블슈팅

<ul>
<details>
<summary> 가려진 상호작용 대상 판정 실패 <em>—( click )</em></summary>

<br>

>**문제 상황:**
>
>- 서랍 안의 아이템을 조준해도 서랍 메시에 가려져 상호작용 UI가 표시되지 않음.
>
><br><br>
>
>**원인 분석:**
>
>- 시선 판정 라인 트레이스를 `ECC_Visibility` 채널로 수행해, 서랍 등 일반 메시가 트레이스를 먼저 Block함.<br><br>
>- 근접 감지-시선 판정-외형 충돌을 하나의 메시 콜리전으로 처리하고 있어, 판정 범위를 대상별로 따로 조정할 수 없었음.
>
><br><br>
>
>**해결 과정:**
>
>- 1차 (2025.07): 전용 `Interaction` 트레이스 채널과 프리셋을 추가해, 상호작용 대상만 트레이스에 반응하도록 변경.<br><br>
>- 2차 (2025.08): 컴포넌트마다 C++로 직접 하던 콜리전 설정을 `DefaultEngine.ini` 고정 프로필로 옮기고, 근접 감지(`_Box`)와 외형(`_Mesh`) 프로필을 분리.<br><br>
>- 3차 (2025.09): 시선 판정 전용 `TraceHitBox`를 두어, 메시 형태와 관계없이 판정 범위를 대상별로 조정.

</details>
</ul>

<br>
<hr>

### 4. 디지털트윈 데이터 파이프라인 <sub>(교내 프로젝트)</sub>
> **요약:** "디지털트윈을 위한 실시간 공공 교통데이터 동기화 파이프라인 및 가시화"<br><br>아래 프리뷰의 우측은 UE5 오픈소스 프로젝트인 `City Sample` 위에 해당 프로젝트 파이프라인을 얹은 모습입니다. 

| Preview & Info |
| :---: |
| <img src="./images/DigitalTwin_PipeLine.gif" width="600"> |
| <br>**개발 기간:** `2025.09 ~ 2025.12`<br><br>**인원:** `4명` ( **`2 Backend`**, 2 Frontend )<br><br> **사용 기술:** `Python`, `Kafka`, `Spark`, <br>`PostgreSQL`, `Docker`, `UE5` <br><br> **Repo:** [링크](https://github.com/1frbottom/DigitalTwin_PipeLine)<br><br> **Youtube:** [링크](https://youtu.be/kguMl6Y8WFU)<br><br> |

#### 핵심 기여
1. 프로젝트 인프라 구축<br><br>
    - `Docker Compose`로 Kafka·Spark·PostgreSQL 등 10개 서비스 구성, `healthcheck`와 `depends_on` 조건으로 토픽 생성 완료 후 Spark가 구독하도록 기동 순서 보장.<br><br>
2. 데이터 파이프라인 구현<br><br>
    - `Spark Structured Streaming`으로 중첩 JSON 도시데이터를 `from_json()`·`explode()`로 평탄화해 인구·도로·기상 등 섹션별 테이블로 분기 적재.<br><br>
3. UE5 가시화 <sub>(오픈소스)</sub><br><br>
    - 수집된 실시간 교통·인구 데이터를 오픈소스 샘플 내 차량·보행자 스폰 밀도로 연동해 가시화.<br><br>
    - 기본 AMassSpawner를 상속해 재스폰 함수를 구현, 기존 Spawner BP를 reparenting 하여 런타임 스폰 수를 변경 가능하도록 수정.<br><br>
    - VaRest 플러그인으로 API 데이터를 받아 스폰 개수를 동적으로 조절.<br><br>

#### 트러블슈팅

<ul>
<details>
<summary> 공공데이터 JSON 구조 불일치 및 파싱 오류 <em>—( click )</em></summary>

<br>

>**문제 상황:**
>
>- 공공데이터 API 응답 일부가 Spark에서 null로 파싱되어 누락되고, API 서버에서는 타입 변환 예외 발생.
>
><br><br>
>
>**원인 분석:**
>
>- Spark: 같은 섹션이라도 응답에 따라 `$.A.A`(래퍼 태그 중첩) 또는 `$.A`로 계층 경로가 달라져, 고정 경로로 `from_json()` 파싱 시 null 반환.<br><br>
>- 백엔드: 특정 필드가 누락되거나 빈 문자열로 들어올 때 정수 변환에서 예외 발생.
>
><br><br>
>
>**해결 과정:**
>
>- Spark: `get_json_object()`로 후보 경로를 각각 추출한 뒤 `coalesce()`로 존재하는 값을 우선 선택.<br><br>
>- 백엔드: 헬퍼 함수 `get_val()`을 구현해 필드 누락 시 대체 필드를 조회하고, 없으면 기본값(0)을 반환하여 방어.
</details>
</ul>

<br>
<hr>

## 📄 Other Projects
* **[C_OS_Simulator](https://github.com/1frbottom/C-OS-Simulator):** 순수 C 기반 듀얼 cpu 스케줄러, 2-level demand paging, Inode 파일시스템 시뮬레이터

* **[UN6_VR_ZombieDefense](https://github.com/1frbottom/UN6_VR_ZombieDefense):** 유니티, 메타 SDK 사용 간단 VR 디펜스 fps 게임

* **[Java_LibGDX_JumpKingLike](https://github.com/1frbottom/Java_LibGDX_JumpKingLike):** 자바 LibGDX 사용 간단 2d 점프킹류 게임

* **[Java_Clone_Game](https://github.com/1frbottom/Java_Clone_Game):** 자바 awt/swing 사용 간단 종스크롤 슈팅 모작 게임

