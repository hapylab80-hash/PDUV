# PDUV 설치와 첫 사용

제작 **hapy** · [한국어 첫 업무](README.ko.md) · [English](SETUP.md) · [스킬 파일](pduv/SKILL.md) · [Claude 업로드용 ZIP](pduv-skill.zip)

**헷갈리면 설치를 건너뛰세요.** [첫 업무](README.ko.md)의 ‘설치 없이’ 문장은 지금 대화에서 바로 쓸 수 있습니다. 반복해서 쓰려면 다음 중 내 환경 **한 곳**부터 고릅니다. 설치해도 대화 간 연결, 자동 전송, 새 세션 생성 권한은 생기지 않습니다.

- 일반 채팅 → [ChatGPT](#chatgpt) · [Claude](#claude-chat)
- 내 컴퓨터의 프로젝트 → [Codex 데스크톱](#desktop) · [Claude Code·Codex CLI](#local) · [자동 복사](#copy)
- 다른 앱에서 작업 → [Paseo·Orca·Herdr](#hosts)
- [문제 해결과 제거](#remove)

<a id="chatgpt"></a>
## 일반 ChatGPT 웹·데스크톱

1. [스킬 원문](pduv/SKILL.md)을 일반 텍스트로 엽니다. 웹에서 보고 있다면 Raw 또는 원본 보기로 열어 첫 `---`부터 마지막 줄까지 복사합니다.
2. 새 대화에 붙인 뒤 **같은 메시지 맨 아래**에 “PDUV로 착수 전 이해도를 검증해 줘. 금요일 오전 9시 행사 전까지 안내서 200부가 필요해. 가 인쇄소는 8만 원에 목요일 발송, 나 인쇄소는 10만 원에 금요일 오전 8시 도착 보장. 한 곳을 추천해 줘. 주문·연락 금지.”를 붙입니다. 설치 없이 대화 안에서 적용합니다.
3. 기다리는 답을 받으면 [첫 업무의 교정·OK·종료 예](README.ko.md)로 이어 가세요. 목록에 스킬이 보이는 계정에서는 `@`로 선택할 수도 있습니다. 계정과 조직에 따라 Plugins → Skills → Add에서 설치 옵션이 보입니다. 이 묶음의 ZIP을 모든 ChatGPT에서 지원한다고 가정하지 마세요.

[공식 ChatGPT 스킬 안내](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [호출과 로컬 경로](https://developers.openai.com/codex/skills/)

<a id="claude-chat"></a>
## Claude 일반 웹·앱

1. [pduv-skill.zip](pduv-skill.zip)을 **압축 상태로** 준비합니다. ZIP 맨 위에 `pduv` 폴더 하나와 그 안의 `SKILL.md`와 `LICENSE`가 있어야 합니다. 전체 검토판이나 저장소 ZIP은 여기에 쓰지 않습니다. 다운로드가 자동으로 풀렸다면 `pduv` 폴더 자체를 압축하세요.
2. [Plugins](https://claude.ai/plugins) → Add → Upload plugin에서 올립니다. 이전 화면에서는 Customize → Skills → + → Create skill → Upload a skill입니다. 내 목록에서 사용 설정 후 새 대화를 엽니다.
3. “PDUV로 착수 전 이해도를 검증해 줘. [업무]”라고 보냅니다. 일반 채팅에서 `/pduv`가 필수는 아닙니다. 메뉴가 없으면 앱 대신 웹에서 확인하거나 원문을 붙여 쓰세요.

Claude는 스킬 사용에 코드 실행·파일 생성 설정과 조직의 허용을 요구할 수 있습니다. 권한이 제한된 경우 기존 설정을 유지하고 원문 방식으로 쓰세요. Claude Code의 로컬 설치와 일반 Claude 계정의 업로드는 서로 다른 경로입니다.

[공식 업로드·사용·삭제](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [ZIP 구조](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)

<a id="desktop"></a>
## Codex 데스크톱 또는 ChatGPT 앱의 Codex

코딩용 Codex에서 **로컬 프로젝트**를 열었다면 아래 Codex 경로에 복사합니다. 같은 컴퓨터·사용자이고 같은 스킬 경로를 읽으면 CLI에 이미 둔 한 사본으로 충분합니다. 앱의 Skills 목록이나 입력창 선택기에 `pduv`가 보이는지 확인하세요. 보이면 선택하고 “착수 전 이해도를 검증해 줘. [업무]”라고 적습니다. 목록이 다르거나 원격·클라우드에서 실행되면 로컬 설치가 전달됐다고 보지 마세요. 원문을 붙이는 방법으로 바로 진행할 수 있습니다.

[공식 데스크톱과 Codex 구분](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) · [공식 스킬 위치와 선택](https://developers.openai.com/codex/skills/)

<a id="local"></a>
## Claude Code CLI · Codex CLI

CLI는 설치와 로그인을 마친 상태에서 시작합니다. **여러 프로젝트에서 혼자 쓰면 사용자 범위**, 해당 프로젝트에서만 쓰면 프로젝트 범위를 택합니다. 프로젝트에 복사한 파일은 소스 관리로 공유될 수 있습니다. 두 범위에 중복 설치하지 마세요.

| 도구 | Mac 사용자 | Windows 사용자 | 프로젝트 기준 폴더 |
|---|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `%USERPROFILE%\.claude\skills\` | `.claude/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `%USERPROFILE%\.agents\skills\` | `.agents/skills/` |

**마우스로 설치** — ZIP을 푼 뒤 `pduv` 폴더를 통째로 표의 폴더 안에 복사합니다. Mac은 Finder에서 ⇧⌘G, Windows는 파일 탐색기 주소창에 사용자 경로를 넣으세요. 없는 폴더만 새로 만듭니다. 사용자 경로를 만들기 어렵다면 [자동 복사](#copy)로 건너뛰세요. 프로젝트 범위는 내가 작업할 저장소 맨 위에 표의 경로를 만듭니다. Mac에서 점으로 시작하는 폴더는 ⇧⌘. 으로 표시합니다. **이미 pduv가 있으면 교체·병합하지 말고 중지**하세요. 끝이 `skills/pduv/SKILL.md`이면 맞습니다.

**첫 호출** — 프로젝트에서 새 대화를 여세요. 아래를 터미널의 셸 명령으로 실행하지 말고 **이미 실행 중인 AI의 입력창**에 보냅니다.

- Claude Code — `/pduv 착수 전 이해도를 검증해 줘. 금요일 오전 9시 행사 전까지 안내서 200부가 필요해. 가 인쇄소는 8만 원에 목요일 발송, 나 인쇄소는 10만 원에 금요일 오전 8시 도착 보장. 한 곳을 추천해 줘. 주문·연락 금지.`
- Codex CLI — `$pduv 착수 전 이해도를 검증해 줘. 금요일 오전 9시 행사 전까지 안내서 200부가 필요해. 가 인쇄소는 8만 원에 목요일 발송, 나 인쇄소는 10만 원에 금요일 오전 8시 도착 보장. 한 곳을 추천해 줘. 주문·연락 금지.` (`/skills` 목록에서도 선택 가능)

Windows에서 WSL의 CLI를 사용하면 Linux 사용자 홈이 기준입니다. 원격 서버, 컨테이너, 다른 PC도 **실제로 실행되는 환경**에서 설치하거나 해당 프로젝트 사본에 둡니다. Windows 사용자 경로가 자동으로 공유된다고 가정하지 마세요. [Claude Code의 Windows 선택](https://code.claude.com/docs/en/setup) · [Codex Windows](https://developers.openai.com/codex/windows/)

<a id="copy"></a>
## 선택 사항 · 사용자 폴더로 한 번에 복사

마우스로 복사했으면 생략합니다. 압축을 푼 뒤 **pduv 폴더가 보이는 상위 폴더**에서 터미널을 열고 아래 한 블록만 붙입니다. Mac은 Finder에서 해당 폴더를 우클릭해 폴더에서 새 터미널 열기, Windows는 폴더에서 우클릭해 터미널 열기 → PowerShell을 사용합니다. **Claude Code는 1, Codex는 2**입니다. 기존 `pduv` 폴더가 있으면 멈춥니다. 설정 파일, 권한, 원격 환경을 바꾸지 않습니다.

**Mac · 터미널**

```sh
(
  set -eu
  printf '1 = Claude Code, 2 = Codex > '
  read -r choice
  case "$choice" in
    1) base="$HOME/.claude/skills" ;;
    2) base="$HOME/.agents/skills" ;;
    *) echo 'Stopped'; exit 1 ;;
  esac
  test -f pduv/SKILL.md && test -f pduv/LICENSE || { echo 'Open the extracted kit folder first'; exit 1; }
  mkdir -p "$base"
  mkdir "$base/pduv" || { echo 'Stopped. Check the existing folder or permissions.'; exit 1; }
  cp pduv/SKILL.md pduv/LICENSE "$base/pduv/"
  printf 'Installed: %s\n' "$base/pduv/SKILL.md"
)
```

**Windows · PowerShell** (실기 미검증, 수동 복사 가능)

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $choice = Read-Host '1 = Claude Code, 2 = Codex'
  if ($choice -eq '1') { $base = Join-Path $HOME '.claude\skills' }
  elseif ($choice -eq '2') { $base = Join-Path $HOME '.agents\skills' }
  else { throw 'Stopped' }
  $src = Get-Item -LiteralPath '.\pduv\SKILL.md'
  $licenseFile = Get-Item -LiteralPath '.\pduv\LICENSE'
  $dir = Join-Path $base 'pduv'
  if (Test-Path -LiteralPath $dir) { throw 'Stopped. Folder already exists.' }
  [void][IO.Directory]::CreateDirectory($base)
  [void](New-Item -ItemType Directory -Path $dir)
  [IO.File]::Copy($src.FullName, (Join-Path $dir 'SKILL.md'), $false)
  [IO.File]::Copy($licenseFile.FullName, (Join-Path $dir 'LICENSE'), $false)
  Write-Output "Installed: $dir\SKILL.md"
}
```

<a id="hosts"></a>
## Paseo · Orca · Herdr

별도 래퍼용 설치 프로그램은 없습니다. 각 앱이 어느 컴퓨터의 어떤 도구로 일하는지 먼저 봅니다. 같은 실행 사용자·경로와 작업 사본을 쓸 때만 기존 설치를 공유할 수 있습니다. 아래는 공식 문서에 기반한 **사용 제안**입니다. 각 앱에서의 PDUV 호출·자동 전달은 실기 미검증입니다.

| 앱 | 설치와 첫 사용 |
|---|---|
| [Paseo](https://paseo.sh/docs/providers) | [실행 호스트](https://paseo.sh/docs/supported-providers)에서 제공자가 Claude Code인지 Codex인지 확인하고 그쪽에 설치합니다. 휴대폰에서 접속해도 작업이 Mac에서 실행되면 Mac에 둡니다. 허용된 대화에서 “PDUV로 착수 전 이해도를 검증해 줘. [업무]”로 시작합니다. 사용자가 세션을 지정하는 환경에서는 그 대화만 사용합니다. |
| Orca [Claude Code](https://api.onorca.dev/docs/agents/claude-code) · [Codex](https://api.onorca.dev/docs/agents/codex) | 작업 탭의 터미널에서 제공자를 확인합니다. 해당 작업 사본 또는 실제 사용자 홈에 설치하고 같은 터미널 도구의 호출어를 씁니다. 계정 전환, 별도 작업 사본, SSH·WSL에서는 경로를 다시 확인합니다. 일반 채팅 탭은 원문 방식으로 시작합니다. |
| [Herdr](https://herdr.dev/tui/docs/quick-start/) · [도구 연결](https://herdr.dev/tui/docs/integrations/) | 실제 분할 창에서 실행 중인 Claude Code나 Codex에 설치합니다. 그 창에서 `/pduv` 또는 `$pduv`와 업무를 입력합니다. 원격 창이면 원격 쪽 설치를 확인합니다. |

앱에 생성이나 전달 도구가 보이지 않으면 [수동 전달 예시](README.ko.md#team)를 씁니다. PDUV 설치로 앱의 세션 권한이 바뀌지 않습니다.

<a id="remove"></a>
## 문제 해결과 제거

- **목록에 없음** — 실행 위치와 `skills/pduv/SKILL.md`를 확인합니다. `pduv/pduv`처럼 한 겹 더 들어갔는지 보세요. 앱을 다시 열어 새 대화에서 한 번 확인하고, 계속 안 되면 원문 방식으로 진행하세요.
- **한 번 설치했는데 두 번 보임** — 사용자·프로젝트 중 직접 추가한 중복 사본만 뺍니다. 원래 있던 파일은 보존합니다.
- **제거** — 로컬에서는 직접 추가한 `pduv` 폴더만 스킬 경로 밖으로 옮기세요. 일반 앱은 내 스킬 목록에서 개인 사본을 끄거나 삭제합니다. 조직 공유본은 건드리지 않습니다. 원문 붙여넣기는 새 대화로 끝납니다.
- **확인 수준** — 이 검토판은 폴더·ZIP 구성과 Mac 사용자 복사 절차를 임시 공간에서 확인했습니다. 공식 링크는 각 도구의 사용법 근거입니다. 각 앱에서 실제 설치·로그인·모델 호출·세션 연결까지 시험한 것은 아닙니다.
