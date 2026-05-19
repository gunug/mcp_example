# mcp_example

Claude Code에서 사용할 수 있는 최소한의 MCP (Model Context Protocol) 서버 예시입니다.

> ⚠️ **필수**: 이 예시를 실행하려면 `mcp` Python 패키지 설치가 필요합니다.
> ```powershell
> python -m pip install mcp
> ```
> (Python 3.10+ 환경 필요. 자세한 내용은 아래 [사전 준비](#사전-준비) 참고.)

## 구성

- `example.py` — FastMCP 기반 stdio 서버. `add(a, b)` 도구 1개를 노출합니다.
- `../.mcp.json` — 프로젝트 스코프 MCP 등록 파일. Claude Code가 프로젝트 루트(`<project-root>`)에서 실행될 때 자동으로 이 서버를 띄웁니다.

## 사전 준비

MCP Python SDK 설치 (Python 3.10+):

```powershell
python -m pip install mcp
```

설치 확인:

```powershell
python -m pip show mcp
```

## 등록 방법

### 방법 1) 프로젝트 스코프 `.mcp.json` (현재 적용된 방식)

`<project-root>/.mcp.json`:

```json
{
  "mcpServers": {
    "example": {
      "command": "python",
      "args": ["<project-root>/mcp_example/example.py"]
    }
  }
}
```

> Windows에서는 백슬래시 경로(`C:\\path\\to\\mcp_example\\example.py`)도 사용 가능합니다. JSON 안에서는 `\\`로 이스케이프하세요.

- 이 파일은 프로젝트 루트에 두면 Claude Code가 해당 디렉토리에서 실행될 때 자동 인식합니다.
- 팀이 공유하려면 git에 커밋할 수 있습니다 (사용자 머신마다 절대경로가 다르면 상대경로 또는 환경변수로 조정).

### 방법 2) `claude mcp add` CLI

CLI로 등록하면 사용자 스코프(`~/.claude.json`)에 저장되어 모든 프로젝트에서 사용됩니다:

```powershell
claude mcp add example python <project-root>\mcp_example\example.py
```

스코프 옵션:
- `--scope user` (기본) — 모든 프로젝트에서 사용
- `--scope project` — `.mcp.json`에 기록 (위 방법 1과 동일)
- `--scope local` — 현재 프로젝트의 로컬 설정에만 기록

### 방법 3) 사용자 설정 파일 직접 편집

사용자 설정 파일(`~/.claude.json`, Windows에서는 `%USERPROFILE%\.claude.json`)의 `mcpServers`에 위와 같은 JSON 객체를 추가합니다.

## 동작 확인

1. Claude Code를 프로젝트 루트에서 실행.
2. 프로젝트 스코프 `.mcp.json`을 처음 로드할 때 신뢰 확인 프롬프트가 뜨면 승인.
3. 세션 안에서 `/mcp` 명령 → `example` 서버가 `connected` 상태로 보이면 성공.
4. "1234와 5678을 더해줘" 같은 요청 시 Claude가 `mcp__example__add` 도구를 호출.

## 트러블슈팅

- **`mcp` 모듈을 찾을 수 없음**: `python -m pip install mcp` 재실행. 가상환경을 사용 중이면 해당 환경에서 설치되었는지 확인.
- **서버가 `failed` 상태**: `python <project-root>/mcp_example/example.py`를 직접 실행해 stderr 메시지 확인.
- **도구가 호출되지 않음**: `/mcp` 출력에서 도구가 노출되는지 확인. 노출되어 있는데 Claude가 안 부르면, 프롬프트에서 명시적으로 "example MCP의 add 도구로" 지정.

## 참고

- MCP 공식 문서: https://modelcontextprotocol.io/
- Python SDK: https://github.com/modelcontextprotocol/python-sdk
