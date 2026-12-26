# AI와 개발하면서 리뷰 실력을 키우는 규칙

Claude Code로 개발할 때 쓰는 지침과 빈칸 양식입니다.

AI가 의심되는 문제를 찾아도 바로 말하지 않습니다. 내가 먼저 PR을 리뷰하고, 리뷰를 마치면 AI가 숨긴 문제를 모두 공개합니다. 그러면 내가 잡은 것과 놓친 것을 비교할 수 있습니다. 보안 문제와 데이터 손실 위험은 숨기지 않고 바로 알립니다.

## 왜 만들었나

<!-- 직접 작성 -->

## 작업 순서

1. 내가 바꿀 이유와 확인 방법을 적는다.
2. AI가 계획을 보여 주고, 내가 승인하면 구현한다.
3. AI가 PR을 올리고 읽을 파일 순서와 확인하지 못한 것을 알린다. 의심되는 문제가 있으면 "리뷰 후 공개할 내용이 있음"이라고만 적는다.
4. 내가 코드를 읽고 리뷰를 남긴다.
5. AI가 숨긴 문제를 공개하고, 잡은 것, 놓친 것, 잘못 짚은 것을 정리한다.
6. 머지는 내가 결정한다.

## 파일

| 파일 | 내용 | 옮기는 방법 |
|---|---|---|
| `common.md` | 모든 프로젝트에 쓰는 규칙 8개 | `~/.claude/CLAUDE.md`에 넣는다 |
| `claude-project.md` | Claude 앱의 프로젝트로 개발할 때 쓰는 작업 순서 | 프로젝트 지침 칸에 붙여 넣는다 |
| `template/CLAUDE.md` | 프로젝트 설명과 작업 규칙 | `< >` 빈칸을 채운다 |
| `template/.claude/rules/pr.md` | PR 본문 형식, 리뷰에 답하는 방법 | 거의 그대로 쓴다 |
| `template/.claude/rules/ui.md` | 화면 파일을 다룰 때 `DESIGN.md`를 읽게 하는 연결 | `DESIGN.md`가 있을 때만 쓴다 |
| `template/.claude/skills/verify/` | 코드를 바꾼 뒤 확인하는 순서 | 명령어와 경로를 채운다 |
| `template/.claude/hooks/`, `settings.json` | 답을 마칠 때 바뀐 파일 표시 (Node.js 필요) | 그대로 쓴다 |
| `template/docs/design/README.md` | 설계 문서 양식 | 그대로 쓴다 |
| `examples/ddingTown/` | [띵타운](https://github.com/eeheueklf/ddingTown)에서 쓰는 규칙 원문 (2026-12-26 기준) | 참고만 한다 |

## 적용하기

파일을 직접 복사하기 전에, 적용할 프로젝트에서 AI에게 아래처럼 요청합니다.

```
https://github.com/eeheueklf/ai-guidelines 의 template을 이 프로젝트에 적용하려고 해. 아직 파일은 고치지 마.
1. 이 저장소의 CLAUDE.md, AGENTS.md, .claude 폴더, PR 양식, 설계 문서를 모두 찾아.
2. template과 겹치는 규칙, 충돌하는 규칙을 표로 보여 줘.
3. 실제 코드를 보고 채울 수 있는 빈칸을 채워서 보여 줘. 모르는 칸은 비워 두고 나에게 물어.
4. 가져올 파일과 뺄 파일을 제안하고 멈춰.
```

승인한 뒤에는 지침만 바꾸는 PR 하나로 올립니다. 이미 `.claude/settings.json`이 있으면 덮어쓰지 말고 훅 부분만 합칩니다.

**옮기기 전에 확인할 것**

- `.gitignore`가 `.claude/`를 막고 있으면 규칙 파일이 커밋되지 않습니다. `.claude/*`, `!.claude/rules/`, `!.claude/skills/`로 바꿉니다. 훅도 쓰려면 `!.claude/hooks/`, `!.claude/settings.json`을 더합니다.
- `.github/pull_request_template.md`가 있으면 `pr.md`와 양식이 둘이 됩니다. 하나만 남깁니다.
- 개발용 실행 명령이 실제 데이터를 쓰는지 봅니다. 쓴다면 AI가 실행하지 않게 적습니다.
- 클라우드에서 실행하는 Claude는 내 컴퓨터의 `~/.claude/CLAUDE.md`를 읽지 못합니다. `claude-project.md`를 함께 씁니다.

리뷰를 연습할 프로젝트가 아니라면 `CLAUDE.md`의 "리뷰 전", "리뷰 후" 구분을 빼고 한 번에 보고받는 편이 간단합니다. 그렇게 고쳐 쓴 예는 [MARS](https://github.com/eeheueklf/MARS)의 `CLAUDE.md`에 있습니다.

## 라이선스

MIT
