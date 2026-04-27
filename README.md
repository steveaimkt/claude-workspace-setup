# claude-workspace-setup

> Claude Code의 새 프로젝트 워크스페이스를 **`/start` 한 번**으로 세팅하는 슬래시 커맨드 에이전트.
> 폴더 5개 + 파일 4개 = 표준 사무실 구조를 6단계 안내와 함께 자동 생성합니다.

---

## 🚀 빠른 시작 (3분)

### 1. 클론

```bash
git clone https://github.com/steveaimkt/claude-workspace-setup.git
cd claude-workspace-setup
```

### 2. Claude Code 실행

```bash
claude
```

### 3. `/start` 입력

```
start
```

`/`를 누르면 자동완성 목록에 `start`가 표시됩니다. 엔터를 누르면 **6단계 시퀀스**가 순차 진행됩니다.

---

## 📋 6단계 진행 시퀀스

| Step | 내용 | 사용자 입력 |
|------|------|------------|
| **1/6** | 시작 안내 + 실습 폴더 정책 설명 | (없음) |
| **2/6** | 실습 폴더 `practice/` 생성 + 그 안에 폴더 5개 | (없음) |
| **3/6** | `practice/CLAUDE.md` — 에이전트 업무 매뉴얼 | ⭐ 4가지 질문 답변 |
| **4/6** | `practice/.gitignore` — 비밀 파일 차단 | (없음) |
| **5/6** | `practice/.env.example` — API 키 양식 | (없음) |
| **6/6** | `practice/settings.json` + 결과 보고 + 정리 안내 | (없음) |

각 단계마다 **무엇을 왜 만드는지** 먼저 안내한 뒤 실제 파일을 생성합니다.
**Step 3**에서만 사용자에게 4가지 질문(이름·역할·입출력·톤)을 던져 **프로젝트별 맞춤 CLAUDE.md**를 작성합니다.

---

## ❓ 왜 `practice/` 하위 폴더에서 작업하나요?

이 리포에는 이미 에이전트 본체(`.claude/`, `CLAUDE.md`, `README.md`)가 들어있어요.
같은 위치에 또 만들면 충돌나기 때문에, **하위에 실습 전용 폴더를 만들고 그 안에서만** 모든 작업을 진행합니다.

✓ 리포 본체와 분리 — 에이전트 정의 안전
✓ 처음부터 빈 상태에서 시작 → 모든 단계가 실제로 동작
✓ 같은 리포에서 여러 번 실습 가능 (`practice-2/`, `practice-3/` 자동 생성)
✓ 실습 끝나면 폴더 하나만 지우면 깔끔히 정리

---

## 📦 폴더 구조

### 클론 직후

```
claude-workspace-setup/
├── .claude/
│   ├── commands/start.md    ← /start 슬래시 커맨드 정의
│   └── settings.json        ← 권한 설정
├── CLAUDE.md                ← 에이전트 업무 매뉴얼
├── README.md                ← 이 문서
├── .gitignore
└── .env.example
```

### `/start` 실행 후

```
claude-workspace-setup/
├── (위 항목 모두 그대로)
└── practice/                ← ✨ 새로 생성됨
    ├── input/               ← 원본 자료 (읽기 전용)
    ├── output/              ← 작업 결과물
    ├── template/            ← 표준 양식
    ├── config/              ← 환경 설정
    ├── skills/              ← 업무 지침서
    ├── CLAUDE.md            ← 4가지 질문 답변으로 만든 맞춤 매뉴얼
    ├── .gitignore
    ├── .env.example
    └── settings.json
```

---

## 🧹 실습 종료 후 정리

```bash
# 한 번 실습한 결과물 삭제
rm -rf practice

# 여러 번 실습했다면
rm -rf practice practice-*
```

리포 본체(`.claude/`, `CLAUDE.md`, `README.md`)는 그대로 보존됩니다.

> ⚠️ 에이전트는 자동으로 `rm -rf`를 실행하지 않습니다. 데이터 손실 방지를 위해 학생이 직접 실행하도록 안내만 합니다.

---

## 🎯 만들어지는 것 — 폴더·파일 의미

| 항목 | 역할 |
|------|------|
| `input/` | 원본 자료 보관함. 에이전트가 읽기만 함 (수정·삭제 금지) |
| `output/` | 작업 결과물 저장소 |
| `template/` | 표준 양식 (이메일·보고서 템플릿 등) |
| `config/` | 환경 설정 파일 |
| `skills/` | 업무 지침서 (도메인 노하우) |
| `CLAUDE.md` | 클로드가 매번 먼저 읽는 업무 매뉴얼 — 맥락·규칙·톤·도구 |
| `.gitignore` | `.env`, `*.csv`, `secret/` 등 외부 유출 방지 |
| `.env.example` | API 키 양식 — 실제 키는 `.env`에 따로 |
| `settings.json` | MCP 서버 등록부 (지금은 빈 골격, 추후 채워나감) |

---

## 🛠️ 요구사항

- [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) 설치
- macOS / Linux / WSL (zsh·bash 셸)
- Git

---

## 📜 라이선스

MIT
