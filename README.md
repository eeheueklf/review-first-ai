# AI와 개발하면서 리뷰 실력을 키우는 규칙

Claude Code로 개발할 때 사용하는 지침과 템플릿입니다.

AI가 코드에서 문제를 발견하더라도 리뷰가 끝날 때까지는 공개하지 않습니다. 먼저 직접 PR을 리뷰한 뒤 AI가 발견한 문제를 확인하고, 내가 찾은 문제와 놓친 문제를 비교할 수 있습니다.

단, 보안 취약점이나 데이터 손실처럼 바로 대응해야 하는 문제는 예외로 즉시 알립니다.

## 사용 중인 프로젝트

- [띵타운](https://github.com/eeheueklf/ddingTown)
- [MARS](https://github.com/eeheueklf/MARS)

## 작업 순서

사람이 먼저 코드를 리뷰하고, AI가 발견한 문제는 리뷰가 끝난 뒤 공개하는 방식으로 진행합니다.

1. **(나)** 변경하려는 이유와 확인 방법을 작성합니다.
2. **(AI)** 구현 계획을 제안합니다. 승인하면 구현을 시작합니다.
3. **(AI)** 구현을 마치고 PR을 올립니다. 읽을 파일 순서와 확인하지 못한 부분도 정리합니다. 발견한 문제가 있다면 내용을 공개하지 않고 "리뷰 후 공개할 내용이 있음"이라고만 남깁니다.
4. **(나)** 코드를 읽고 리뷰를 작성합니다.
5. **(AI)** 미리 발견한 문제를 공개합니다. 내가 찾은 문제, 놓친 문제, 잘못 지적한 부분을 비교합니다.
6. **(나)** 리뷰 결과를 확인하고 머지 여부를 결정합니다.

## 파일

| 파일 | 내용 | 적용 방법 |
|---|---|---|
| `common.md` | 모든 프로젝트에서 공통으로 사용하는 규칙 8개 | `~/.claude/CLAUDE.md`에 추가 |
| `claude-project.md` | Claude 앱의 프로젝트에서 사용할 작업 순서 | 프로젝트 지침에 추가 |
| `template/CLAUDE.md` | 프로젝트 설명과 작업 규칙 | `< >`로 표시된 빈칸 작성 |
| `template/.claude/rules/pr.md` | PR 본문 형식과 리뷰 대응 규칙 | 필요한 부분만 수정 |
| `template/.claude/rules/ui.md` | 화면 작업 시 `DESIGN.md`를 참고하도록 하는 규칙 | `DESIGN.md`가 있는 프로젝트에서 사용 |
| `template/.claude/skills/verify/` | 코드 변경 후 검증 절차 | 명령어와 경로 작성 |
| `template/.claude/hooks/`, `settings.json` | 답변을 마칠 때 변경된 파일 표시 (Node.js 필요) | 그대로 사용 |
| `template/docs/design/README.md` | 설계 문서 템플릿 | 그대로 사용 |
| `examples/ddingTown/` | [띵타운](https://github.com/eeheueklf/ddingTown)에서 사용하는 규칙 원문 (2026-12-26 기준) | 참고용 |

## 적용하기

파일을 복사하기 전에 적용할 프로젝트에서 AI에게 다음 작업을 요청합니다.

```text
https://github.com/eeheueklf/review-first-ai 의 template을 이 프로젝트에 적용하려고 해. 아직 파일은 수정하지 마.

1. 저장소의 CLAUDE.md, AGENTS.md, .claude 폴더, PR 양식, 설계 문서를 찾아.
2. 기존 규칙과 template이 겹치거나 충돌하는 부분을 표로 정리해.
3. 실제 코드를 확인해서 채울 수 있는 빈칸은 채워서 보여 줘. 확인할 수 없는 항목은 비워 두고 질문해.
4. 적용할 파일과 제외할 파일을 제안한 뒤 작업을 멈춰.
```

검토한 내용을 확인하고 승인하면 지침만 변경하는 PR을 따로 올립니다.

이미 `.claude/settings.json`이 있다면 덮어쓰지 않고 필요한 훅 설정만 합칩니다.

**적용 전에 확인할 것**

- `.gitignore`에서 `.claude/`를 무시하고 있는지 확인합니다. 규칙 파일을 커밋하려면 다음과 같이 예외를 추가해야 합니다.

  ```gitignore
  .claude/*
  !.claude/rules/
  !.claude/skills/
  ```

  훅도 사용한다면 `!.claude/hooks/`, `!.claude/settings.json`도 추가합니다.

- `.github/pull_request_template.md`가 이미 있다면 `pr.md`와 양식이 중복되지 않도록 하나로 정리합니다.
- 개발용 실행 명령이 실제 데이터를 변경하는지 확인합니다. 데이터를 변경하는 명령은 AI가 임의로 실행하지 않도록 제한합니다.
- 클라우드 환경의 Claude는 로컬 컴퓨터의 `~/.claude/CLAUDE.md`를 읽을 수 없습니다. 이 경우 `claude-project.md`도 프로젝트 지침에 추가해야 합니다.

리뷰 연습이 목적이 아니라면 `CLAUDE.md`의 리뷰 전·후 구분을 없애고, 발견한 문제를 한 번에 보고하도록 설정하는 편이 간단합니다.

이렇게 구성한 예시는 [MARS](https://github.com/eeheueklf/MARS)의 `CLAUDE.md`에서 확인할 수 있습니다.

## 라이선스

MIT
