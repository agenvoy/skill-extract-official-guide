최종 업데이트: 2026-12-07

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.<br>
> 이 skill의 구현은 모두 agent에 의해 생성되었으며, 개발자는 input / output만 조정했습니다.

***

<p align="center">
<strong>DISTILL VENDOR PROMPTING GUIDES INTO PER-TURN MODEL STEERS!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-extract-official-guide?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong>
</p>

***

> 벤더 공식 프롬프트 가이드 원문 아카이브, 통합 시스템 프롬프트 추출 규칙, 계층형 턴별 주입을 갖춘 에이전트 스킬

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `git clone https://github.com/agenvoy/skill-extract-official-guide ~/.claude/skills/extract-official-guide` · [문서](./doc.ko.md)

- **원문 소스 아카이브** — Anthropic, OpenAI, Google의 전체 markdown 가이드를 수집 날짜와 출처 URL과 함께 가져오며, 실패 시 기억으로 채우지 않고 실패를 보고합니다.
- **벤더 간 통합 추출 규칙** — 모든 벤더와 모델이 단일 제외 목록, 삭제 사유 표, 줄/섹션 예산을 공유하며 벤더별 예외를 두지 않습니다.
- **베이스 분리를 적용한 계층형 주입** — 구조, 벤더, 모델 레이어가 턴마다 쌓여 동일 이름 섹션을 병합하고, 미등록 오픈 모델에는 전용 agentic 기준선을 적용하여 프론티어 모델이 중복 제어되지 않도록 합니다.
- **추적 가능한 삭제** — 제거된 모든 규칙은 중복되거나 충돌하는 원문 텍스트를 인용해야 하며, 아카이브나 출력 덮어쓰기 시마다 diff 확인과 명시적 승인이 필요합니다.
- **고정 제목 어휘** — 순서가 지정된 14개 카테고리를 통해 파일 간 중복 검사를 수동 비교에서 한 줄의 grep으로 전환합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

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

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)에 따라 라이선스가 부여됩니다.

## Author

Just [open an issue](https://github.com/agenvoy/skill-extract-official-guide/issues/new) to share an idea.

<a href="https://github.com/agenvoy/skill-extract-official-guide/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=agenvoy/skill-extract-official-guide&cache_bust=2026-12-07" alt="skill-extract-official-guide contributors" />
</a>

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
