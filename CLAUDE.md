# moka-stock-front — Project Context

AI 기반 주식 스크리닝 & 종목 저장 플랫폼의 프론트엔드.
자연어로 스크리닝 조건을 입력하면 Claude API가 분석하고, 결과를 카테고리별로 조회·기록한다.
실거래 기능 없음. 데이터 조회 · 분석 · 기록에 집중.

## 기술 스택

- React 18 + TypeScript + Vite + Tailwind CSS

## Anthropic API Key 정책

사용자가 각자 Anthropic API Key를 발급받아 등록한다.

```
사용자 → 프론트에서 키 입력 → X-Anthropic-Key 헤더로 전달 → ai-service → Claude API
```

- 키는 `localStorage`에만 저장 (HTTPS 필수)
- 서버 DB에 키 저장 안 함

## API 엔드포인트

백엔드 API Gateway: `http://localhost:8080`

| 서비스       | 포트 |
|--------------|------|
| API Gateway  | 8080 |
| Frontend dev | 5173 |

## 공통 API 응답 포맷

```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "timestamp": "ISO-8601"
}
```

## 종목 카테고리 구조

SavedStock에 다중 카테고리 태깅.

- 자산유형: STOCK / ETF / BOND / REIT / CRYPTO
- 국가/시장: US / KR / JP / EU / EM
- 섹터: TECH / HEALTHCARE / FINANCE / ENERGY / CONSUMER / INDUSTRIAL / MATERIALS / UTILITIES / REAL_ESTATE / COMM_SERVICES
- 전략: VALUE / GROWTH / DIVIDEND / MOMENTUM

## 코드 컨벤션

- 파일 명명: camelCase
- import: 상대경로 사용
- 컴포넌트: 함수형 컴포넌트 + React 18 hooks
- 상태 관리: 로컬 → 리프트 → Context → 외부 스토어 순서로 결정
- 테스트: Vitest + React Testing Library

## 개발 명령어

```bash
# 개발 서버 실행
npm run dev

# 빌드
npm run build

# 테스트
npm run test

# 린트
npm run lint
```

## 현재 개발 단계

Phase 1 — 도메인 설계 & 로컬 환경 세팅 중.
백엔드 완성 순서: auth → dashboard → ai → board → gateway → 모니터링 → Docker
프론트엔드는 백엔드 API 완성에 맞춰 각 화면 순차 구현.
