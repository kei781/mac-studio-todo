# Claude Code + Ollama 연동 설정

## 개요
Mac Studio 도착 후, Claude Code CLI가 Ollama 로컬 LLM을 사용하도록 전환한다.
현재 정액제 Claude 구독 대신 로컬 추론으로 비용 제거.

## 1. Claude Code → Ollama 연결

```bash
# 환경변수 설정 (Node A의 ~/.zshrc 또는 hermes config)
export ANTHROPIC_BASE_URL=http://10.0.0.2:11434
export ANTHROPIC_AUTH_TOKEN=ollama
export ANTHROPIC_API_KEY=""
```

또는 원커맨드:
```bash
ollama launch claude --model qwen3.5
```

참고: https://docs.ollama.com/integrations/claude-code

## 2. 컨텍스트 윈도우 요구사항

Claude Code는 최소 64k 토큰 컨텍스트 필요. Ollama 모델 설정에서 조정:
```bash
# Modelfile 또는 실행 시 지정
ollama run qwen3.5 --num-ctx 65536
```

## 3. SOUL.md 업데이트

현재 SOUL.md (`~/.hermes/SOUL.md`):
```
코드 수정/디버깅/리팩토링/테스트/git 커밋 등 모든 개발 작업은
직접 하지 말고 Claude Code CLI로 위임
```

아래 내용 추가:
```markdown
## 코드 작업 전 필수 절차 (로컬 LLM)
1. mcp_agent_model_model_health("code") 로 모델 상태 확인
2. loaded: false면 mcp_agent_model_model_start("code") 실행
3. loaded: true 확인 후 claude-code 사용
4. claude-code 에러 발생 시 1번부터 재시도
```

## 4. hermes config.yaml 수정

claude-code MCP에 Ollama 환경변수 전달:
```yaml
mcp_servers:
  claude-code:
    command: /opt/homebrew/bin/claude
    args:
    - mcp
    - serve
    env:
      ANTHROPIC_BASE_URL: "http://10.0.0.2:11434"
      ANTHROPIC_AUTH_TOKEN: "ollama"
      ANTHROPIC_API_KEY: ""
    enabled: true
```

## 5. agent-model-mcp 전환

`/Users/noh/agent/agent-model-mcp/.env` 수정:
```env
LLM_BACKEND=ollama
OLLAMA_BASE_URL=http://10.0.0.2:11434

SLOT_FAST=qwen3:8b
SLOT_DEEP=deepseek-r1:32b
SLOT_CODE=qwen-coder:32b
SLOT_LONGTEXT=qwen3:32b
```

## 6. 추천 코드 모델

| 모델 | VRAM | 비고 |
|------|------|------|
| qwen3.5 | ~18GB | 범용 + 코딩 |
| qwen-coder:32b | ~18GB | 코드 특화 |
| kimi-k2.5 | TBD | Ollama 공식 추천 |

## 7. 검증 절차

1. Node B에서 모델 pull: `ollama pull qwen3.5`
2. Node A에서 health 확인: `curl http://10.0.0.2:11434/api/tags`
3. hermes에서 테스트:
   - `model_start("code")` → `model_health("code")` → loaded: true
   - claude-code로 간단한 코딩 작업 위임
   - 5분 idle 후 자동 stop 확인 → 재시작 → claude-code 재시도
