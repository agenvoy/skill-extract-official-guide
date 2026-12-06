# extract-official-guide - 문서

최종 업데이트: 2026-12-07

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- 스킬을 로드할 수 있는 에이전트 런타임 (이 가이드에서는 `~/.claude/skills/`에 설치)
- `platform.claude.com`, `developers.openai.com`, `ai.google.dev`, `web.archive.org` 네트워크 접근
- `configs/prompts/system_prompt/official_guides/`를 포함하는 대상 저장소 (기본값은 Agenvoy, 다른 저장소는 `--to` 전달)
- Go 툴체인 (Verify 단계에서 `go build -tags fts5 ./...` 실행)
- Python 3 (Verify 단계의 제목 순서 검사)

## 설치

### 소스에서 설치

```bash
git clone https://github.com/agenvoy/skill-extract-official-guide.git ~/.claude/skills/extract-official-guide
```

### 로드 확인

```bash
ls ~/.claude/skills/extract-official-guide/SKILL.md
```

스킬을 다시 로드하면 스킬 목록에 `extract-official-guide`가 나타납니다.

## 설정

이 스킬은 환경 변수를 읽지 않으며, 명령 인수와 아래 경로가 모든 동작을 제어합니다. `{skill_dir}`은 이 스킬의 `SKILL.md`가 위치한 디렉터리입니다.

| 항목 | 경로 | 설명 |
|------|------|------|
| 소스 아카이브 | `{skill_dir}/offical_guide/<key>.md` | 벤더 원문 텍스트, 첫 줄은 `Retrieved <YYYY-MM-DD> from <url>` |
| 기본 출력 경로 | `<repo>/configs/prompts/system_prompt/official_guides/` | 없을 경우 자동 생성하지 않고 사용자에게 확인 |

## 사용법

### 기본

소스 레지스트리의 모든 키에 대해 다운로드, 베이스 추출, 모델 추출을 실행합니다:

```text
/extract-official-guide
```

### 특정 모델 지정

지정된 키만 처리합니다. 키를 전달하면 항상 주입되는 베이스 파일을 건드리지 않도록 기본적으로 Phase B를 건너뜁니다:

```text
/extract-official-guide claude-opus-5-5 gpt-5.6
```

### 다운로드만 또는 추출만 실행

```text
# 추출 없이 아카이브만 갱신
/extract-official-guide gemini --download-only

# 다운로드를 건너뛰고 로컬 아카이브에서 추출
/extract-official-guide gpt-5.4 --extract-only
```

### 고급 사용법

```text
# 다른 저장소의 출력 디렉터리에 쓰기
/extract-official-guide claude-sonnet-5 --to ~/Desktop/git/other-repo/prompts/official_guides

# _base.md와 _base_unlisted.md만 다시 추출
/extract-official-guide --base-only
```

아카이브 또는 출력 파일이 이미 존재하는 경우 스킬은 diff 요약을 출력하고 덮어쓰기 전에 확인을 요청합니다. 승인 없이는 아무것도 기록되지 않습니다.

## CLI 참조

### 명령어

| 명령어 | 구문 | 설명 |
|--------|------|------|
| `/extract-official-guide` | `/extract-official-guide [<key>...] [--to <DEST>] [--download-only] [--extract-only] [--base-only] [--skip-base]` | 공식 프롬프트 가이드를 다운로드하고 모델 가이드 파일로 추출 |

### 플래그

| 플래그 | 설명 |
|--------|------|
| `<key>...` | 지정한 키만 처리 (예: `claude-opus-5`, `gpt-5.4`, `gemini`), 생략 시 모든 키 처리 |
| `--to <DEST>` | 출력 디렉터리, 기본값은 Agenvoy 경로 |
| `--download-only` | 다운로드 후 추출 없이 종료 |
| `--extract-only` | 다운로드를 건너뛰고 로컬 아카이브에서 추출 |
| `--base-only` | Phase B만 실행하고 모델 파일은 변경하지 않음 |
| `--skip-base` | Phase B 건너뛰기, `<key>`가 지정될 때마다 기본 적용 |

