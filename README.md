# cq

[![cq MCP connector](https://glama.ai/mcp/connectors/io.github.playideas/cq/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.playideas/cq)

Run and track ML experiments on your lab's own GPU machines from one conversation with your AI.

cq connects Claude, Codex, ChatGPT and other MCP clients to the computers your lab already has — workstations under desks, a shared server, a NAS. Your AI checks which GPUs are free, writes training code into an experiment workspace on a worker, starts a run and reads its output. Long runs keep going after the conversation ends, and every run is recorded with who started it, the command, the code version, metrics and output.

- Website and docs: https://cq.pilab.co.kr/docs
- Remote MCP server: `https://cq-api.pilab.co.kr/mcp` (OAuth)
- Privacy policy: https://cq.pilab.co.kr/privacy

## 1. Install the worker on each GPU machine

macOS / Linux:

```bash
curl -fsSL https://github.com/playideas/cq/releases/latest/download/install.sh | bash
cq setup
```

Windows (PowerShell as administrator):

```powershell
irm https://github.com/playideas/cq/releases/latest/download/install.ps1 | iex
cq setup
```

`cq setup` logs in through the browser and installs the machine as a background worker. Binaries and install scripts are published in [Releases](https://github.com/playideas/cq/releases).

## 2. Connect your AI

Nothing needs to be installed on the computer where your AI runs.

```bash
# Claude Code
claude mcp add --transport http --scope user cq https://cq-api.pilab.co.kr/mcp

# Codex
codex mcp add cq --url https://cq-api.pilab.co.kr/mcp
```

Claude.ai / Claude Desktop / ChatGPT: add `https://cq-api.pilab.co.kr/mcp` as a custom connector. Your client opens a browser window to sign in on first use.

## What your AI can do

| Area | Tools |
|---|---|
| Labs and workers | `use_lab`, `list_workers`, `search` |
| Runs | `run`, `run_output`, `run_wait`, `run_stop`, `list_runs`, `get_run`, `start_search`, `stop_search` |
| Files on workers | `read_file`, `write_file`, `edit_file`, `grep_files`, `ingest_code` |
| Experiments and results | `create_experiment`, `get_experiment`, `update_experiment`, `find_related_experiments`, `link_experiments`, `record_result` |
| Data | `find_data`, `data_locations`, `remember_data`, `transfer_prepare`, `transfer_start`, `transfer_status`, `transfer_stop` |
| Playbooks | `guide` |

Tools that run commands or change files are marked as changing (`destructiveHint`), so your AI app can ask you before using them. Full reference: https://cq.pilab.co.kr/docs/reference/mcp

## CLI

| Command | Description |
|---|---|
| `cq setup` | Log in and install this computer as a worker |
| `cq worker status` | Worker and service status |
| `cq labs list` / `cq labs use <name>` | List or switch labs |
| `cq transfer <worker>:<path> <worker>:<path>` | Copy files directly between two of your workers |
| `cq update` | Update to the latest version |
| `cq uninstall` | Remove cq |

Full list: https://cq.pilab.co.kr/docs

## Support

contact@playidealab.com

---

## 한국어

cq는 연구실이 이미 가진 GPU 컴퓨터에서 AI와의 대화 하나로 ML 실험을 돌리고 기록합니다. 각 GPU 컴퓨터에 위 설치 명령과 `cq setup`을 실행하고, AI 앱에 원격 MCP 주소 `https://cq-api.pilab.co.kr/mcp`를 추가하면 됩니다. 문서: https://cq.pilab.co.kr/docs
