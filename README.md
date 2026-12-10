# Commerce One

카페24 Admin API만 쓰는 AI 운영 매니저 v1. 상품 SEO·카피 최적화와 Q&A·리뷰 답글을 맡는다.

## 읽을 문서

| 문서 | 내용 |
|---|---|
| [MVP_SPEC_V1.md](MVP_SPEC_V1.md) | v1.5 기술 스펙: 기능 계약, 카페24 연동·과금, 확정 아키텍처(Python 3.12 / FastAPI), 마일스톤, 열린 결정 |
| [PRODUCT_PLAN_V1.md](PRODUCT_PLAN_V1.md) | v1.3 화면 기획: 페이지 구조, 상태·문구, 유저 저니 7개, 수용 기준, 프론트-백 API 계약 |

두 문서 내용이 어긋나면 `MVP_SPEC_V1.md`를 따른다. 저장소 루트에 있는 문서는 이 둘뿐이고, 아래 두 폴더는 참고용으로 남겨 둔다.

- `docs/reference/`: 2026-11 PoC에서 가져온 참고 자산. `cafe24-api-notes.md`는 카페24 Admin API v2 계약과 주의점, `cafe24-adapter-poc.ts`·`cafe24-fixtures-poc.ts`는 주문·클레임 판별 로직(Python 포팅용), `review-verification-checklist.md`는 v2 리뷰 위젯을 붙일 때 볼 요구사항과 엣지 케이스별 검증 기록을 담았다.
- `docs/archive/`: 구버전 문서. `PRD.md`는 10개 모듈 전체 구상이고 15.2절에 Node.js/NestJS·Fastify 추천 표가 남아 있다. `REVIEW_PILOT.md`는 2026-11-06 리뷰 파일럿 계획이다.

## 브랜치

`main`은 문서 기준선으로 두고, 구현은 `dev`에서 한다.
