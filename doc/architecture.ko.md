# extract-official-guide - 아키텍처

최종 업데이트: 2026-12-07

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    V[벤더 사이트<br>Anthropic / OpenAI / Google] --> A[Phase A: 다운로드]
    A --> O[(offical_guide/ 아카이브)]
    O --> B[Phase B: base 추출]
    B --> BF["_base / _base_unlisted / _vendor_*"]
    O --> C[Phase C: 모델 파일 추출]
    BF -->|중복 제거 참조| C
    C --> MF["&lt;key&gt;.md"]
    BF --> D[Phase D: 검증 및 보고]
    MF --> D
    D --> I[officialGuideSection 계층형 주입]
```

## Module: Phase A 다운로드

키를 공식 URL로 해석하고 전체 markdown을 가져와 기존 아카이브와 대조합니다.

```mermaid
graph TB
    subgraph PhaseA[Phase A: 다운로드]
        R[A1 해석<br>key → URL] --> F[A2 전문 가져오기]
        F --> Q{아카이브가 존재하는가?}
        Q -->|아니오| W[아카이브 기록<br>첫 줄: 수집 날짜 및 URL]
        Q -->|예| DF[A3 diff]
        DF -->|변경 없음 또는 날짜 줄만 변경| S[쓰기 건너뛰기]
        DF -->|내용 차이 있음| ASK[변경된 섹션 요약 후 확인]
        ASK -->|승인| W
        ASK -->|거부| S
    end
    REG[소스 레지스트리] --> R
    R -->|미등록| U[사용자에게 URL 요청]
    F -->|라이브 URL 대체됨| WB[Wayback 스냅샷]
    WB --> Q
    F -->|가져오기 실패| FAIL[실패 보고<br>기존 아카이브 유지]
```

## Module: Phase B base 추출

서로 다른 소스로부터 항상 주입되는 구조 규칙, 미등록 모델 기준선, 벤더 모델 공통 레이어를 생성합니다.

```mermaid
graph TB
    subgraph PhaseB[Phase B: base 추출]
        B1[B1 구조 규칙] --> BASE["_base.md<br>Instruction conflicts / Tools"]
        B2[B2 벤더 공통 규칙] --> UNL["_base_unlisted.md<br>Acting / Long inputs / Verification / Scope"]
        B2b[B2b 벤더 개요] --> VEN["_vendor_&lt;vendor&gt;.md"]
        BASE --> B3{B3 중복 검사<br>동일 규칙이 3개 이상 모델 파일에 존재?}
        B3 -->|예| UNL
        B3 -->|아니오| B4[B4 저장<br>기존 파일 있으면 diff 후 확인]
        UNL --> B4
        VEN --> B4
    end
    LOCAL[하네스 로컬 계약] --> B1
    ARCH[(offical_guide/ 아카이브)] --> B2
    ARCH --> B2b
    PREV[이전 모델 파일] --> B3
```

## Module: Phase C 모델 파일 추출

아카이브된 각 가이드를 한 번에 하나의 키씩 모델별 안티 디폴트 교정 규칙으로 축약합니다.

```mermaid
graph TB
    subgraph PhaseC[Phase C: 모델 파일 추출]
        C1["C1 ## 섹션 목록화"] --> C2[C2 섹션 선택<br>항상 제외 목록]
        C2 --> C3[C3 항목 필터링<br>삭제 사유 표]
        C3 --> C4[C4 중복 제거<br>_base.md만 대조]
        C4 --> C5[C5 공통 레이어 교차 확인]
        C5 --> C6[C6 저장<br>기존 파일 있으면 diff 후 확인]
    end
    ARCH[(offical_guide/ 아카이브)] --> C1
    BASE["_base.md"] --> C4
    SP["system_prompt.md<br>Behavioral Constraints"] --> C5
    GUIDE["configs/prompts/guide/*.md"] --> C5
    TOOLS[도구 설명] --> C5
    C6 --> OUT["&lt;DEST&gt;/&lt;key&gt;.md"]
```

## Module: Phase D 검증

쓰기 완료 후 예산, 어휘, 순서, 중복, 빌드 및 주입 분기 검사를 실행합니다.

```mermaid
graph LR
    subgraph PhaseD[Phase D: 검증]
        V1[줄 수와 섹션 수] --> V2[제외 섹션 잔류 여부]
        V2 --> V3[빈 섹션]
        V3 --> V4[_base 중복 횟수]
        V4 --> V5[제목 어휘]
        V5 --> V6[제목 순서와 Other 개수]
        V6 --> V7[줄임표와 전각 문자]
        V7 --> V8[go build 및 grep -a embed]
        V8 --> V9[주입 분기 테스트]
    end
    V9 --> RPT[보고서]
```

## Module: 계층형 주입

`officialGuideSection()`은 레이어별로 하나의 파일을 선택하여 쌓고 동일 이름 섹션을 병합합니다.

```mermaid
graph TB
    M[모델 이름] --> N[claude 접두사<br>. 을 - 로 정규화]
    N --> K{모델 파일 일치?<br>가장 긴 키 우선}
    N --> VQ{벤더 이름 포함?}
    BASE["_base.md"] --> G[mergeGuideSections<br>각 제목은 한 번만 등장<br>base → vendor → model<br>원문 동일 중복 제거]
    K -->|예| MF["&lt;key&gt;.md"] --> G
    VQ -->|예| VF["_vendor_&lt;vendor&gt;.md"] --> G
    K -->|아니오| BOTH{둘 다 불일치?}
    VQ -->|아니오| BOTH
    BOTH -->|예| UNL["_base_unlisted.md"] --> G
    G --> P[주입 내용]
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant S as Skill
    participant W as 벤더 사이트
    participant A as offical_guide/
    participant D as DEST
    U->>S: /extract-official-guide [key...]
    S->>W: 전체 .md 가져오기
    W-->>S: markdown
    S->>A: 기존 아카이브와 diff
    A-->>S: 변경 요약
    S->>U: 아카이브 업데이트 확인
    U-->>S: 승인
    S->>A: 아카이브 기록
    S->>A: 전문 읽기
    S->>D: _base.md 및 기존 출력 읽기
    S->>U: 출력 diff 표시 후 확인
    U-->>S: 승인
    S->>D: base / vendor / 모델 파일 기록
    S->>D: 검증 실행
    S-->>U: 다운로드, 출력, 삭제 근거, 검증 보고서
```

## 상태 머신

아카이브와 출력이 공유하는 덮어쓰기 게이트.

```mermaid
stateDiagram-v2
    [*] --> 후보
    후보 --> 쓰기: 대상 없음
    후보 --> 비교: 대상 존재
    비교 --> 건너뛰기: 변경 없음 또는 날짜 줄만 변경
    비교 --> 보류: 내용 차이 있음
    보류 --> 쓰기: 사용자 승인
    보류 --> 보고만: 사용자 거부
    쓰기 --> 검증
    건너뛰기 --> [*]
    보고만 --> [*]
    검증 --> [*]
```

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
