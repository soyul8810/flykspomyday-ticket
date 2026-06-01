# Welcome to the 피켓팅 Show

KSPO DOME 360도 좌석배치 기반 콘서트 티켓팅 연습용 React 웹앱입니다.

## 포함 기능

- 예매 버튼 영역 카운트다운
- 반응속도 측정
- 반응속도 기반 랜덤 대기열 번호
- 총 좌석 수 기준 대기열 컷
- 보안문자 직접 입력 후 자동 이동
- KSPO DOME 360도 좌석맵
- 스탠딩 S1~S6 구역당 1,000명
- 1F/2F 구역당 160석
- 대기열이 뒤일수록 눈밭 증가
- 1층 → 2층 → 스탠딩 순으로 빨리 마르는 훈련용 가중치
- 이선좌 팝업 및 좌석 소멸 처리
- 훈련 등급, 좌석 탐색 시간, 기록 복사/공유

## 로컬 실행

```bash
npm install
npm run dev
```

## Vercel 배포

1. GitHub에 이 폴더를 새 Repository로 업로드
2. Vercel 접속
3. Add New Project
4. GitHub Repository 선택
5. Framework Preset이 Vite로 잡히는지 확인
6. Deploy 클릭

## 주의

이 앱은 실제 티켓팅 사이트와 연결되지 않는 독립형 연습용 시뮬레이터입니다.
자동 클릭, 자동 좌석 선택, 로그인/결제 자동화, 캡차/대기열 우회 기능은 포함하지 않습니다.
