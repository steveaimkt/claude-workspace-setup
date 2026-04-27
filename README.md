# 워크스페이스 세팅하기 — 패캠 촬영용

> 클립 2 「워크스페이스 세팅」 실습 시연용 폴더입니다.
> 안티그래비티에서 이 폴더를 열고 `claude` 진입 → `/start`를 실행하면 단계별 안내와 함께 워크스페이스가 자동 세팅됩니다.

---

## 시연 순서

### 1. 안티그래비티에서 이 폴더 열기

```
File > Open Folder > /Users/stevehan/Desktop/패캠 촬영용/워크스페이스 세팅하기/
```

좌측 파일 탐색기에 `.claude/commands/start.md` 경로가 보이면 정상입니다.

### 2. 클로드 코드 진입

터미널에서:

```bash
claude
```

### 3. 슬래시 커맨드 자동완성 확인

`/`를 입력하면 자동완성 목록에 `start`가 표시됩니다.

### 4. /start 실행

```
/start
```

엔터를 누르면 6단계가 순차적으로 진행됩니다:

| Step | 내용 | 안내 메시지 |
|------|------|------------|
| 1/6 | 시작 안내 | 오늘 만들 9개 항목 소개 |
| 2/6 | 폴더 5개 | input, output, template, config, skills |
| 3/6 | CLAUDE.md | 4가지 항목(맥락·규칙·톤·도구) 매뉴얼 |
| 4/6 | .gitignore | 비밀 파일 차단 목록 |
| 5/6 | .env.example | API 키 4종 양식 |
| 6/6 | settings.json + 결과 보고 | MCP 케이블 꽂는 자리 |

각 단계마다 **무엇을 만드는지 화면에 안내한 후** 실제 파일을 생성합니다. 학생이 화면을 보면서 자연스럽게 따라올 수 있는 흐름입니다.

---

## 폴더 구조

```
워크스페이스 세팅하기/
├── README.md           ← 이 문서
└── .claude/
    └── commands/
        └── start.md    ← 슬래시 커맨드 정의 (단계별 안내 + 실행)
```

`/start` 실행 후 추가 생성되는 항목 (촬영 시 학생이 보게 될 결과):

```
워크스페이스 세팅하기/
├── README.md
├── CLAUDE.md           ← 새로 생성
├── .gitignore          ← 새로 생성
├── .env.example        ← 새로 생성
├── settings.json       ← 새로 생성
├── input/              ← 새로 생성
├── output/             ← 새로 생성
├── template/           ← 새로 생성
├── config/             ← 새로 생성
├── skills/             ← 새로 생성
└── .claude/
    └── commands/
        └── start.md
```

---

## 촬영 전 점검

- [ ] 안티그래비티 워밍업 (첫 실행 환영창 안 뜨도록)
- [ ] 터미널 폰트 18pt 이상
- [ ] 알림·다른 앱 모두 종료
- [ ] 매번 촬영 전 **생성된 9개 항목 삭제** (input~skills 폴더 + CLAUDE.md, .gitignore, .env.example, settings.json) — `.claude/commands/start.md`만 남기고 모두 제거

### 초기화 명령어 (재촬영용)

```bash
cd "/Users/stevehan/Desktop/패캠 촬영용/워크스페이스 세팅하기"
rm -rf input output template config skills
rm -f CLAUDE.md .gitignore .env.example settings.json
```

---

## 클립 2와의 매핑

| 클립 2 DEMO 단계 | 이 폴더에서 시연 |
|----------------|----------------|
| D1. 스킬 패키지 소개 | `.claude/commands/start.md` 파일 보여주기 |
| D2. 스킬 설치 | (이미 설치되어 있음) — `/start` 자동완성 확인 |
| D3. 슬래시 커맨드 실행 | `/start` 입력 → 6단계 진행 |
| D4. 생성 파일 투어 | 생성된 4개 파일 차례로 열기 |
| D5. 안전장치 시연 | 위험 명령 → [Deny] |
| D6. 비즈니스 변형 | "input/ 안에 카테고리 폴더 만들어줘" |
| D7. 사무실 완성 + 마무리 | 풀 트리 + 5가지 회상 + 다음 클립 예고 |