### 소스 레지스트리

| 벤더 | key | 소스 |
|------|-----|------|
| Anthropic | `_vendor_claude` (개요, `claude`로 아카이브) | `platform.claude.com/.../claude-prompting-best-practices.md` |
| Anthropic | `claude-<model>` | 동일 경로의 `prompting-claude-<model>.md`, URL은 개요의 model-specific guidance 테이블에서 가져옴 |
| OpenAI | `gpt-<ver>` | `developers.openai.com/api/docs/guides/latest-model/gpt-<ver>.md` |
| OpenAI | 현재 패밀리 | `developers.openai.com/api/docs/guides/latest-model.md` |
| OpenAI | Cookbook 보충 | `openai/openai-cookbook`의 raw `gpt-<ver with dashes>_prompting_guide.ipynb` |
| Google | `gemini` | `ai.google.dev/gemini-api/docs/prompting-strategies` (HTML `<article>` 영역을 markdown으로 변환) |

새 패밀리 페이지가 이전 모델의 URL을 대체한 경우 스킬은 Wayback으로 폴백하고 아카이브 첫 줄에 스냅샷 타임스탬프를 기록합니다.

### 출력 파일

| 파일 | 예산 | 주입 조건 |
|------|------|-----------|
| `_base.md` | 25줄 / 4섹션 | 항상 (지시 충돌, 파라미터 추측 금지, 데이터 의존 순서, 상태 변경 보고) |
| `_vendor_<vendor>.md` | 35줄 / 5섹션 | 모델 이름에 벤더 이름이 포함된 경우 |
| `<key>.md` | 55줄 / 6섹션 | 모델이 일치하는 경우 (가장 긴 키 우선, 1개 파일만) |
| `_base_unlisted.md` | 25줄 / 4섹션 | 모델 파일과 벤더 파일 모두 일치하지 않는 경우 |

`mergeGuideSections()`는 레이어 간 동일 이름 섹션을 병합합니다. 각 제목은 한 번만 나타나고, 항목은 base → vendor → model 순서를 따르며, 원문이 완전히 동일한 중복 항목은 제거됩니다.

### 제목 어휘

다음 제목만 이 순서대로 사용합니다: `Acting`, `Scope`, `Instructions`, `Tools`, `Delegation`, `Grounding`, `Verification`, `Review`, `Long context`, `Long horizon`, `Progress`, `Output`, `Code`, `Other`.

### 삭제 사유

| 사유 | 기준 |
|------|------|
| `_base.md`와 중복 | 원문 또는 거의 동일한 규칙 |
| 공통 레이어와 중복 또는 충돌 | `system_prompt.md` §Behavioral Constraints 우선, 뉘앙스가 추가된 버전 유지 |
| 로컬 계약과 충돌 | 로컬 계약 우선 |
| 파일 내 자기 모순 | 더 구체적인 규칙 유지 |
| 사고 가이드 | 얼마나 깊이, 얼마나 열심히 사고할지에 관한 문장 |
| 프로세스 단계 | 단계별 SOP |
| 도구 사용법 | 해당 도구의 description으로 이동 |
| 프롬프트 작성 조언 | 모델을 제어하는 대신 개발자에게 프롬프트 작성법을 가르치는 내용 |
| 구체적 예시 | 특정 글꼴, 회사, 버전 번호 |

### 아카이브된 키

| 벤더 | key |
|------|-----|
| Anthropic | `claude`, `claude-fable-5`, `claude-fable-5-1`, `claude-opus-4-8`, `claude-haiku-5-5`, `claude-opus-5`, `claude-opus-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5` |
| OpenAI | `gpt-4.1`, `gpt-5`, `gpt-5.1`, `gpt-5.2`, `gpt-5.3`, `gpt-5.4`, `gpt-5.5`, `gpt-5.6`, `gpt-6`, `gpt-6-astra` |
| Google | `gemini` |

***

©️ 2026 [Pardn Chiu (邱敬幃)](https://www.linkedin.com/in/pardnchiu)
