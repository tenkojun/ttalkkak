# 딸깍

폰으로 롤 매칭 돌리고, 수락하고, 챔피언 고르는 프로그램. PC방에서 자리 비울 때 쓰려고 만듦.

> 개발 중 (v0.1.6). 안 되는 거 있으면 이슈로.

## 설치

[Releases](https://github.com/tenkojun/ttalkkak/releases/latest) → `ttalkkak-setup.exe` 실행. 관리자 권한 필요 없음.

"Windows의 PC 보호" 뜨면 `추가 정보` → `실행`.

## 사용

1. 롤 켜고 로그인
2. 딸깍 실행 → 비밀번호
3. 폰으로 QR 찍기 (또는 PIN 6자리)

한 번 연결한 폰은 다음부터 알아서 붙음. `이 PC 기억하기` 체크하면 비밀번호도 안 물어봄 — 집 PC에서만.

폰은 홈 화면에 추가해 두는 게 편함.

버그 나면 PC 창 왼쪽 위 `기록 폴더` 에 있는 .jsonl 파일 보내 주세요 (폰에서 뜬 오류도 들어 있음).

## 되는 것

- 모드 선택 (협곡 / 칼바람 / 특별 / TFT), 포지션, 신속 대전 미리 고르기
- 매칭 시작 · 취소 · 수락
- 밴픽, 칼바람 카드 · 벤치, 챔피언 / 포지션 / 픽 순서 교환
- 룬

## 개발

```
npm i
npm test           # mock-lcu 로 테스트
npm run mock       # 가짜 롤
npm run agent:mock
npm run setup      # dist/ttalkkak-setup.exe (Inno Setup 6)
```

`agent/` PC 쪽 · `web/` 폰 화면 · `relay/` Cloudflare 중계 · `mock-lcu/` 가짜 롤

롤 클라이언트 로컬 API(LCU)만 씀. 인게임은 안 건드림.
Riot Games 와 관계없는 개인 프로젝트.

## License

MIT
