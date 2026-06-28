# 토론 (Discussion) Skill for Claude Code

Claude Code용 **토론 모드** 스킬입니다. 평소엔 Claude가 혼자 분석해 결론을 내지만,
이 스킬을 켜면 주제에 맞는 **역할별 서브에이전트들**을 띄워 여러 라운드로 서로 반박시키고,
**사용자도 토론자 한 명으로 참여**하며, 끝나면 합의·쟁점·결론을 마크다운으로 정리해 저장합니다.

## 특징

- 주제에 맞는 캐스트(4~6명, 기본 5명)를 자동 제안 → 승인 후 토론 시작
- 매 라운드 역할 에이전트를 **병렬 dispatch**, 전체 토론 기록을 누적 전달
- 사용자가 아무 때나 끼어들기 / 계속 / 캐스트 변경 가능
- 약 3라운드 또는 수렴 시 종료 여부 확인 (무한 루프 방지)
- 토큰 통제: 실제 서브에이전트는 **토론 모드 안에서만** 호출
- `토론 끝` 시 `docs/discussions/YYYY-MM-DD-<주제>-토론.md` 로 결과 저장

## 사용법

토론하고 싶은 주제와 함께 트리거를 입력하세요.

- **시작**: `토론하자` · `토론해줘` · `토론 시작` · `토론 모드` · `--토론` · "let's discuss / debate this"
- **종료**: `토론 끝` · `토론 종료` · `토론 그만`

예) `신규 기능으로 댓글 알림 넣을지 토론하자`

## 설치

`~/.claude/skills/` 아래에 `discussion` 폴더가 오도록 넣으면 됩니다.

```bash
git clone https://github.com/yugangee/claude-discussion-skill.git
mkdir -p ~/.claude/skills
cp -r claude-discussion-skill/discussion ~/.claude/skills/
```

설치 후 Claude Code를 새로 시작하면 자동으로 인식됩니다.

## 라이선스

MIT
