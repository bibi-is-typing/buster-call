# Buster Call

> 모든 스킬 총동원. 모든 단계 통과. 모든 리뷰 필수.

요구사항 수집부터 배포까지, 15단계 개발 파이프라인을 하나의 커맨드로 실행하는 Claude Code 스킬.
매 리뷰 게이트는 3라운드 이상 필수. 생략 불가.

## 구조

여러 Claude Code 스킬을 하나의 파이프라인으로 체이닝한다.

```
CLARIFY → QA → DECOMPOSE → REVIEW → ARCHITECT → REVIEW → PLAN → REVIEW
    → IMPLEMENT → REVIEW → SIMPLIFY → SECURE → REVIEW → INTEGRATE → SHIP
```

### 15단계

| # | 단계 | 도구 | 유형 |
|---|------|------|------|
| 1 | CLARIFY | `ooo interview/seed/evolve` | 작업 |
| 2 | CLARIFY QA | `ooo evaluate/qa` | 리뷰 (3+ 라운드) |
| 3 | DECOMPOSE | `/deep-project` | 작업 |
| 4 | DECOMPOSE REVIEW | reviewer agent | 리뷰 (3+ 라운드) |
| 5 | ARCHITECT | `/feature-dev` | 작업 |
| 6 | ARCHITECT REVIEW | reviewer agent | 리뷰 (3+ 라운드) |
| 7 | PLAN | `/deep-plan` | 작업 |
| 8 | PLAN REVIEW | reviewer agent | 리뷰 (3+ 라운드) |
| 9 | IMPLEMENT | `/deep-implement` | 작업 |
| 10 | IMPL REVIEW | reviewer agent | 리뷰 (3+ 라운드) |
| 11 | SIMPLIFY | `/simplify` | 리뷰 (3+ 라운드) |
| 12 | SECURE | `/security-sweep` | 작업 |
| 13 | SECURE REVIEW | auditor agent | 리뷰 (3+ 라운드) |
| 14 | INTEGRATION REVIEW | reviewer agent | 리뷰 (3+ 라운드) |
| 15 | SHIP | `/shipyard` | 작업 |

5~13단계는 **컴포넌트별로 반복**된다. 다중 컴포넌트 프로젝트는 각 컴포넌트마다 전체 사이클을 돈다.

## 설치

```bash
git clone https://github.com/hanbi-kwon/buster-call.git ~/.claude/skills/buster-call
```

또는 `SKILL.md`를 `~/.claude/skills/buster-call/`에 직접 복사한다.

## 사용법

```
/buster-call              # 1단계부터 시작
/buster-call 5            # 5단계(ARCHITECT)부터 시작
/buster-call secure       # 12단계(SECURE)로 이동
```

## 필수 스킬

Buster Call은 다른 스킬을 오케스트레이션한다. 아래 스킬이 설치되어 있어야 한다.

| 스킬 | 역할 | 필수 여부 |
|------|------|-----------|
| [Ouroboros](https://github.com/piercelamb/ouroboros) | 소크라테스식 인터뷰, 스펙 진화 | 필수 |
| deep-project | 프로젝트 분해 | 필수 |
| feature-dev | 아키텍처 분석 | 필수 |
| deep-plan | 구현 계획 수립 | 필수 |
| deep-implement | TDD 구현 | 필수 |
| simplify | 코드 정리 | 권장 |
| security-sweep | 보안 스캔 | 권장 |
| shipyard | 배포 파이프라인 | 권장 |

## 왜 만들었나

AI 코딩의 실패 원인은 코드 생성이 아니라 입력이다. 요구사항이 모호하고, 설계가 즉흥적이고, 리뷰를 건너뛰면 결과물은 쓸 수 없다.

Buster Call은 이 문제를 구조로 해결한다.

- **만들기 전에 묻는다.** 소크라테스식 인터뷰로 요구사항의 모호함을 0.2 이하로 낮춘다.
- **만든 후에 검증한다.** 모든 작업 단계 뒤에 3라운드 필수 리뷰가 따른다.
- **건너뛰지 않는다.** 각 단계의 산출물이 다음 단계의 입력이 된다. 빠지면 파이프라인이 멈춘다.

이름의 유래처럼, 한번 발동하면 끝까지 간다.

## License

MIT
