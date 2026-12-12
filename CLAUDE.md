# CLAUDE.md

이 파일은 Claude Code (claude.ai/code)가 이 저장소에서 작업할 때 참고하는 가이드입니다.

## 프로젝트 개요

MyDbv의 `mydbv` CLI용 AI 코딩 에이전트 플러그인입니다. MyDbv는 MySQL·MariaDB·PostgreSQL 스키마를 다이어그램으로 설계하는 macOS 앱이고(모델은 Git으로 함께 고치는 JSON 파일 하나, `.mydbv`), 이 플러그인은 Claude Code(`/mydbv`)·Codex CLI(`@mydbv`)·Antigravity CLI 스킬로 CLI 사용법을 알려 줍니다. 에이전트는 이 스킬로 모델 읽기·검사·편집, DDL, DB·DDL 파일에서 가져오기, 마이그레이션 스크립트 만들기(실행은 안 함), Git 충돌 풀기, 열린 앱 조작을 합니다.

코드 프로젝트가 **아닙니다**. 빌드·테스트할 소스가 없고, 선언적 설정 파일과 스킬 마크다운으로만 이루어집니다.

## 저장소 구조

- `.claude-plugin/plugin.json`: Claude Code 플러그인 메타데이터
- `.claude-plugin/marketplace.json`: Claude Code 마켓플레이스 등록 설정
- `.codex-plugin/plugin.json`: Codex CLI 플러그인 메타데이터
- `gemini-extension.json`: Antigravity CLI(`agy`)·Gemini CLI 공용 메타데이터
- `skills/mydbv/SKILL.md`: 세 에이전트가 함께 쓰는 스킬. **원본은 `../mydbv/skills/mydbv/SKILL.md`**이고, 이 파일은 그 사본입니다(아래 "스킬 편집").
- `README.md`: 설치·업데이트·제거 안내. 공개 안내이므로 영어로 씁니다
- `scripts/bump-version.sh`: 메타데이터 파일 4개의 `version`을 한 번에 바꿉니다. 사용법: `scripts/bump-version.sh 0.2.0`

## 개발

로컬 실행:

```bash
claude --plugin-dir ./mydbv-plugin
```

`my-dbv/mydbv-plugin` GitHub 저장소에 push하면 배포됩니다. 버전은 메타데이터 파일을 하나씩 고치지 말고 `scripts/bump-version.sh <version>`으로 올립니다.

## 스킬 편집

`skills/mydbv/SKILL.md`는 사본입니다. **원본(`../mydbv/skills/mydbv/SKILL.md`)을 먼저 고친 뒤 복사**합니다.

```bash
cp ../mydbv/skills/mydbv/SKILL.md skills/mydbv/SKILL.md
```

이 저장소에서 본문을 직접 고치지 않습니다. 다음 동기화 때 덮어써집니다. 원본은 mydbv의 CLI 테스트(`the_skills_commands_parse`)가 스킬 속 `mydbv …` 명령이 실제로 파싱되는지 검사하므로, 원본 쪽에서 고쳐야 그 검사를 거칩니다. 명령·옵션·편집 명령·종료 코드의 전체 목록은 `mydbv schema` 출력이 기준입니다. 플러그인 버전은 앱 버전과 맞춥니다.

## 관련 저장소

- `../mydbv/`: MyDbv 원본(Rust·Tauri, 비공개). 스킬 원본 `skills/mydbv/SKILL.md`, CLI `crates/mydbv-cli`(`mydbv schema`의 원본), 설계 `docs/design.md` 14.5·14.6
- `../homebrew-mydbv/`: Homebrew tap(`brew install --cask mydbv`)과 배포 파일(GitHub Releases). 스킬의 사전 요구사항인 CLI 설치가 이 cask로 됩니다
