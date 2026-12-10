# Commerce One — MVP 스펙 v1 (Admin-Only AI 운영 매니저)

> 문서 버전: **1.5 (구현 착수용)**  
> 작성일: **2026-11-29 (KST)**  
> 최종 갱신: **2026-12-10 (KST)**. 백엔드를 **Python 3.12+ / FastAPI**로 바꾸고, 프론트-백 타입 공유도 `packages/shared` 공유에서 `openapi.json`·`openapi-typescript` 생성 방식으로 옮겼다. 손댄 곳은 4장, 5장 D0, 6.1이고 세부 내역은 맨 끝 변경 이력에 있다.  
> 저장소: https://github.com/jskjw157/Commerce_One  
> 상위 문서: [docs/archive/PRD.md](docs/archive/PRD.md) 10개 모듈 전체 제품 정의 · [docs/archive/REVIEW_PILOT.md](docs/archive/REVIEW_PILOT.md) 리뷰 파일럿  
> 상태: **스펙 확정 / 카페24 개발자센터 앱 생성·실연동·심사 미완료**

## 표기 규칙

| 표기 | 의미 |
|---|---|
| **[확인]** | 카페24 공식 문서(개발자센터 FAQ·이용약관·API 문서), 인프라 제공사(Railway·Cloudflare), 또는 LLM 공급사(OpenCode) 공식 문서에서 직접 확인한 사실 |
| **[가설]** | 사업 판단으로 정한 값. 실측 전까지 확정으로 취급하지 않는다 |
| **[검증]** | 구현 전 또는 심사 제출 전에 실측·문의로 확인해야 하는 항목 |

공식 문서에서 확인하지 못한 API 스코프 문자열, 엔드포인트 필드명, 요금, 정산 조건은 사실로 쓰지 않고 **[검증]**으로 남긴다. 그 목록이 3.4의 POI 체크리스트다. 4장의 호스팅·리전·무료 한도와 4.8의 엔드포인트·사용량 필드·한도 구조도 제공사 공식 문서에서 확인한 값에만 **[확인]**을 붙인다.

---

## 1. 제품 전략: v1 → v2 2단계 출시

### 1.1 왜 Admin-Only로 먼저 출시하는가

v1은 쇼핑몰 앞단 스킨(HTML/CSS)을 한 줄도 수정하지 않고 카페24 Admin API만으로 동작한다.

- 스킨을 고치지 않으니 디자인 QA, 스킨별 호환성 매트릭스, 위젯 스크립트 충돌, 구매 버튼·장바구니 장애 같은 위험이 애초에 생기지 않는다.
- 쇼핑몰 화면에는 아무것도 넣지 않으므로 심사에서 볼 것도 관리자 화면과 API 호출 결과로 좁혀진다.
- HAAR 자사몰에서 운영자(정지원) 본인이 매일 쓰면서 카피와 답글 품질을 먼저 검증하고, 그 결과를 앱스토어 상세 페이지의 근거로 삼는다.

### 1.2 단계 정의

| 단계 | 제품명(가칭) | 범위 | 기술 | 가격 |
|---|---|---|---|---|
| **v1** | AI 운영 매니저 | 상품 SEO·카피 일괄 최적화 / 상품 Q&A·리뷰 답글 | Admin API만 | **월 9,900원 [가설]** · 무료체험 14일 [가설] |
| **v2** | AI 운영 매니저 + 위젯 3종 | v1 전체 + 포토리뷰 / 장바구니 업셀 / 이탈·재입고 알림 | Admin API + `ScriptTag` | **월 29,000원 [가설]** |

- v2 가격 29,000원은 전략 논의에서 합의한 가설값이다. v1 가격 9,900원은 새로 제안한 값이고, HAAR 실사용 원가를 측정한 뒤 확정한다.
- v2의 3개 모듈은 v1을 설치한 몰 위에 얹는다. 테넌트와 토큰, 과금 원장을 그대로 재사용하고, 스크립트는 `POST /api/v2/admin/scripttags`(scope `write_application`, 10회/초)로 등록한다. **[확인]**

### 1.3 v2 확장 설계 (세부 스펙은 v2 문서에서 정한다)

| 모듈 | 동작 | 기술 포인트 |
|---|---|---|
| 포토리뷰 | 구매 후기 수집·갤러리 표시, 상품 상세에 사진 후기 블록 | ScriptTag + 자체 리뷰 저장소. 기존 후기 게시판 데이터는 공개 범위만 읽기 |
| 장바구니 업셀 | 장바구니·상품 상세에 연관 상품 1~3개 노출 | 상품 추천은 자체 규칙(카테고리·태그·동시구매)으로 시작, 클릭·전환 계측 |
| 이탈·재입고 알림 | 장바구니 이탈·품절 상품 알림 신청, 재입고 시 1회 발송 | **위젯에서 직접 이메일을 받고 동의를 함께 저장.** 카페24 회원 개인정보는 쓰지 않는다(3.2 제약) |

- 세 모듈 모두 위젯에 장애가 나도 구매 흐름을 막지 않아야 한다. 비동기로 불러오고, 전역 네임스페이스를 격리하고, 실행 시간에 상한을 두고, CDN이 실패하면 아예 표시하지 않는다.
- 앱을 삭제하거나 과금이 만료되면 ScriptTag를 지우거나 끄고, 쇼핑몰의 원래 구매·장바구니 동작은 건드리지 않는다.
- 알림을 보낼 채널(이메일/SMS/카카오)과 수신 동의 문구는 v2에 착수하기 전에 정한다(OD-08).

### 1.4 v1에서 하지 않는 일

- 스킨·템플릿 수정, 상품 상세 위젯 삽입, 자바스크립트 주입 (모두 v2)
- 주문·결제·배송 상태 변경, 재고 조작
- 고객에게 자동 발송되는 메시지 (답글은 운영자가 버튼을 눌러 게시)
- 고객 개인정보(연락처·주소·주문 내역) 조회·저장. 개인 개발자 계정은 개인정보 취급권한을 받지 못하므로(개발자센터 FAQ **[확인]**) 이 제약이 오히려 v1의 범위를 상품·게시판 데이터로 좁혀 준다.
- 외부 결제 페이지로 유도하는 과금 (계약 해지·판매 중지 사유) **[확인]**

### 1.5 v2로 넘어갈지 판단하는 기준 [가설]

| 지표 | 기준 | 측정 방법 |
|---|---|---|
| HAAR 실사용 | 2주 연속 주 3회 이상 반영 | 발행 로그 |
| 카피 채택률 | 생성 초안 중 운영자가 수정 없이 반영한 비율 50% 이상 | 승인 로그 |
| 답글 게시율 | 생성 초안 중 게시한 비율 70% 이상 | 답글 로그 |
| 상점당 월 LLM 원가 | 3,000원 이하 | `llm_calls` 집계 |
| 외부 유료 의향 | 테스트몰 3~5곳 중 2곳 이상 | 직접 확인 |

---

## 2. v1 기능 명세

### 2.0 공통 동작 원칙

1. 모든 쓰기 기능은 **읽기 → 스냅샷 → 초안 → 사람 승인 → 쓰기 → 재조회 대조** 순서를 지킨다.
2. AI는 카페24에 직접 쓰지 않는다. 승인된 페이로드만 처리하는 `publisher` 모듈 하나가 모든 쓰기를 맡는다.
3. 쓰기 전 원본은 `product_snapshots` / `board_snapshots`에 저장하고, 롤백은 그 스냅샷을 거꾸로 적용하는 방식으로 한다.
4. 쓰기가 실패하거나 일부만 성공하면 재조회로 실제 상태를 확인한 뒤 기록한다. 응답 코드만 보고 성공으로 처리하지 않는다.
5. 자동 발송이나 자동 반영 스위치는 만들지 않는다(v1 범위 밖이다).
6. 승인은 **운영자가 화면에서 본 초안 버전에 고정**한다. 승인·게시 요청에는 `expectedVersion`(그 초안의 마지막 저장 버전)을 함께 보내고, 서버는 저장된 버전과 다르면 `409 VERSION_CONFLICT`로 거부하면서 아무것도 쓰지 않는다(2.1·2.2).
7. 실패나 불일치가 났다고 **자동으로 되돌리지 않는다**. 복원은 운영자가 누를 때만 하고, 그 사이 카페24에서 바뀐 값은 덮지 않는다(2.1 롤백).

### 2.1 F1. 상품 SEO·메타태그·상세 카피 일괄 최적화

#### 입력

| 데이터 | 출처 |
|---|---|
| 상품명·상품번호·진열상태 | `GET /api/v2/admin/products`, `GET /api/v2/admin/products/{product_no}` **[확인]** |
| 카테고리 | 상품 조회 응답의 분류 정보 **[검증: 카테고리명 포함 여부]** |
| 현재 태그 | `GET /api/v2/admin/products/{product_no}/tags` **[확인]** |
| 현재 상세설명·요약설명 | 상품 조회 응답의 `description`, `summary_description` **[확인: 수정 파라미터 기준]** |
| 현재 SEO 설정 | `GET /api/v2/admin/products/{product_no}/seo` **[확인]** |
| 상점 톤·금지어·정책 문구 | 앱 설정 화면에서 운영자가 1회 입력 |

#### 생성 결과물과 반영 필드

| 생성물 | 반영 대상 | 근거 |
|---|---|---|
| 검색 키워드 후보 5~10개 | `product_tag` (상품 검색어) | 상품 수정 파라미터에 `product_tag` 배열 존재 **[확인]** |
| 상품명 개선안(선택) | `product_name` | 상품 수정 파라미터에 존재, 길이 제한은 문서 기준 준수 **[확인]** |
| 요약 카피 | `summary_description` (255자) | **[확인]** |
| 상세 카피(HTML 조각) | `description` (또는 `mobile_description`) | HTML 입력 지원 **[확인]** |
| 브라우저 타이틀·메타 설명·검색 노출 | SEO 전용 엔드포인트 | `PUT /api/v2/admin/products/{product_no}/seo`, scope `WRITE_PRODUCT`, 40회/초 **[확인]** |
| 배송·교환·반품 안내 | **생성하지 않음.** 운영자가 입력한 정책 원문을 그대로 둔다 | 정책 오기 방지 |

SEO 엔드포인트의 정확한 필드명과 길이 제한은 `GET .../seo` 응답으로 확정한다. **[검증]**

#### 파이프라인

1. 대상 상품을 고른다(개별 체크 또는 전체). 전체를 고르면 최대 50건씩 배치로 나눈다.
2. 조회한 뒤 스냅샷을 저장한다(`raw_before` JSON + 해시).
3. LLM으로 초안을 만든다. 상품당 1회 호출하고, 입력은 상품 필드만 주며(상세설명은 텍스트를 추출해 8,000자까지만), 출력은 JSON으로 받는다.
4. 자동 검증을 통과시킨다. 길이 제한, 금지어, 중복 태그를 걸러 내고 HTML은 허용 태그만 남기며(`<script>`, `on*` 속성, `<iframe>` 제거), 상품에 없는 소재를 언급하면 안 된다.
5. diff 화면에서 원본과 초안을 필드별로 좌우 비교하고, 필드 단위로 채택을 체크한다.
6. 승인해 필드 채택을 확정하면 큐에 넣고, `publisher`가 초당 2회 이하로 순차 반영한다. 상품 1건당 최대 2회 호출(상품 수정 + SEO 수정). 승인 요청은 상품별 `expectedVersion`을 싣고, 마지막 필드 저장이 끝나기 전에는 승인 버튼이 비활성이다(보류 중인 저장을 먼저 flush한 뒤 최신 버전으로 요청). 서버는 `drafts.version`과 다르면 `409 VERSION_CONFLICT`를 반환하고 쓰기를 시작하지 않는다 — 300ms 자동 저장과 승인 사이, 또는 두 탭 편집 사이에 운영자가 보지 않은 값이 게시되는 것을 막는다.
7. 반영한 뒤 재조회로 값을 대조한다. `publish_log`에 배치·상품·필드 단위 결과(`pending`/`success`/`failed`/`unknown`)와 `before_value`·`after_value`·해시를 남긴다. 상품 수정은 성공하고 SEO 수정만 실패한 경우 필드별로 기록해 **실패한 필드만 재시도**할 수 있게 한다. 즉시 재조회에서 이전 값이 보이면 실패로 처리하지 않고 `확인 중`으로 두고 잠시 뒤 다시 대조한다(카페24가 변경 직후 조회에 캐시를 적용할 수 있음 **[검증]**).
8. 실패한 필드는 그 필드만 다시 시도하거나, 운영자가 골라 되돌린다(스냅샷 역적용). 실패를 이유로 자동 복원하지는 않는다.

#### 롤백

- `publish_log` 단위로 원클릭 롤백한다. 배치 전체, 상품 단위, 필드 단위 롤백을 모두 지원하고, **모두 운영자가 누를 때만 실행한다**(자동 복원 없음).
- 복원 조건은 **현재 카페24 값 = 그 배치의 `after_value`**다. 값이 다르면 그 필드는 건드리지 않고 `보존`으로 표시한다. 롤백한 뒤 운영자나 다른 앱이 고친 필드를 과거 값으로 덮지 않는다. 보존된 필드에는 "그 사이 변경되어 남겨 두었습니다"라고 적고, 운영자가 필드별로 [그래도 되돌리기]를 고를 수 있게 한다.
- 부분 실패한 배치는 **실패한 필드만 다시 반영**할 수 있고, 롤백은 성공한 필드만 대상으로 한다. 성공 여부는 `publish_log`의 필드 행으로 판정한다.
- 카페24가 조건부 쓰기를 보장하지 않는 구간은 "동시 변경 무손실"이라고 쓰지 않는다. 값이 같은지 확인하고 쓰는 사이에 값이 바뀌면 재조회에서 다시 `보존`으로 판정한다.
- 스냅샷은 90일 보관한다 **[가설]**. 보관 기간이 지난 로그는 "롤백 불가"로 표시한다.

#### 수용 기준 (F1)

- [ ] 상품 3건으로 원본 → 초안 → 승인 → 반영 → 재조회 대조까지 성공한다.
- [ ] 승인 전에는 카페24에 어떤 쓰기도 발생하지 않는다(네트워크 로그로 확인).
- [ ] 반영 후 원클릭 롤백으로 원본 값이 필드 단위로 복원된다.
- [ ] 상세설명의 기존 이미지 태그가 승인 없이 삭제되지 않는다.
- [ ] 429 발생 시 재시도 후 최종 상태가 스냅샷과 대조되어 기록된다.
- [ ] 마지막 필드 저장이 끝나기 전에는 승인이 비활성이고, 다른 탭에서 먼저 저장해 버전이 바뀌면 승인이 `409 VERSION_CONFLICT`로 거부되어 운영자가 보지 않은 값이 게시되지 않는다.
- [ ] 상품 수정은 성공하고 SEO 수정만 실패한 경우 실패한 필드만 다시 시도할 수 있고, `publish_log`에 필드별 `after_value`가 남는다.
- [ ] 그 사이 카페24에서 값이 바뀐 필드는 배치 롤백에서 덮어쓰지 않고 `보존`으로 표시된다.
- [ ] 상품 1건 반영에 걸린 카페24 호출 수와 LLM 토큰이 `usage_ledger`에 남는다.

#### 위험과 대응

| 위험 | 대응 |
|---|---|
| 상품 수정 API가 부분 갱신인지 전체 교체인지 불명확 | **[검증]** 필드 1개만 보내고 나머지 필드 보존 여부 확인. 전체 교체라면 스냅샷 전문을 병합해 전송 |
| 에디봇으로 작성된 상세설명과 HTML 직접 작성의 호환 | **[검증]** HAAR 상품 1건에서 실측. 호환되지 않으면 요약설명·SEO·태그만 반영하고 상세 카피는 복사용으로 제공 |
| 카테고리명이 API 응답에 없음 | 카테고리는 프롬프트 보조 정보로만 쓰고 실패해도 생성은 계속 |
| AI 특유의 과장 문구 | 금지어 목록(최고, 1위, 부작용 없음, 100% 등) + 근거 없는 수치 차단. 시스템 프롬프트에 "상품에 없는 기능·소재 언급 금지" |

### 2.2 F2. 상품 Q&A·리뷰 AI 답글 초안과 원클릭 게시

#### 데이터 조회

| 데이터 | API | 확인된 조건 |
|---|---|---|
| 게시판 목록(상품 Q&A / 사용후기 식별) | `GET /api/v2/admin/boards` **[확인]** | `board_no` 획득. 상품 게시판 여부 판별 필드는 응답에서 확인 **[검증]** |
| 미답변 문의·후기 | `GET /api/v2/admin/boards/{board_no}/articles` | scope `read_community`, 40회/초, 100건/요청, `offset` 최대 8000, `reply_status` N/P/C, `product_no`, `start_date`/`end_date`(1년 이내) 필터 **[확인]** |
| 게시물 단건·댓글 | `GET /boards/{board_no}/articles/{article_no}`, `GET .../comments` | `read_community` **[확인]** |
| 상품 정보(답글 소재) | `GET /products/{product_no}` | `READ_PRODUCT` **[확인]** |

v1은 주문을 조회하지 않는다(3.2의 개인정보 권한 제약). 그래서 답글에 주문 상태를 쓰지 않고, 확인이 필요한 건은 "주문번호로 확인 후 안내드리겠습니다" 템플릿으로 처리한다.

#### 답글 게시 방식 — 실측으로 하나를 고른다

공식 문서로 존재가 확인된 경로는 세 가지다. 다만 어느 게시판에 어느 방식이 적용되는지는 문서만으로 정할 수 없다. **[검증]**

| 경로 | 엔드포인트 | 근거 |
|---|---|---|
| 1:1 문의 답변글 | `POST /boards/{board_no}/articles` + `reply_article_no`, `reply_status`, `reply_mail` | scope `write_community`, 10건/요청 **[확인]** |
| 후기·게시물 댓글 | `POST /boards/{board_no}/articles/{article_no}/comments` | scope `write_community`, 1건/요청 **[확인]** |
| 게시물 수정(답변 상태 변경) | `PUT /boards/{board_no}/articles/{article_no}` | `write_community`, 1건/요청 **[확인]** |

POI에서 HAAR 테스트몰의 실제 Q&A 게시판과 후기 게시판에 각 1건씩 확인해 정하고, 확정된 방식만 구현한다.

#### 초안 생성 규칙

- 입력: 문의/후기 원문, 상품명, 상점 톤, 운영자가 입력한 배송·교환·반품 정책 원문, 답변 길이 선호.
- 답변은 3~6문장. 인사·감사는 1회만, 이모지·과장 금지, 존댓말 고정.
- 절대 쓰지 않는 것: 환불·교환·배송일 확정 약속, 원인 단정, 개인정보(전화·계좌·주소) 요청, 효능·의료 표현, 상대 비난.
- 부정 후기 대응은 3단 템플릿(공감 → 사실 확인 요청 → 해결 경로)으로 고정한다.
- 리뷰 답글에는 상품의 새로운 효능·스펙을 만들지 않는다. 상품 데이터에 있는 내용만 인용한다.

#### 승인 큐 화면

| 요소 | 동작 |
|---|---|
| 목록 | 미답변(`reply_status=N`) 우선, 작성일 오래된 순, 상품 필터 |
| 초안 | 원문과 나란히 표시, 직접 편집 가능 |
| 버튼 | 게시 / 건너뛰기 / 템플릿 저장 / 재생성 |
| 게시 후 | 원문 재조회로 답변 존재·상태 확인, 결과를 `reply_log`에 기록 |
| 중복 방지 | `(tenant_id, board_no, article_no, draft_hash)` 유니크 키. 같은 상점·같은 게시물의 같은 초안은 두 번 게시하지 않는다 |

- 중복 방지 키의 범위는 **`(tenant_id, board_no, article_no, draft_hash)`**, 즉 상점·게시판·게시물·초안 단위다. 게시물 자체가 `(tenant_id, board_no, article_no)`로 구분되므로(4.4) 테넌트와 게시판을 키에서 빼면 서로 다른 상점의 동일 `article_no`·동일 정형 답변이 충돌해 정상 게시가 409/500으로 막힌다.
- 이 키가 막는 것은 **같은 상점·같은 게시물에 대한 같은 초안의 재시도**(더블클릭, 네트워크 재전송, 워커 재개, 클라이언트 타임아웃 후 재요청)다. 유니크 위반은 오류가 아니라 "이미 처리된 요청"으로 응답하고(멱등 성공, `DUPLICATE_REQUEST`), 기존 행의 `posted_at`·`verified_at`을 다시 조회해 화면에 그대로 돌려준다.
- 게시물 단위 중복(이미 답변이 달린 글)은 이 키가 아니라 게시 전 `reply_status` 재확인으로 막는다. 운영자가 답변 본문을 고쳐 다시 게시하면 `draft_hash`가 달라져 유니크 키는 통과하므로, 게시물 하나에 답글이 둘 생기지 않게 하는 판정은 `reply_status`(N/P/C) 검사 쪽이다.
- 게시 요청은 `expectedVersion`(패널이 마지막으로 저장한 초안 버전) 또는 `expectedDraftHash`를 함께 보낸다. 본문을 고친 뒤 저장이 끝나기 전에 게시를 누르면 먼저 저장을 flush하고 최신 버전으로 요청하며, 서버가 저장된 초안과 다르면 `409 VERSION_CONFLICT`로 거부한다. 두 탭에서 같은 글을 편집한 경우 나중 저장을 반영한 탭의 게시만 통과한다.

#### 수동 답글 경로 (AI 초안 없이)

- 운영자가 직접 쓴 답글도 같은 `publisher`·같은 재조회·같은 중복 방지를 통과한다. 경로는 `POST /api/v1/cs-reply/manual`이고 본문은 `{ boardNo, articleNo, body, idempotencyKey, expectedVersion? }`다.
- 초안 생성·재생성을 호출하지 않으므로 **크레딧을 쓰지 않는다**. 생성 크레딧이 0이거나 Go 한도로 생성이 막힌 상태에서도 저장·게시·재조회가 동작한다(2.2 수용 기준).
- 금지어·길이·개인정보 패턴 검사는 그대로 적용하되 운영자의 판단을 막지 않는 경고로 둔다. `draft_hash`는 최종 본문으로 계산해 AI 초안과 같은 `reply_log` 키를 쓴다(같은 글에 같은 본문을 두 번 게시하지 않음).
- 게시 후 재조회·상태 확인·`reply_log` 기록은 AI 초안 경로와 동일하다.

#### 수용 기준 (F2)

- [ ] 미답변 문의 5건을 조회해 목록에 표시한다.
- [ ] 초안 생성 후 운영자가 편집·게시하면 카페24에서 답변이 실제로 보인다(재조회 확인).
- [ ] 게시 버튼을 두 번 눌러도 답글이 2개 생기지 않는다(`reply_log`도 1행).
- [ ] 본문을 고친 저장이 끝나기 전에 게시할 수 없고, 다른 탭에서 먼저 저장해 버전이 바뀌면 게시가 `409 VERSION_CONFLICT`로 거부된다.
- [ ] 생성 크레딧 0(또는 Go 일시정지) 상태에서도 직접 쓴 답글을 게시·재조회할 수 있고 `reply_log`에 1행이 남는다.
- [ ] **다른 상점(`tenant_id`)의 동일 `board_no`·`article_no`·동일 답변(`draft_hash`)은 각각 정상 게시를 허용하되, 동일 상점·동일 게시물의 동일 게시 요청 재시도만 한 번으로 처리한다.** 테스트: 두 테넌트에 같은 `board_no`·`article_no`·`draft_hash`로 게시 요청을 보내 둘 다 성공(답글 각 1개, `reply_log` 각 1행)하고, 한 테넌트에서 같은 요청을 3회 재전송해 답글 1개·`reply_log` 1행인지 확인한다.
- [ ] 게시 실패 시 게시물 원문이 변하지 않고, 실패 사유가 화면에 남는다.
- [ ] 답글에 전화번호·계좌번호 패턴이 있으면 게시 전 경고한다.
- [ ] 생성·게시 각각의 호출 수와 토큰이 `usage_ledger`에 남는다.

---

## 3. 카페24 연동 · 인증 · 과금 설계

### 3.1 OAuth 2.0

| 항목 | 값 | 근거 |
|---|---|---|
| 인증 URL | `https://{mall_id}.cafe24api.com/api/v2/oauth/authorize` | **[확인]** |
| 토큰 URL | `https://{mall_id}.cafe24api.com/api/v2/oauth/token` | **[확인]** |
| Authorization Code | 1분 유효, 1회 사용 | **[확인]** |
| Access Token | 2시간 | **[확인]** |
| Refresh Token | 14일, 갱신 시 이전 토큰 폐기 | **[확인]** |
| API 호출 | `Authorization: Bearer {access_token}`, `https://{mall_id}.cafe24api.com/api/v2/admin/...` | **[확인]** |

구현 규칙:

1. `state`는 서버 세션에 저장하고 콜백에서 1회 검증한 뒤 폐기한다. 불일치하거나 재사용되면 400으로 거부한다.
2. `redirect_uri`는 개발자센터에 등록한 값과 문자열이 완전히 같아야 한다.
3. 코드 교환은 서버에서만 한다. 브라우저나 클라이언트에 `client_secret`이 나가면 안 된다.
4. 토큰은 `expires_at - 10분`에 미리 갱신한다. 갱신은 테넌트 단위 분산 락으로 1회만 수행하고 결과를 공유한다.
5. 갱신 응답의 새 Refresh Token은 반드시 저장한다(회전). 저장에 실패하면 해당 테넌트를 "재인증 필요"로 돌린다.
6. 토큰을 즉시 폐기하는 경우는 **앱 삭제 Webhook(90077)뿐**이다. 구독이 만료돼도 설치는 남아 있으므로 토큰을 유지한다(아래 상태별 권한표).
7. 토큰과 시크릿은 암호화해 저장하고, 로그나 에러 리포트에 원문을 남기지 않는다.

#### 상태별 권한 — 구독 만료와 앱 삭제는 다르게 다룬다

| 상태 | 카페24 토큰·세션 | 허용 | 금지 |
|---|---|---|---|
| **구독 만료**(앱 설치 유지, 토큰 유효) | 토큰·세션 모두 유지 | 기존 이력·스냅샷 조회, **이미 생성된 초안의 게시**, **수동 답글**, 이미 반영된 배치의 카페24 **롤백**, CSV 내보내기 | 신규 AI 생성·상품 재생성 |
| **구독 만료 + 토큰 만료** | 세션 유지, 토큰 갱신 실패 | 위와 같되 카페24 쓰기 전 재인증 안내 | 신규 AI 생성. 재인증 전 카페24 쓰기 |
| **앱 삭제**(Webhook 90077, 토큰 즉시 폐기) | 토큰·세션 모두 폐기 | `/uninstalled`에서 30일간 **내부 이력 조회·CSV 내보내기**만 | 모든 카페24 쓰기, **원격 롤백** |

- 앱을 삭제하면 카페24 토큰이 없어진다. 그래서 **카페24 값 복원(원격 롤백)은 제공하지 않는다.** 화면 문구는 "되돌리기는 앱이 설치된 상태에서만 할 수 있습니다. 이미 반영된 값은 카페24 관리자에서 직접 고쳐 주세요."로 쓴다(3.5·4.5).
- 구독이 만료돼도 설치는 유지되므로 토큰으로 조회·게시·롤백을 계속한다. 30일 유예(OD-10)가 지나면 신규 생성은 물론 게시와 롤백도 잠그고, 다시 구독하면 이력을 그대로 이어 쓴다.
- 어느 상태에서든 막히는 것은 신규 AI 생성뿐이고, 이미 만든 초안의 게시와 롤백은 막지 않는다(3.5·3.6).

### 3.2 최소 권한 (v1)

| scope | 용도 | 상태 |
|---|---|---|
| `mall.read_product` | 상품·SEO·태그 조회 | **[확인]** |
| `mall.write_product` | 상품·SEO 수정 | **[확인]** (문서에 `WRITE_PRODUCT`/`mall.write_product` 표기 혼재 → 앱 생성 화면의 실제 문자열로 확정 **[검증]**) |
| `mall.read_community` | 게시판·게시물·댓글 조회 | **[확인]** |
| `mall.write_community` | 답변글·댓글 등록 | **[확인]** |
| `mall.read_store` | 상점 기본 정보 | **[검증: v1 필요 여부]** |
| `mall.write_application` | ScriptTag (v2에서만) | **[확인]** |

- 설치할 때 위 4개(`read_product`, `write_product`, `read_community`, `write_community`)만 요청한다. 쓰기 권한은 기능을 켤 때가 아니라 설치할 때 함께 요청하되, 앱 소개와 동의 화면에 "상품 정보 수정, 게시판 답변 작성"을 밝힌다.
- 권한이 모자라면 그 기능만 잠그고 나머지는 정상 동작한다(모듈 단위 게이트).
- 요청하지 않는 scope는 주문·회원·개인정보 관련 전체다.

### 3.3 호출 제한 대응

| 계층 | 값 | 대응 |
|---|---|---|
| 총량 | 10분당 3,000회, 처리시간 600초 | 테넌트별 10분 카운터, 70%에서 배치 지연 |
| 순간 유량 | Leaky Bucket 용량 40, 초당 2회 감소 | 테넌트별 토큰 버킷을 1.5회/초로 보수 운영 |
| 헤더 | `X-Api-Call-Limit: 사용/40` | 응답마다 기록, 35/40 이상이면 신규 작업 중단 |
| 초과 | 429 | 지수 백오프(1s→2s→4s, 최대 3회), 그래도 실패면 작업 `deferred` |

- 위 수치는 공식 API 쿼터 가이드 기준이다 **[확인]**. 쇼핑몰별로 쿼터를 따로 설정했다면 그 값이 우선한다.
- 큐는 테넌트끼리 공정하게(라운드 로빈) 돌려서 한 몰의 대량 배치가 다른 몰을 막지 않게 한다.

### 3.4 POI(Proof of Integration) 체크리스트

구현 완료 판정은 이 표의 통과로만 한다.

| ID | 확인 항목 | 방법 | 합격 기준 |
|---|---|---|---|
| POI-01 | 개발자센터 앱 생성, client_id/secret, redirect_uri 등록 | 개발자센터 | 앱 상태 "개발중", 테스트 설치 가능 |
| POI-02 | 테스트몰 설치 | HAAR 자사몰 + 필요 시 서브몰 | 최대 5개 몰 설치 **[확인]** |
| POI-03 | OAuth 왕복, state 위조 거부 | 수동 + 자동 테스트 | 정상 토큰 발급, state 불일치 400 |
| POI-04 | 상품·SEO 조회 | `GET products`, `GET products/{no}/seo` | 200, 필요한 필드 존재 |
| POI-05 | **부분 갱신 여부** | 필드 1개만 PUT 후 재조회 | 다른 필드 보존 여부 기록. 전체 교체면 병합 전송 구현 |
| POI-06 | SEO 필드 스키마 | `GET .../seo` 응답 + PUT | 타이틀·메타 설명·노출 설정 반영 확인 |
| POI-07 | 상세설명 호환 | 에디봇 작성 상품 1건에 HTML 반영 | 상세 페이지 정상 렌더 또는 실패 사유 확보 |
| POI-08 | Q&A/후기 `board_no` 식별 | `GET /boards` | 두 게시판 번호 확정 |
| POI-09 | 답글 게시 방식 | 3개 후보 중 1건씩 실측 | 실제 화면에 답변 노출, 방식 확정 |
| POI-10 | 개인정보 권한 | 개발자센터 FAQ·문의 | 개인 개발자 계정의 개인정보 취급권한 불가 확인 **[확인: FAQ 안내]** |
| POI-11 | 429 동작 | 60초에 200회 호출 | 429와 `X-Api-Call-Limit` 확인, 백오프 동작 |
| POI-12 | 멀티쇼핑몰 `shop_no` | 서브몰 상품 조회 | `shop_no` 미지정 시 기본몰만 조회되는지 확인 |
| POI-13 | 심사 조건 | 개발자센터 공지·문의 | 평균 영업일 3~5일 **[2차 자료]**, 심사 중 수정 불가 **[검증]**, 등록 후 180일 내 서비스 개시 **[확인: 약관]** |
| POI-14 | 정산 조건 | 계약서·정산 안내 | 개발자 80% / 카페24 20%(카드·PG 포함) **[확인]**, 정산 주기 **[검증]** |

### 3.5 수익 구조와 과금

| 항목 | 내용 | 근거 |
|---|---|---|
| 수익 배분 | 판매금액 80% 개발사 / 20% 카페24 (카드·PG 수수료 포함) | **[확인]** |
| 정산 | 개발자센터 안내는 "거래일 + 40일", 이용약관 첨부는 "월 단위, 익월 말일 입금" | **[검증]** 두 표기를 계약서로 확정 |
| 판매 형태 | 유료 앱(이용 기간 연장형) + 무료체험. 사용량 종량 과금은 인앱구매(별도 협의) | **[확인]** |
| 금지 | 외부 결제 페이지로 유도 | **[확인]** 계약 해지·판매 중지 사유 |

가격 가설과 실수령:

| 플랜 | 월 판매가 | 개발사 실수령(80%) | 포함 크레딧 | 비고 |
|---|---:|---:|---|---|
| v1 | 9,900원 | 7,920원 | 상품 최적화 200건 + 답글 300건/월 **[가설]** | 무료체험 14일 **[가설]** |
| v2 | 29,000원 | 23,200원 | 위젯 3종 + v1 크레딧 확대 **[가설]** | 전략 논의 합의값 |

- 크레딧을 넘겨도 자동으로 과금하지 않는다. 다음 달로 넘기거나 기능을 잠그고, 추가 결제는 인앱구매를 협의한 뒤에 붙인다.
- 사용량이 70/90/100%에 닿으면 알린다. 100%가 되어도 조회, 이미 만든 초안 게시, 수동 답글, 롤백은 항상 가능하게 둔다.

**크레딧 차감은 3단계 원장으로만 한다(이중 차감 방지)**

| 단계 | 시점 | 기록 | 잔여 |
|---|---|---|---|
| `reserved`(예약) | 작업 항목이 큐에 들어갈 때 | `usage_ledger`에 `job_item_id`로 1행 | 잔여 = 한도 − (`committed` + `reserved`) |
| `committed`(확정) | 유효 초안 1건이 저장될 때 | 같은 행의 상태 전이 | 예약이 확정으로 바뀌므로 불변 |
| `released`(해제) | 실패·취소·유효 초안 없음 | 같은 행의 상태 전이 | 예약분 복구 |

- 예약은 `UNIQUE (tenant_id, job_item_id)` + 조건부 삽입으로 원자적으로 잡는다. 잔여 1건을 두 탭이 동시에 쓰면 한 요청만 예약되고 다른 요청은 `409 CREDIT_INSUFFICIENT`로 실패한다(화면에 "다른 탭에서 잔여 1건을 먼저 사용했습니다"로 보인다).
- 응답이 유실돼 같은 `job_item_id`로 재요청이 와도 새 행을 만들지 않고 기존 행의 상태를 그대로 돌려준다. **유효 초안 1건에 2번 차감되지 않는다.** 초안이 실제로 저장되지 못한 경우에만 `released`로 푼다.
- 공급자 비용(`llm_calls`)과 크레딧 원장(`usage_ledger`)은 별도로 대조한다. 크레딧은 건수, 원가는 USD·원 단위다.
- 샘플·무료 재생성도 같은 원장을 쓰되 `units=0`으로 기록해 잔여를 차감하지 않는다(감사용 행만 남긴다).

### 3.6 LLM 원가 가드레일

| 장치 | 값 |
|---|---|
| 호출 단위 기록 | `llm_calls`: 테넌트, 기능, 모델, 입력·출력 토큰, `allowance_usd`(Go가 월 한도에 계상한 USD), `billing_source`, `cost_krw`, `session_id`, 요청 ID |
| 상점당 월 원가 상한 | 3,000원 **[가설]**. 배분 원가(아래 식)가 초과하면 경고 → 저가 모델로 자동 전환 |
| 전역 일일 상한 | 배분 원가 합계 50,000원 **[가설]**. 초과 시 신규 생성만 중단(게시·롤백은 유지) |
| 구독 한도 감시 (OpenCode Go) | `GET https://opencode.ai/inference/go/v1/usage`를 10분마다 폴링. `rolling`(5시간)·`weekly`·`monthly` 중 하나라도 80% 경고, 95% 신규 작업 접수 중단, `status=rate-limited`면 워커 일시정지 + 운영자 알림 **[가설: 임계값]**. 재개 시각(`resetsAt`)에는 막힌 미터만이 아니라 **3개 미터를 모두 다시 조회**해 판정한다 — 10분 폴링만으로는 5분 안의 회복을 보장하지 않는다(4.8.3) |
| 한도 초과 시 동작 | Extra Usage 토글은 서버가 켜지 않는다(운영자가 콘솔에서만 결정). 한도 소진 시 무료 모델로 대체하지 않고 `jobs`를 `deferred`로 두었다가 `resetsAt` 이후 재개한다. 판매자에게 보이는 문안 품질을 모델별로 흔들지 않으려는 선택이다. **주간·월간 동시 소진을 포함한 어떤 한도 소진에서도 조회·승인된 게시·롤백은 정상 동작한다**(4.8.6) |
| 프롬프트 | 상품 필드만 전달, 상세설명 텍스트 8,000자 상한, 시스템 프롬프트 캐싱 |
| 모델 분리 | 초안 생성=저가 모델, 품질 점검·금지어 검수=필요 시 상위 모델 1회 |
| 재생성 | 사용자 1회당 1회 무료, 이후 크레딧 차감 |

Go 구독에서의 원가 계산 (4.8):

- Go는 **정액 구독**이라 한도 안의 호출은 응답의 `usage.cost`가 `0`이다. 실제로 소비한 것은 `usage.opencode.allowance`(이번 요청이 플랜 월 한도에 계상한 USD)이고, 이것이 원가 배분의 유일한 근거다. **[확인: OpenCode Inference API 문서]**
- 상점별 배분 원가 **[가설: 아래 계산식]**: `원가(원) = Σ(요청 allowance_usd) ÷ 모델 월 한도 USD × 플랜 월 요금(원)`
  모델 월 한도는 `GET /v1/models`의 `go.monthly_usage`(플랜별)에서 읽는다 **[확인: 필드 존재]**. 공식 문서의 예시("월 한도 $15 모델에 $1.50 사용 = 월 한도의 10%")와 같은 비율 계산이다.
- 플랜 요금: Go **$10/월**, Go Plus **$40/월**, Go Teams **$20/인·월(최소 2인)** **[확인]**. v1은 Go 1좌석으로 시작한다 **[가설]**.
- 한도를 넘겨 Extra Usage가 켜져 있으면 `billing_source`가 `balance`로 바뀌고 `cost`가 실제 과금액이 된다 **[확인]**. 그 요청은 배분식 대신 `cost`를 그대로 원가에 더한다.
- 한도 초과 요청의 HTTP 상태 코드는 공식 문서에 명시가 없다. `/v1/usage`의 `rate-limited`를 1차 신호로 쓰고 코드는 실측으로 확정한다 **[검증]**.
- v1 출시 전 HAAR 상품 20건으로 실제 `allowance_usd`·토큰을 측정해 위 값을 교체하고, 3,000원 상한에 여유가 있는지 위 식으로 판정한다.

---

## 4. 확정 기술 스택 · 아키텍처

v1은 1인 개발로 2주 안에 착수하는 것을 전제로, **프론트엔드는 React + Vite + TypeScript, 백엔드는 Python 3.12+ / FastAPI**로 두 언어 모노레포를 구성한다. 백엔드를 Python으로 둔 이유는 목표 포지션인 AI 네이티브·에이전트 백엔드의 주력 스택이 Python이고, LLM 호출과 구조화 출력 검증, 에이전트 오케스트레이션 생태계가 그쪽에 모여 있어서다.

FastAPI는 Pydantic v2 모델에서 OpenAPI 3.1 스키마를 자동으로 만들기 때문에 **계약의 단일 소스가 `apps/api`의 Pydantic 모델**이 되고, 프론트엔드는 그 스키마에서 생성한 TypeScript 타입을 쓴다. 예전 단일 언어 구성에서 `tsc` 한 번으로 계약 불일치를 막던 장점은 ① 백엔드 `uv run pyright` ② `openapi.json`과 생성 타입의 CI 드리프트 검사 ③ 프론트 `pnpm typecheck`(`tsc --noEmit`) 세 단계로 대신한다(4.2). AI 코딩 에이전트는 두 언어의 타입 체커를 각각 돌려 같은 방식으로 오류를 스스로 잡는다.

서버는 **계속 떠 있는 컨테이너**로 둔다. 상품 50건 일괄 생성과 카페24 초당 2회 큐 처리는 서버리스 함수의 실행 시간 상한(수십 초) 안에 끝나지 않고, 백그라운드 워커가 남은 작업을 이어서 처리해야 한다.

### 4.1 호스팅 · 인프라

| 계층 | 선택 | 플랜 · 리전 | 이유 |
|---|---|---|---|
| 프론트엔드 | **Cloudflare Pages** (정적 SPA) | Free | 정적 자산 요청은 무료·무제한이고, 무료 플랜 문서에 상업 이용 제한 조항이 없다 **[확인: Cloudflare Pages 한도·요금 문서]** |
| 백엔드 API·워커 | **Railway** (Python 3.12 + Uvicorn 컨테이너) | **Southeast Asia (Singapore)** | 카페24 API(국내) 왕복 레이턴시 최소화, 컨테이너 실행이라 백그라운드 작업에 함수 타임아웃 없음. `uv`로 파이썬 버전·의존성을 고정 |
| DB | **Railway PostgreSQL** | API와 같은 리전·사설망 | 앱과 같은 프로젝트에서 관리, 별도 DB 벤더 계정·과금 없음 |
| 오브젝트 스토리지 (v2 대비) | **Cloudflare R2** | Free (10 GB-month, 전송료 0원) **[확인: R2 요금 문서]** | 포토리뷰 이미지 저장. **v1에서는 쓰지 않는다** |

- Railway 리전은 대시보드에서 "Southeast Asia (Singapore)"를 고르고, Config as Code 식별자는 `asia-southeast1-eqsg3a`다 **[확인: Railway Regions 문서]**. v2에서 위젯 응답이 빨라야 하면 같은 리전 유지가 전제다.
- Railway는 사용량 기반 요금이라 월 원가를 지금 정하지 않는다. HAAR 테스트몰 한 곳을 2주 돌린 실측값으로 나중에 바꾼다 **[검증]**.
- Vercel Hobby는 개인·비상업 용도로 한정된다는 안내가 있어 유료 전환 없이 돈을 받는 서비스에 쓰기 어렵고, 서버리스 함수 실행 시간 상한도 워커 설계와 맞지 않는다 **[검증: 배포 전 Vercel 요금 페이지 재확인]**. 그래서 프론트는 Cloudflare Pages, 서버는 Railway로 통일한다.
- Supabase는 RLS와 Auth를 한 번에 주지만, 테넌트 격리를 DB 정책에 맡기는 대신 벤더를 하나 더 떠안게 된다. v1은 **애플리케이션 레벨 테넌트 스코프(4.4)** 를 1차 방어선으로 두고 Postgres RLS는 2차 방어선으로 나중에 붙인다(OD-13).

배포 경로:

```
[운영자 브라우저]
   │ HTTPS
   ▼
Cloudflare Pages  (admin.<도메인> · apps/web 정적 SPA, VITE_API_BASE_URL만 노출)
   │ /api/v1/*   (CORS: https://admin.<도메인> 정확 허용 + credentials, 세션 쿠키 Domain=.<도메인>)
   ▼
Railway  api.<도메인>  asia-southeast1 (Singapore)
 ├─ api (FastAPI·Uvicorn) ──► 카페24 Admin API   (mall_id별 토큰)
 ├─ worker 루프(asyncio)  ──► LLM API (OpenCode Go)  (jobs 폴링 + /v1/usage 감시)
 └─ PostgreSQL      ── jobs · 스냅샷 · 사용량 원장 · OAuth 토큰
        └─(v2) Cloudflare R2 : 포토리뷰 이미지
```

- **`admin.<도메인>`·`api.<도메인>` 커스텀 도메인은 배포 필수 전제다.** 프론트는 Cloudflare Pages 커스텀 도메인 `admin.<도메인>`, API는 Railway 커스텀 도메인 `api.<도메인>`에 붙이고, 세션 쿠키는 API가 `Domain=.<도메인>; Path=/; HttpOnly; Secure; SameSite=Lax`로 발급한다. 두 호스트가 같은 eTLD+1의 서브도메인이고 둘 다 HTTPS이므로 same-site이고, `SameSite=Lax` 쿠키가 `admin.` → `api.` fetch에 그대로 실린다.
- Cloudflare Pages 기본 도메인(`*.pages.dev`)과 Railway 기본 도메인(`*.up.railway.app`)을 그대로 쓰는 구성은 **배포 구성으로 인정하지 않는다.** 두 기본 도메인은 eTLD+1이 서로 달라(Cross-Site) `SameSite=Lax` 세션 쿠키가 API 요청에 실리지 않고(최상위 탐색 GET 외에는 전송되지 않는다), 매직링크 로그인 직후 모든 API가 401이 된다.
- 커스텀 도메인을 연결하기 **전에** 기본 주소로 임시 검증해야 할 때는 `*.pages.dev` 앱이 API를 직접 호출하지 않고 **Cloudflare Pages Functions의 `/api/*` Same-Origin 리버스 프록시**(대상: `https://api.<도메인>`, 연결 전이면 임시 Railway 주소)만 통한다. 브라우저 입장에서는 한 오리진이므로 SameSite·CORS 예외를 만들지 않고 host-only 쿠키(`Domain` 생략)로 세션이 유지된다. 이 임시 구성은 검증용이고, 배포 통과 판정(DEP-03·04)은 커스텀 도메인 구성에서 받는다.
- `admin.`과 `api.`는 오리진이 다르므로 CORS는 그대로 필요하다. `Access-Control-Allow-Origin`은 `https://admin.<도메인>` 정확한 값(`*` 불가)으로 고정하고 `Access-Control-Allow-Credentials: true`를 보내며, 프론트 fetch는 `credentials: 'include'`로 호출한다. 로컬 개발 오리진만 추가 허용한다. SameSite 판정은 쿠키 `Domain` 속성이 아니라 출처와 대상의 eTLD+1로 계산되므로, `Domain=.<도메인>`은 서브도메인 간에 같은 세션 쿠키를 쓰겠다는 선언으로 두고 실제 동작 조건은 same-site + `credentials: 'include'`다. **[확인: SameSite·CORS 요구사항]**
- Cloudflare Pages는 요청 경로에 맞는 정적 파일도, 사용자 `404.html`도 없으면 **루트 `index.html`로 폴백**하므로 SPA 딥링크가 별도 설정 없이 동작한다 **[확인: Cloudflare Pages "Serving Pages" 문서]**. 단 **빌드 출력 루트에 `404.html`을 두면 그 폴백이 꺼진다**(모든 미매칭 경로에 404가 서빙된다). 정적 자산의 404를 살리고 싶으면 `static/404.html`처럼 하위 디렉터리에 둔다. `_redirects`의 `/* /index.html 200`은 자동 폴백을 대신하는 장치가 아니라 명시적 안전장치로만 두고, 실제 동작은 배포 후 딥링크로 확인한다(DEP-05).

### 4.2 저장소 구조 (pnpm + uv)

```
commerce-one/
├─ pnpm-workspace.yaml          # 워크스페이스 멤버는 apps/web 하나
├─ package.json                 # 공통 스크립트: gen:api · typecheck · lint · test
├─ tsconfig.base.json
├─ openapi.json                 # apps/api가 생성한 OpenAPI 3.1 스키마(커밋 대상)
├─ apps/
│  ├─ web/     # React + Vite + TypeScript + Tailwind CSS + shadcn/ui (pnpm)
│  │  └─ src/api/schema.d.ts    # openapi-typescript 생성물(커밋 대상)
│  └─ api/     # Python 3.12 + FastAPI + Pydantic v2 + SQLAlchemy 2.0(async) + Alembic (uv)
│     ├─ pyproject.toml · uv.lock
│     ├─ alembic/               # 마이그레이션 리비전
│     ├─ scripts/export_openapi.py   # openapi.json 결정적 출력
│     └─ app/                   # main.py · api/ · services/ · repos/ · gateways/ · llm/ · worker/
└─ (packages/ 없음)             # 타입 공유는 openapi.json + 생성 타입으로 대체
```

| 경로 | 스택 | 책임 | 배포 |
|---|---|---|---|
| `apps/web` | React + Vite + TypeScript + Tailwind CSS + `shadcn/ui` | 관리자 백오피스: 상품 선택·diff·승인·롤백, 답글 승인, 사용량·원가 화면. 서버 비밀키를 갖지 않고 `apps/api`만 호출한다 | Cloudflare Pages |
| `apps/api` | Python 3.12+ + **FastAPI** + Pydantic v2 + SQLAlchemy 2.0(async) + **Alembic** | REST API `/api/v1/...`, 카페24 OAuth 콜백·Webhook 수신, 인앱결제 검증, `jobs`를 소비하는 백그라운드 워커 루프(asyncio 태스크) | Railway |
| `openapi.json` · `apps/web/src/api/schema.d.ts` | FastAPI 생성 OpenAPI 3.1 + `openapi-typescript` | 요청·응답 타입, 상태·에러 코드 열거형의 프론트 사본. **손으로 쓰지 않는다.** `apps/api`의 Pydantic 모델에서 생성한다 | — (생성물, 커밋) |

- 의존 규칙: `apps/web`은 생성 타입(`src/api/schema.d.ts`)만 쓴다. `apps/web`이 `apps/api` 코드를 import하지 않고, `apps/api`가 `apps/web`을 알지 못한다. 계약은 `apps/api`의 Pydantic 모델에서만 바뀌고 `openapi.json`·생성 타입은 그 결과다.
- 타입 동기화: `uv run python scripts/export_openapi.py`(정렬 고정으로 결정적 출력) → `openapi-typescript openapi.json -o apps/web/src/api/schema.d.ts`. 루트 `pnpm gen:api`가 둘을 순서대로 실행한다. 생성물 두 개는 커밋하고, CI에서 재생성 후 `git diff --exit-code`로 드리프트를 막는다 **[가설: CI 구성]**.
- 커밋 전 검증: 프론트 `pnpm typecheck`(`tsc --noEmit`)·`pnpm lint`·`pnpm test`, 백엔드 `uv run pyright`·`uv run ruff check`·`uv run ruff format --check`·`uv run pytest`. 루트 스크립트로 네 가지를 한 번에 돌리고, 같은 명령을 GitHub Actions에서 한 번 더 돌린다 **[가설]**.
- ORM은 **SQLAlchemy 2.0(async) + Alembic**으로 확정한다(2026-12-10, OD-12 종결). `DeclarativeBase` 모델이 테이블 정의·마이그레이션·타입의 단일 소스가 되고, 배포는 `alembic upgrade head` 한 단계다. 드라이버는 `psycopg[binary]` 하나로 가고(`postgresql+psycopg` — 앱은 async 엔진, Alembic은 같은 URL의 sync 엔진), 처리량이 필요한 곳에만 `asyncpg`를 대안으로 둔다. 타입 체커는 **pyright**를 쓰고 mypy는 대안으로만 남긴다.

### 4.3 백엔드 내부 레이어 (모듈러 모놀리스)

v1은 서비스를 쪼개지 않는다. `apps/api` 한 프로세스 안에서 모듈 경계만 지킨다.

| 레이어 | 책임 |
|---|---|
| **Auth & Tenant** | 카페24 OAuth 콜백, `mall_id` 기반 멀티테넌트 격리, 운영자 세션(4.5), 토큰 AES-256-GCM 암호화 저장(Python `cryptography`), 만료 10분 전 선제 갱신(테넌트 단위 락, `pg_advisory_lock`) |
| **Cafe24 Gateway** | Admin API 클라이언트(타임아웃·`X-Api-Call-Limit` 기록), 테넌트별 Leaky Bucket 큐(**초당 2회**, 429 지수 백오프 1s→2s→4s, 실패 시 `deferred`), Webhook 수신·`event_no` 멱등 처리 |
| **AI Agent Core** | 프롬프트 조립, **Pydantic v2 구조화 출력** 검증(모델 → JSON Schema로 변환해 전달), 금지어·HTML 허용 태그 검사, LLM 공급자 어댑터(4.8)로 **OpenCode Go** 호출, `llm_calls`에 토큰·`allowance_usd`·`billing_source` 기록, 상점별 크레딧 **예약→확정/해제**(3.5) |
| **도메인 모듈** | `seo`(F1: 스냅샷→draft→승인→publisher→재조회 대조→롤백), `cs-reply`(F2: 미답변 수집→초안→승인 게시→중복 방지). v2 확장 시 `widget` 모듈만 추가 |
| **Job Queue** | Railway PostgreSQL `jobs`·`job_items` 테이블 + `FOR UPDATE SKIP LOCKED`. 워커 루프(asyncio 태스크)가 폴링해 처리하고, Redis·BullMQ·Celery는 v1에 도입하지 않는다. 취소(`canceling`/`canceled`)와 고아 작업 회수 규칙은 4.4 |

- 호출 방향: `router`(FastAPI 의존성 + Pydantic 검증) → `service`(도메인 로직) → `repo`(테넌트 스코프, `AsyncSession`) → `gateway`(외부 API). AI Core는 카페24 Gateway를 직접 부르지 않는다. 카페24로 나가는 쓰기는 승인된 페이로드만 다루는 `publisher`를 통해서만 큐에 들어간다.
- 워커는 같은 컨테이너에서 `asyncio` 루프로 돌리되 `SIGTERM`(Uvicorn 종료 신호)에서 `lifespan` 종료 훅이 새 항목을 집지 않고 현재 항목을 마치거나 `job_items`에 `running`으로 남긴 뒤 종료한다(Railway 재배포 시 중복 게시 방지). 강제 종료로 남은 고아 작업은 4.4의 회수 규칙이 되살린다. 대기 작업이 밀리면 워커만 별도 Railway 서비스로 분리한다 **[가설]**.
- 동시성: 테넌트 단위 락은 `pg_advisory_lock`, 작업 단위 중복은 `jobs`의 유니크 키(`tenant_id`, `kind`, `dedupe_key`)로 막는다.
- LLM 호출은 `LlmProvider` Protocol(4.8.4)만 통한다. 도메인 모듈과 프롬프트 코드는 `openai` SDK를 직접 import하지 않으므로, 공급자를 종량제로 바꾸는 일은 환경변수 교체와 재배포로 끝난다.
- **재시도는 한 계층에서만 한다.** OpenAI Python SDK 클라이언트는 `AsyncOpenAI(max_retries=0)`로 만들고, 업무 재시도는 `jobs`·`job_items` 단위에서만 한다(재시도 시 같은 `session_id`·같은 `job_item_id` 재사용). SDK 기본 재시도와 업무 재시도가 겹치면 같은 요청이 두 번 나가 크레딧과 공급자 비용이 두 번 잡힌다.

### 4.4 데이터 계층 (최소 테이블 · 테넌트 격리)

| 테이블 | 핵심 컬럼 | 불변식 |
|---|---|---|
| `tenants` | id, mall_id, shop_no, status, plan, trial_ends_at | mall_id 유니크 |
| `installations` | tenant_id, scopes[], installed_at, revoked_at | 활성 1건만 |
| `oauth_tokens` | tenant_id, access_enc, refresh_enc, expires_at, refresh_expires_at, version | 암호화 저장, 회전 시 version 증가 |
| `operators` | id, tenant_id, email, status, last_login_at | 이메일 유니크, 테넌트당 1명으로 시작 |
| `product_snapshots` | tenant_id, product_no, raw_before(jsonb), hash, taken_at | 반영 전 1건 필수 |
| `drafts` | tenant_id, target_type, target_id, payload(jsonb), version, status | status: draft/approved/published/discarded. 필드 저장마다 version+1, 승인은 `expectedVersion` 일치 필수 |
| `publish_log` | tenant_id, batch_id, draft_id, target_type, target_id, field, before_value, before_hash, after_value, after_hash, result, attempted_at, verified_at | 배치·상품·필드 단위 1행. result: pending/success/failed/unknown. 롤백은 현재 값이 `after_value`와 같은 필드만 복원 |
| `board_items` | tenant_id, board_no, article_no, product_no, reply_status, fetched_at | (tenant, board_no, article_no) 유니크 |
| `board_snapshots` | tenant_id, board_no, article_no, raw_before(jsonb), hash, taken_at | 답글 게시 전 1건 필수 |
| `reply_log` | tenant_id, board_no, article_no, draft_hash, posted_at, verified_at | (tenant_id, board_no, article_no, draft_hash) 유니크 |
| `usage_ledger` | tenant_id, period, metric, units, state, job_item_id, cost_krw, created_at, settled_at | (tenant_id, job_item_id) 유니크. state: reserved/committed/released. 잔여 = 한도 − (committed + reserved) |
| `llm_calls` | tenant_id, feature, model, input_tokens, output_tokens, allowance_usd, billing_source, cost_krw, session_id | 요청 ID 유니크 |
| `llm_usage_snapshots` | provider, rolling(jsonb), weekly(jsonb), monthly(jsonb), taken_at | 공급자 단위 스냅샷(테넌트 무관), 10분 1건 |
| `jobs` | id, tenant_id, kind, payload(jsonb), status, run_at, attempts, locked_at, heartbeat_at, cancel_requested_at, last_error, dedupe_key | status: queued/running/done/failed/deferred/canceling/canceled |
| `job_items` | id, job_id, tenant_id, item_key, ord, status, attempts, result(jsonb), locked_at, updated_at | (job_id, item_key) 유니크. status: pending/running/done/failed/skipped. 항목별 진행·재시도 단위 |
| `webhook_events` | event_no, mall_id, payload, received_at, processed_at | event_no 유니크 |

테넌트 격리 규칙:

1. **1차(필수)**: 모든 쿼리는 `tenant_id` 조건을 자동 주입하는 테넌트 스코프 리포지토리를 통해서만 실행한다. 도메인 코드는 `AsyncSession`을 직접 받지 않고(세션 소유는 리포지토리·유닛오브워크), 서비스에서 `select()`를 직접 조립하지 않는다. 요청 컨텍스트의 테넌트는 세션에서 확정하고, 쿼리 파라미터로 받은 `mall_id`를 신뢰하지 않는다.
2. **2차(후속)**: Postgres RLS를 켜고 `app.current_tenant` 세션 변수로 정책을 건다(`tenant_id = current_setting('app.current_tenant')::uuid`). 워커는 서비스 롤로 동작한다. v1 착수 시점에는 스키마만 잡아 두고, HAAR 실사용 이후 적용 시점을 정한다 **[가설] / OD-13**.
3. 마이그레이션은 Alembic 리비전으로만 수행한다(`alembic revision --autogenerate` 결과를 검토해 커밋하고, 배포는 `alembic upgrade head`). 스냅샷 90일 보존은 파티셔닝 없이 `taken_at` 인덱스 + 정리 배치로 처리하고, DB 자체 백업 정책은 Railway 설정에서 별도로 확인한다 **[검증]**.

### 4.4.1 작업 취소 · 고아 회수 · 복구

**취소 경계**

| 상태 | 의미 | 하는 일 |
|---|---|---|
| `cancel_requested_at` 기록 | 운영자가 [작업 취소]를 누름 | 남은 `pending` 항목을 `skipped`로 바꾸고 `jobs.status='canceling'` |
| `canceling` | 취소 처리 중 | 이미 LLM·카페24로 나간 요청은 되돌리지 않고, 남은 `pending` 항목만 시작하지 않는다 |
| `canceled` | 남은 `pending` 0 | `running` 항목이 끝나면 종료. 완료·실패·불명 항목은 결과대로 남긴다 |

- 이미 외부 API로 보낸 요청은 **취소할 수 없다**. 취소는 "앞으로 보내지 않는다"는 뜻이고, 나간 요청의 결과는 재조회로 확정한다(`publish_log.result='unknown'` → 재대조).
- 취소된 작업도 `job_items`의 완료 항목 기록을 유지해 이력·롤백 근거를 남긴다.

**고아 작업 회수**

1. 워커는 항목을 집을 때 `job_items.status='running'`·`locked_at=now()`를 쓰고 30초마다 `heartbeat_at`을 갱신한다 **[가설: 값]**.
2. `heartbeat_at`이 5분 넘게 갱신되지 않은 `running` 항목은 고아로 보고 회수한다(워커 강제 종료·컨테이너 재배포) **[가설: 5분]**. 다만 **외부로 나간 흔적이 있는 항목은 자동 재전송하지 않고** `unknown`으로 남겨 재조회 후 판정한다(중복 게시·중복 과금 방지).
3. 나가지 않은 항목은 `pending`으로 되돌리고 `attempts`를 늘려 재처리한다(최대 3회, 이후 `failed`) **[가설: 3회]**.
4. 작업이 `canceling`이면 회수 후에도 `skipped`로 끝낸다.

**복구(재시작·재로그인)**

- `GET /api/v1/jobs?status=queued|running|deferred`로 진행 중·보류 작업과 `deferredUntil`, 보류 사유를 그대로 돌려준다. 화면은 새로고침·재로그인 뒤 트레이와 패널에 같은 작업을 다시 붙인다.
- 항목별 진행 기록(`job_items`)이 있으므로 이미 `done`인 항목은 다시 실행하지 않고 **재차감도 하지 않는다**(`usage_ledger`의 `job_item_id` 멱등).

### 4.5 운영자 인증 · 세션

- **로그인 없이 열려야 하는 경로를 따로 둔다.** `/install/return`(OAuth 복귀), `/login`(매직링크 요청), `/auth/verify`(매직링크 검증), `/uninstalled`(삭제 안내)와 대응 API `POST /api/v1/auth/magic-link`, `GET /api/v1/auth/verify`, `POST /api/v1/cafe24/callback`·`/api/v1/cafe24/webhook`(서명 검증)는 세션을 요구하지 않는다. 그 밖의 `/api/v1/*`는 전부 세션 필수다. 쿠키 없는 신규 브라우저에서 설치 → 이메일 입력 → 메일 링크 → 첫 로그인까지 끝나고, 앱 삭제 안내는 세션이 폐기된 뒤에도 열린다.
- `/install/return`은 OAuth `state`를 담는 단기 세션만 쓰고 운영자 로그인 세션을 요구하지 않는다. 콜백에서 세션이 없어도 `state`는 쿠키·서명 토큰으로 1회 검증한다.
- 운영자 계정은 카페24 앱 설치 직후 이메일 1개로 생성한다(테넌트당 운영자 1명, 다계정은 v2). 카페24 계정 비밀번호는 받지 않는다.
- 로그인은 **이메일 매직링크**(1회용 토큰 15분) + 서명 세션 쿠키(`itsdangerous.URLSafeTimedSerializer`로 서명, `Response.set_cookie(..., samesite="lax")`로 발급) **[가설]**. 쿠키 속성은 `Domain=.<도메인>; Path=/; HttpOnly; Secure; SameSite=Lax`로 고정한다(4.1의 커스텀 도메인 전제). 세션 유지의 조건은 `admin.<도메인>`·`api.<도메인>`이 같은 사이트인 것과 `credentials: 'include'`이며, `Domain=.<도메인>`은 서브도메인 간에 같은 세션 쿠키를 쓰겠다는 선언이다. 세션은 DB `sessions` 대신 서명된 쿠키 + `operators.last_login_at`으로 시작하고, 필요해지면 서버 세션 테이블을 추가한다.
- 로그아웃·재인증·앱 삭제 Webhook 처리 시 세션 쿠키를 같은 속성(`Domain=.<도메인>; Path=/`)으로 만료(`Max-Age=0`)시킨다. 속성이 다르면 브라우저에 이전 쿠키가 남는다.
- **앱 삭제 Webhook(90077)** 수신 시 해당 테넌트의 세션·토큰을 폐기하고 예약 작업을 취소한다(3.1-6). **구독 만료는 세션·토큰을 폐기하지 않는다.** 설치가 남아 있는 동안 이력 조회·이미 만든 초안의 게시·수동 답글·롤백을 계속 쓸 수 있어야 한다(3.1 상태별 권한표).

### 4.6 배포 · 환경변수 · 시크릿

| 대상 | 빌드 | 실행·출력 | 환경변수 |
|---|---|---|---|
| `apps/web` (Cloudflare Pages) | `pnpm --filter web build` | 출력 디렉터리 `apps/web/dist` | `VITE_API_BASE_URL` (공개 값만) |
| `apps/api` (Railway) | `uv sync --frozen --no-dev`(파이썬 버전은 `.python-version`) | `uv run uvicorn app.main:app --host 0.0.0.0 --port $PORT`, 마이그레이션은 배포 시 `uv run alembic upgrade head` | `DATABASE_URL`, `CAFE24_CLIENT_ID`, `CAFE24_CLIENT_SECRET`, `TOKEN_ENC_KEY`(32바이트), `SESSION_SECRET`, `LLM_PROVIDER`(기본 `opencode-go`), `OPENCODE_GO_API_KEY`, `LLM_BASE_URL`·`LLM_API_KEY`(선택: 설정 시 우선), `LLM_MODEL_DRAFT`, `LLM_MODEL_REVIEW`, `APP_BASE_URL`, `WEB_ORIGIN`, `COOKIE_DOMAIN`(예: `.commerceone.kr`), `WORKER_ENABLED` |

- **도메인 연결은 배포 전에 끝낸다.** Cloudflare Pages 커스텀 도메인 `admin.<도메인>`, Railway 커스텀 도메인 `api.<도메인>`을 붙이고 `WEB_ORIGIN=https://admin.<도메인>`, `APP_BASE_URL=https://api.<도메인>`, `COOKIE_DOMAIN=.<도메인>` 세 값을 함께 설정한다. 같은 eTLD+1의 서브도메인이 아니면 `SameSite=Lax` 세션 쿠키가 API 요청에 실리지 않아 로그인이 유지되지 않는다(4.1).
- 기동 시(FastAPI `lifespan`) `WEB_ORIGIN`과 `COOKIE_DOMAIN`의 eTLD+1이 일치하는지 검증하고, 불일치면 `RuntimeError`로 기동을 실패시킨다 **[가설: 구현 방식]**. 이 값은 모든 요청의 인증을 깨뜨리므로 기능 단위 격리로 완화하지 않는다(AI 기능만 막는 아래 규칙과 구분한다). 조용한 폴백을 두지 않는다.
- 커스텀 도메인 연결 전 임시 검증은 4.1의 Pages Functions `/api/*` Same-Origin 프록시로만 한다. 이때는 `WEB_ORIGIN`이 `https://<pages-project>.pages.dev`이고 세션 쿠키는 host-only(`Domain` 생략)로 발급하며, `COOKIE_DOMAIN`을 비워 둔다.
- 배포 순서: `uv run alembic upgrade head` → `api` → `web`. 마이그레이션이 실패하면 web은 이전 빌드 그대로 둔다.
- LLM 기본값은 `LLM_PROVIDER=opencode-go` + `OPENCODE_GO_API_KEY`다. `LLM_BASE_URL`과 `LLM_API_KEY`를 **둘 다** 설정하면 그 값이 우선하고, 공식 종량제(`https://opencode.ai/inference`)로 전환할 때는 이 두 값과 모델 변수만 교체한다(4.8.4).
- 모델 ID(`LLM_MODEL_DRAFT`·`LLM_MODEL_REVIEW`)는 배포 시 고정하고, 기동할 때(`lifespan`이 띄우는 백그라운드 태스크) `GET /v1/models`와 자격 프로브로 확인한다. **검증 실패는 API 서버 기동 실패가 아니라 AI 기능만 `DEGRADED`/`AI_UNAVAILABLE`로 격리**한다(4.8.6). 모델이 목록에 없거나 공급자에 닿지 않아도 조회·승인된 게시·롤백·수동 답글은 그대로 동작하고, 신규 생성·검수만 막힌다. 조용한 모델 폴백은 두지 않는다(문안 품질이 모델별로 흔들리는 것을 막는다). 원인은 기동 로그와 화면 배너에 남긴다.
- 시크릿은 Railway 변수·Pages 환경변수에만 두고 저장소에 커밋하지 않는다. `apps/web` 번들에는 `VITE_` 접두사 값만 들어가며, 카페24 client_secret·LLM 키는 절대 넣지 않는다.
- 설정은 `pydantic-settings`(`BaseSettings`)로 환경변수에서 읽고, 기동 시 필수 값 누락·형 변환 실패를 기동 실패로 처리한다 **[가설: 구현 방식]**.
- 관측은 구조화 JSON 로그(`structlog`)와 요청 ID 전파(`X-Request-ID` 미들웨어)로 하고, `llm_calls`·`publish_log`·`jobs`는 화면에서 집게한다. 별도 APM은 v1에 두지 않는다.

배포 통과 기준 (D0~D2 완료 판정):

| ID | 확인 | 방법 | 합격 기준 |
|---|---|---|---|
| DEP-01 | 커스텀 도메인 연결 | `https://admin.<도메인>`, `https://api.<도메인>` 접속 | 두 주소 모두 인증서 오류 없이 응답 |
| DEP-02 | 세션 쿠키 속성 | 매직링크 로그인 응답의 `Set-Cookie` 확인 | `Domain=.<도메인>`·`Path=/`·`HttpOnly`·`Secure`·`SameSite=Lax` |
| DEP-03 | **로그인 후 새로고침** | **실제 배포 주소에서 매직링크 로그인 직후 새로고침(F5)·새 탭 열기** | **인증된 상품 목록(동기화한 테스트몰)이 정상 조회된다(401·재로그인 없음)** |
| DEP-04 | 교차 오리진 자격 증명 | 브라우저 개발자도구 Network | `/api/v1/*` 요청에 `Cookie` 헤더 존재, 응답 `Access-Control-Allow-Origin: https://admin.<도메인>` + `Access-Control-Allow-Credentials: true` |
| DEP-05 | SPA 딥링크 | `/seo/history` 직접 열기·새로고침 | 200(404 아님). 루트 `404.html`을 두지 않았으므로 Pages의 SPA 폴백(루트 `index.html`)이 동작한다 **[확인]** |

- DEP-01·02는 D0에서 확인한다. DEP-03은 세션 발급(매직링크 로그인)과 상품 동기화가 둘 다 끝나야 성립하므로, D1에서는 새로고침 후 `GET /api/v1/me`가 200인지로 세션 유지만 확인하고 **상품 목록까지 포함한 최종 판정은 동기화가 끝난 D2에 받는다**(이후 배포마다 재확인). DEP-04도 D1. DEP-03이 실패하면 기본 주소(`*.pages.dev`·`*.up.railway.app`)로 돌아가지 않고 도메인 구성을 고친다.

### 4.7 이 조합을 고른 이유 (대안 비교)

**2026-12-10 변경 기록**: 백엔드를 Node.js/Fastify/TypeScript에서 **Python 3.12+ / FastAPI**로 바꿨다. 처음 TypeScript를 고른 이유는 ① `tsc`로 코딩 에이전트가 타입 오류를 스스로 잡는다는 점, ② 프론트와 언어를 하나로 줄인다는 점이었다. ②를 포기한 대신 ①은 `pyright`와 생성 타입 드리프트 CI로, 계약 단일 소스는 FastAPI의 OpenAPI 자동 생성으로 옮겨 같은 수준의 기계 검증을 유지한다(4.2). 프론트엔드는 React + Vite + TypeScript 그대로이고, 호스팅·DB·LLM 구성도 바뀌지 않는다.

| 항목 | 확정안 (Cloudflare Pages + Railway + Python/FastAPI) | 대안 (Next.js 단일 앱 + Vercel + Supabase) |
|---|---|---|
| 긴 작업 | 컨테이너에서 제한 없이 실행, 워커가 이어받음 | 함수 실행 시간 상한에 걸려 배치를 쪼개야 함 |
| 상업 이용 | 무료 플랜에 상업 제한 조항 없음 **[확인]** | Hobby는 비상업 한정 **[검증]**, 상업은 유료 전환 |
| 타입 공유 | `apps/api` Pydantic 모델 → `openapi.json` → `openapi-typescript` 생성 타입(web) | 한 프로젝트라 공유는 쉽지만 서버/클라이언트 경계가 흐려짐 |
| 백엔드 언어 | Python 3.12(AI·에이전트 생태계와 목표 포지션 스택에 맞춤) | TypeScript 단일 언어(언어 하나로 끝) |
| 테넌트 격리 | 애플리케이션 스코프 + (후속) RLS | RLS 기본 제공, 대신 DB 벤더 종속 |
| 관리 포인트 | Pages + Railway 2곳 | Vercel + Supabase 2곳 (동일) |

v1에서 **도입하지 않는 것**: Redis·BullMQ, Docker 오케스트레이션(K8s), GraphQL, 마이크로서비스, Cloudflare Workers(프론트는 정적 SPA로 충분), 자동 배포 파이프라인 고도화.

### 4.8 LLM 연동 명세 — OpenCode Go

v1의 LLM 호출은 **OpenCode Go** 구독을 기본 공급자로 둔다. 정지원 님이 이용약관과 한도 리스크를 확인한 뒤 정한 사항이다. 아래 값은 OpenCode 공식 문서에서 확인한 값이다.

#### 4.8.1 엔드포인트 · 인증

| 항목 | 값 | 근거 |
|---|---|---|
| Base URL (Go) | `https://opencode.ai/inference/go` | **[확인]** |
| Chat Completions | `POST https://opencode.ai/inference/go/openai/v1/chat/completions` | **[확인]** |
| 모델 목록 | `GET https://opencode.ai/inference/go/v1/models` | **[확인]** |
| 사용량 | `GET https://opencode.ai/inference/go/v1/usage` | **[확인]** |
| 인증 | `Authorization: Bearer {OpenCode API key}` (개인 API 키 또는 서비스 계정 키) | **[확인]** |
| 세션 헤더 | `x-opencode-session: {대화별 고정 ID}`. **Go는 이 헤더를 요구**하며, 세션 ID를 보내지 않는 앱은 Go 모델을 쓸 수 없다 | **[확인]** |
| User-Agent | SDK 기본값 대신 자체 UA(예: `commerce-one/1.0`) | **[확인: Go 문서의 클라이언트 요구사항]** |

- 클라이언트: OpenAI 공식 Python SDK(`openai`)의 `AsyncOpenAI(base_url="https://opencode.ai/inference/go/openai/v1", max_retries=0)`를 쓴다. SDK가 `/chat/completions`를 붙이므로 `base_url`은 위 값으로 두고, 세션 헤더는 요청마다 `extra_headers={"x-opencode-session": session_id}`로 싣는다.
- 같은 Go 구독이 OpenAI Responses(`/openai/v1/responses`), Anthropic Messages(`/anthropic/v1/messages`), Gemini(`/google/v1beta/...`)도 제공하지만 **[확인]**, v1은 Chat Completions 한 경로만 쓴다. 모델을 바꿔도 요청 형식이 그대로이고 Pydantic 구조화 출력 검증을 한 곳에서 하기 위해서다.
- 무료 티어 모델은 OpenCode 밖의 클라이언트에서 HTTP `403`이다 **[확인]**. Go 키로도 무료 모델은 쓸 수 없으므로 서버 후보에서 제외한다.
- Go 구독이 없는 키는 `403` + `EntitlementError`("OpenCode Go subscription required.")를 받는다 **[확인]**. 기동 시 프로브 1회로 이 응답을 확인하고, 403이면 설정 오류로 로그를 남기고 **신규 생성·검수만 `AI_UNAVAILABLE`로 막는다**. 서버는 계속 기동하며 조회·승인된 게시·롤백·수동 답글은 정상 동작한다 **[가설: 구현 방식]**(4.6·4.8.6).

#### 4.8.2 모델 선택

- 모델 ID는 부팅 시 `GET /v1/models` 응답으로 검증한다. 응답은 OpenAI 목록 형식(`data[].id`)이고, Go 모델에는 `go.monthly_usage`(플랜별 월 한도 USD), `go.training`(요청 데이터 학습 여부), `go.zdr`(데이터 미보관 여부), `go.limited_regions`가 함께 온다 **[확인]**.
- v1 기본값: 초안 생성은 월 한도가 크고 토큰 단가가 낮은 모델, 검수는 상위 모델 1회(3.6). 문서가 Chat Completions 예시로 드는 모델은 `kimi-k3`, `glm-5.3`, `minimax-m3` 등이다 **[확인: 예시일 뿐 권장 순위가 아니다]**. 실제 선택은 HAAR 상품 20건 품질 비교 후 확정한다 **[검증]**.
- `go.training`이 `true`인 모델은 판매자 상품 데이터를 넣지 않는다. v1은 `training=false`, `zdr=true`인 모델만 허용한다 **[가설: 데이터 정책]**.
- 모델 목록에서 빠진(디프리케이트) 모델을 참조하면 호출이 실패하므로, 부팅 검증에서 없으면 그 모델을 쓰는 기능(생성·검수)만 `DEGRADED`로 격리한다. 존재하는 다른 모델로 조용히 대체하지 않고, 전체 API 기동도 막지 않는다(4.6·4.8.6).

#### 4.8.3 사용량 · 한도 처리

- Go 한도 구조: **5시간 한도 = 월 한도의 20%**(첫 사용 시점부터 5시간), **주간 한도 = 월 한도의 50%**(월요일 00:00 UTC 리셋), 월 한도는 결제 주기 시작 시 리셋 **[확인]**. 모델을 바꿔도 같은 한도를 쓴다.
- `GET /v1/usage` 응답은 `usage.rolling`·`usage.weekly`·`usage.monthly` 각각에 `status`(`ok` 또는 `rate-limited`), `percent`(0~100 정수), `resetsAt`(ISO 8601)을 준다 **[확인]**.
- 서버 동작 **[가설: 임계값·주기]**:

| 조건 | 동작 |
|---|---|
| 워커가 10분 주기로 폴링 | `llm_usage_snapshots`에 저장, 화면에 5시간·주간·월 사용률 표시 |
| 어느 미터든 80% | 운영자 배너 + 경고 로그, 배치 크기 절반 |
| 어느 미터든 95% | 신규 생성 접수 중단(조회·게시·롤백은 유지) |
| `status=rate-limited` | 워커 일시정지, `jobs.run_at = resetsAt + 60초`, 운영자 알림 |
| 호출이 한도 초과로 실패 | 즉시 `GET /v1/usage` 1회 조회 후 위 규칙 적용 |

- `GET /v1/usage`는 Go·Go Plus에서 구독자 개인 키 또는 서비스 계정 키, Go Teams에서는 구성원 개인 키로 호출한다 **[확인]**. v1은 서비스 계정 키 1개를 쓴다 **[가설]**.
- 한도 소진 시 무료 모델로 대체하지 않는다. 판매자에게 보이는 문안 품질이 모델별로 흔들리지 않게 하려는 것이고, 재개는 `resetsAt` 기준이다.
- **어떤 한도 소진에서도 조회·승인된 게시·롤백·수동 답글은 계속 동작한다.** 막히는 것은 신규 AI 생성·검수뿐이다(3.6·4.8.6). 주간·월간 한도가 동시에 소진된 경우에도 같다.
- 재개 판정은 3개 미터를 모두 다시 읽는다. `rolling`만 회복되고 `weekly`·`monthly`가 `rate-limited`면 계속 중단 상태이고, 반대도 같다. **10분 폴링만으로는 5분 안의 회복을 보장하지 않으므로** `resetsAt` 경과 시점에 즉시 1회 재조회하는 타이머를 두고, 화면의 "5분 안에 정상 배지 복귀"는 이 즉시 재조회로 만족시킨다.
- Extra Usage(한도 초과분을 Console 크레딧에서 종량 과금) 토글은 **서버가 켜지 않는다**. 운영자가 콘솔에서만 결정한다 **[확인: 콘솔 설정 항목]**.
- 응답 메타데이터를 `llm_calls`에 그대로 저장한다 **[확인: 필드]**:

| 필드 | 의미 |
|---|---|
| `usage.opencode.allowance` | 이번 요청이 플랜 월 한도에 계상한 USD (Go 전용) |
| `usage.opencode.billing_source` | `free`·`balance`·`go`·`go-plus`·`byok` |
| `usage.opencode.list_cost` | 모델 정가 기준 USD(피크·장문맥 가산 포함) |
| `usage.opencode.tokens` | `input`(캐시 제외)·`output`(추론 포함)·`cache_read`·`cache_write_5m` 등 청구 토큰 |
| `usage.cost` | 실제 과금 USD. Go 한도 안과 무료 모델에서는 `0` |

- 스트리밍을 쓸 때는 `stream_options.include_usage`로 마지막 청크의 usage를 받아 기록한다. 받지 않으면 원가가 비어 버린다 **[확인]**.
- 한도 소진 시의 HTTP 상태 코드는 문서에 명시가 없다(명시된 것은 `401` 무효 키, `403` 자격 없음). 429를 가정한 백오프를 두되, 1차 신호는 `/v1/usage`의 `rate-limited`로 삼는다 **[검증]**.

#### 4.8.4 어댑터 인터페이스

```
apps/api/app/llm/
├─ provider.py       # LlmProvider Protocol + 에러 타입(Entitlement·RateLimited·Timeout·InvalidOutput)
├─ opencode_go.py    # 기본 구현: base_url https://opencode.ai/inference/go/openai/v1, x-opencode-session, 자체 UA
├─ payg.py           # 전환용: base_url https://opencode.ai/inference, Go 전용 메타데이터 없는 응답도 처리
└─ factory.py        # LLM_PROVIDER 선택, 부팅 시 모델·자격 검증

class LlmProvider(Protocol):
    async def complete(
        self,
        *,
        model: str,                      # LLM_MODEL_DRAFT | LLM_MODEL_REVIEW
        messages: list[ChatMessage],
        response_schema: type[BaseModel] | None = None,   # Pydantic → JSON Schema 변환 후 전달
        session_id: str,                 # 대화 단위 고정: x-opencode-session
        timeout_s: float,
    ) -> LlmResult: ...                  # json: BaseModel | None, usage: LlmUsage, request_id: str

    async def list_models(self) -> list[ModelInfo]: ...

    async def get_usage(self) -> UsageMeters | None: ...   # 종량제는 미터가 없어 None


class LlmUsage(BaseModel):
    input_tokens: int
    output_tokens: int
    allowance_usd: Decimal   # usage.opencode.allowance
    billing_source: str      # free·balance·go·go-plus·byok
    cost_usd: Decimal        # usage.cost (Go 한도 안에서는 0)
    request_id: str
```

- 도메인 모듈과 프롬프트 코드는 `openai` 패키지를 직접 import하지 않고 `LlmProvider`만 주입받는다(FastAPI `Depends`로 주입). 공급자 교체는 `LLM_PROVIDER`·`LLM_BASE_URL`·`LLM_API_KEY`·모델 변수 변경과 재배포로 끝난다(4.6).
- **종량제 어댑터(`payg.py`)는 Go 전용 필드가 없는 일반 OpenAI 호환 응답도 정상 처리해야 한다.** `usage.opencode`가 없으면 `allowance_usd=0`·`billing_source='payg'`로 기록하고 `cost_usd=usage.cost`를 그대로 원가로 쓴다(배분식 3.6을 적용하지 않는다). `usage.cost`도 없으면 0으로 두고 `llm_calls`에 "원가 미제공"을 남긴다.
- `get_usage()`는 Go 전용이다. 종량제에서는 `None`을 돌려주고 화면(PRODUCT_PLAN §5-1)은 Go 미터 카드를 숨긴다. 3개 미터가 일부만 오는 경우 받은 것만 표시하고 **없는 미터를 0%로 그리지 않는다**.
- `list_models()`는 `go.*` 필드가 없는 응답을 그대로 모델 목록으로 쓴다(필드는 선택).
- `session_id`는 기능 호출 단위(상품 1건 초안, 게시물 1건 답글)마다 새 UUID(`uuid4()`)를 만들고, 재시도에서는 같은 값을 재사용한다. 이 값이 없으면 Go가 요청을 거부하므로 `complete()`의 필수 키워드 인자로 둔다.
- 에러 처리: `Entitlement`(403)는 재시도 없이 그 기능을 잠그고 운영자에게 알린다. `RateLimited`는 4.8.3 규칙을 따르고, `Timeout`은 1회 재시도한 뒤 `jobs.failed`로 끝내며, `InvalidOutput`(Pydantic 검증 실패)은 한 번 다시 생성한 뒤 실패로 처리한다. 모두 `LlmError` 계열 예외로 올려 서비스 계층에서 분기한다.

#### 4.8.5 약관과 사용 범위 — 확인한 사실

- OpenCode 이용약관(2026-11-25 발효)의 해당 문구 **[확인]**:
  - 본문: "You will only use the Services for your own internal use, and not on behalf of or for the benefit of any third party"
  - 제한 14항: "resells, sublicenses, or otherwise makes the Services, or any account, API key, credentials, or Credits, available to any third party, except as expressly approved by OpenCode in writing."
- Go 사용 범위 안내 **[확인]**: "OpenCode Go is designed for OpenCode and other coding agents that produce similar types of requests. Traffic is monitored for abuse that degrades the experience for other users." 클라이언트는 자체 User-Agent와 세션 ID를 보내야 한다(4.8.1).
- 정지원 님은 위 조항과 5시간·주간·월 한도 구조를 확인한 뒤 OpenCode Go 연동을 정했다. 조항 문구는 그대로 옮긴다.
- **[판단]** 조항의 "internal use / not on behalf of any third party" 문구와 "유사한 코딩 에이전트 트래픽" 전제는 여러 판매자의 데이터를 한 키로 처리해 앱스토어에 파는 구조와 맞지 않는다. 그래서 v1은 HAAR 자사몰 단일 테넌트 실사용으로만 검증하고, 외부 판매자(테스트몰 3~5곳)에게 열기 전에 공급자 서면 확인을 받거나 종량제(`https://opencode.ai/inference`)로 전환한다 — **OD-14**. 어댑터(4.8.4)는 이 전환을 환경변수 교체로 끝내기 위해 둔다.


#### 4.8.6 AI 장애 격리 (DEGRADED·AI_UNAVAILABLE)

AI 공급자 장애가 카페24 업무 전체를 막지 않게 **기능 단위로 격리**한다. 기동 시 `GET /v1/models`·자격 프로브가 실패해도 API 서버는 기동하고, 세션·조회·승인된 게시·롤백·수동 답글은 정상 동작한다.

| 상황 | 서버·워커 | 막히는 것 | 계속되는 것 |
|---|---|---|---|
| 기동 시 모델 목록 조회 실패·모델 없음 | 기동 성공, `aiStatus=DEGRADED` | 신규 생성·검수 | 조회, 승인된 게시, 롤백, 수동 답글, 이력 조회 |
| 자격 없음(403 Entitlement) | `aiStatus=AI_UNAVAILABLE` | 신규 생성·검수 | 위와 같음 |
| 한도 소진(`rate-limited`, 주간·월간 동시 포함) | 워커 일시정지, `jobs` `deferred` | 신규 생성·검수 | 위와 같음 |
| 공급자 타임아웃·5xx | 해당 항목만 실패 | 그 항목 재시도 | 위와 같음 |

- 상태는 `GET /api/v1/me`와 `/api/v1/usage/llm`에 `aiStatus`(`ok`/`degraded`/`unavailable`/`rate-limited`)·`reason`·`resetsAt`으로 노출하고, 화면은 전역 배너에 원인과 재개 시각을 적는다.
- 재개 시각에는 막힌 미터만이 아니라 `rolling`·`weekly`·`monthly`를 모두 재조회해 `ok`가 될 때 AI 기능을 다시 연다(4.8.3).
- 카페24 Gateway·`publisher`·세션 인증 경로는 AI 상태를 참조하지 않는다. 이 격리를 수용 기준으로 검증한다(5장 D9).

---

## 5. 2주 실행 마일스톤

전제: 1인 개발, 하루 6~8시간, HAAR 자사몰 테스트 설치 가능.

- 테스트 설치는 최대 5개 몰까지 가능하다 **[확인]**. 5개 이하 자사몰에서만 쓰는 앱은 심사 없이 운영할 수 있다는 안내가 2차 자료에 있으나 공식 문서에서 확인하지 못했다 **[검증: OD-11]**. 앱스토어 판매는 심사가 필요하다 **[확인]**.

### Week 1 — 연동과 F1

| 일 | 작업 | 완료 기준 |
|---|---|---|
| D0 | 저장소 초기화(`apps/web` pnpm + `apps/api` uv, 4.2), `uv run alembic upgrade head`와 `/health` 스텁, `openapi.json` 생성·`openapi-typescript` 연결, Railway(싱가포르) 프로젝트·PostgreSQL, Cloudflare Pages 프로젝트 생성, **커스텀 도메인 `admin.<도메인>`·`api.<도메인>` 연결·`COOKIE_DOMAIN` 설정** | `uv run pyright`·`uv run ruff check`·`uv run pytest`·`pnpm typecheck` 통과, `pnpm gen:api` 재생성 후 `git diff` 0, Railway·Pages에 빈 앱 첫 배포 성공(4.6), DEP-01·02 통과 |
| D1 | 개발자센터 앱 생성, redirect_uri·scope 등록, 테스트몰 설치, OAuth 콜백·토큰 저장·선제 갱신, 매직링크 세션 쿠키 | POI-01~03, **DEP-04 통과·새로고침 후 `/me` 200**, 토큰 만료 후 자동 갱신 확인 |
| D2 | 상품·SEO·태그 조회 동기화, 스냅샷 저장, `publisher` 골격 | POI-04, **DEP-03 통과**(로그인 후 새로고침해도 상품 목록 조회), 상품 3건 스냅샷 일치 |
| D3 | 필드 매핑 확정(부분 갱신 실험), SEO 쓰기, 상세설명 HTML 반영 | POI-05~07, HAAR 상품 1건 실제 반영 |
| D4 | OpenCode Go 연동(4.8: 엔드포인트·세션 헤더·모델 목록·`/v1/usage` 감시), LLM 초안 생성·자동 검증·diff 화면 | 상품 3건 초안 생성, 금지어·길이 검증 동작, 사용률이 화면에 표시 |
| D5 | 승인·배치 반영·재조회 대조·롤백, 감사 로그 | F1 수용 기준 6개 통과, HAAR에서 실사용 시작 |

### Week 2 — F2, 과금, 심사

| 일 | 작업 | 완료 기준 |
|---|---|---|
| D6 | 게시판·게시물 동기화, 미답변 목록, `board_no` 식별 | POI-08, 미답변 5건 표시 |
| D7 | 답글 방식 실측 확정, 초안·편집·게시·중복 방지 | POI-09, F2 수용 기준 6개 통과 |
| D8 | 사용량 원장·크레딧 화면·상한 알림 | 상품 1건·답글 1건 원가가 화면에 표시 |
| D9 | QA(권한 철회, 429, 토큰 만료, 롤백, **AI 격리: 모델 삭제·공급자 무응답·3개 미터 동시 소진 상태에서 조회·승인된 게시·롤백 동작**, 작업 취소·고아 회수, 수동 답글·크레딧 0 게시, 버전 충돌 409), 앱 소개·스크린샷·약관·개인정보 처리방침 초안 | P0 시나리오 통과 |
| D10 | 심사 제출 | 심사 요청 접수, 이후 코드 동결 **[검증: 심사 중 수정 불가]** |

- 심사 평균 영업일 3~5일 **[2차 자료]** → 공개 판매는 3주차 초를 예상한다. 지연을 v1 일정에 포함하지 않는다.
- 제출 후 수정이 필요하면 반려를 받은 뒤 고친다. 제출 전에 HAAR 실사용 로그와 스크린샷을 확보한다.
- 테스트성 앱은 자동 삭제 대상이므로 **[확인]** 앱 이름에 test·임시를 쓰지 않고, 생성 후 실제 API 호출 이력을 남긴다.

---

## 6. 열린 결정과 검증 과제

| ID | 항목 | 결정·확인 시점 | 담당 |
|---|---|---|---|
| OD-01 | v1 가격 9,900원 확정 | Week 2 원가 측정 후 | 대표 |
| OD-02 | 무료체험 기간(14일) | 심사 제출 전 | 대표 |
| OD-03 | 답글 게시 방식(문서 3경로 중) | POI-09 | 개발 |
| OD-04 | 상품 수정 API 부분 갱신 여부 | POI-05 | 개발 |
| OD-05 | SEO 필드명·길이 제한 | POI-06 | 개발 |
| OD-06 | 에디봇 상세설명 호환 | POI-07 | 개발 |
| OD-07 | 정산 주기 표기 확정 | 계약서 확인 | 대표 |
| OD-08 | v2 알림 기능의 수신 동의·발송 채널 | v2 착수 전 | 대표·법무 |
| OD-09 | 상세 카피 배포 형식(직접 반영 vs 복사용) | POI-07 결과 | 대표 |
| OD-10 | 앱 삭제 시 데이터 보존·파기 기간(30일 파기·90일 스냅샷 가설) | 심사 제출 전 | 대표 |
| OD-11 | 자사몰 전용(5몰 이하) 운영 시 심사 면제 여부 | 개발자센터 문의 | 개발 |
| OD-12 | ORM·마이그레이션 도구: **SQLAlchemy 2.0(async) + Alembic으로 종결(2026-12-10)**(6.1) | — | 개발 |
| OD-13 | Postgres RLS(2차 테넌트 격리) 적용 시점 | HAAR 실사용 2주 후 | 개발 |
| OD-14 | OpenCode Go 사용 범위(약관 내부용·코딩 에이전트 트래픽 전제) 공급자 확인, 또는 종량제 전환 시점 | 외부 테스트몰 3~5곳 개방 전 | 대표 |

### 6.1 2026-12-10 마무리된 결정: 백엔드 Python/FastAPI 전환

| 항목 | 결정 | 확인·남은 일 |
|---|---|---|
| 백엔드 언어·프레임워크 | Python **3.12+** / FastAPI(앱 팩토리 `create_app()`) | Railway가 Python 3.12 런타임과 `uv` 빌드를 지원하는지 D0 배포에서 확인 **[검증]** |
| 검증·직렬화 | Pydantic v2(`BaseModel`·`model_json_schema`) | — |
| ORM·마이그레이션 (OD-12) | SQLAlchemy 2.0 async + Alembic | `psycopg[binary]` 단일 드라이버(`postgresql+psycopg`; 앱은 async, Alembic은 sync), `asyncpg`는 대안 |
| 의존성·실행 | `uv`(`pyproject.toml`·`uv.lock`·`.python-version`)·`uv run uvicorn` | Railway 빌드 캐시에서 `uv sync --frozen` 동작 확인 **[검증]** |
| 린트·포맷 | `ruff`(`check`·`format`) | — |
| 타입 체크 | **pyright**(`pyrightconfig.json`, `basic`) | mypy는 대안으로만 남긴다 |
| 테스트 | `pytest` + `httpx.AsyncClient`(`ASGITransport`) + `pytest-asyncio` | 테스트 DB는 PostgreSQL 컨테이너 또는 임시 스키마 **[가설]** |
| 프론트-백 타입 | FastAPI `openapi.json` + `openapi-typescript`(4.2) | 생성물 커밋 + CI 드리프트 검사 **[가설]** |
| 바뀌지 않은 것 | 프론트(React + Vite + TypeScript, Cloudflare Pages), 호스팅(Railway 싱가포르), DB(PostgreSQL), LLM(OpenCode Go), 커스텀 도메인·`SameSite=Lax` 쿠키, 2~3장 계약, 리뷰 11건 반영 | — |

- 전환 이유는 목표 포지션이 **AI 네이티브·에이전트 백엔드**이고, LLM 호출과 구조화 출력, 에이전트 오케스트레이션 생태계가 Python에 있다는 점이다. 본업(Java/Spring)과 다른 두 번째 주력 언어를 실제 배포물로 증명하는 효과도 있다.
- 대가와 보완: 프론트(TypeScript)와 언어가 갈려 계약을 컴파일러 하나로 지킬 수 없다. 그래서 **생성 타입 + 두 타입 체커 + 드리프트 검사**(4.2)를 배포 게이트에 넣고, 세 가지 중 하나라도 CI에 없으면 이 스택을 쓰지 않는다.

---

## 7. 근거 자료

**카페24 공식**
- 개발자센터 FAQ (수익 배분 80/20, 테스트 설치 5개, 개인 개발자 개인정보 권한, 무료체험 권장): https://developers.cafe24.com/ko/cs/front/faq
- 개발자센터 이용약관 (수수료 20%, 정산, 180일 내 서비스 개시): https://developers.cafe24.com/ko/terms
- OAuth 2.0 인증 가이드 (토큰 2시간/14일, 코드 1분): https://apidocs.cafe24.com/docs/guide/oauth2-authentication
- API 쿼터 가이드 (10분 3,000회, 버킷 40·초당 2회, `X-Api-Call-Limit`): https://apidocs.cafe24.com/docs/guide/api-quota
- 상품 수정: https://apidocs.cafe24.com/docs/admin/put-products-by-product-no
- 상품 SEO 설정 수정: https://apidocs.cafe24.com/docs/admin/put-products-by-product-no-seo
- 게시물 목록 조회: https://apidocs.cafe24.com/docs/admin/get-boards-by-board-no-articles
- 게시물 등록: https://apidocs.cafe24.com/docs/admin/post-boards-by-board-no-articles
- 게시글 댓글 추가: https://apidocs.cafe24.com/docs/admin/post-boards-by-board-no-articles-by-article-no-comments
- 스크립트 등록(ScriptTag): https://apidocs.cafe24.com/docs/admin/post-scripttags

**인프라 제공사 공식 (4장)**
- Railway 리전 목록·식별자(Southeast Asia Singapore `asia-southeast1-eqsg3a`): https://docs.railway.com/deployments/regions
- Cloudflare Pages 한도(빌드·파일 수): https://developers.cloudflare.com/pages/platform/limits/
- Cloudflare Pages 서빙·SPA 폴백(루트 `index.html` 폴백, 루트 `404.html`이 있으면 비활성): https://developers.cloudflare.com/pages/configuration/serving-pages/
- Cloudflare Pages 요금(정적 자산 요청 무료·무제한): https://developers.cloudflare.com/pages/functions/pricing/
- Cloudflare R2 요금(10 GB-month 무료, 전송료 0원): https://developers.cloudflare.com/r2/pricing/

**백엔드 스택 공식 (4장, 2026-12-10)**
- FastAPI(앱·의존성 주입·OpenAPI 자동 생성): https://fastapi.tiangolo.com/
- Pydantic v2(`model_json_schema`): https://docs.pydantic.dev/latest/
- SQLAlchemy 2.0 asyncio(`AsyncSession`·async 엔진): https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html
- SQLAlchemy PostgreSQL 드라이버(`postgresql+psycopg`, 동기·비동기): https://docs.sqlalchemy.org/en/20/dialects/postgresql.html
- Alembic 마이그레이션: https://alembic.sqlalchemy.org/en/latest/
- uv(프로젝트·락파일): https://docs.astral.sh/uv/
- ruff(린트·포맷): https://docs.astral.sh/ruff/
- pyright(타입 체크): https://microsoft.github.io/pyright/
- openapi-typescript(OpenAPI → TS 타입): https://openapi-ts.dev/introduction

**LLM 공급사 공식 (OpenCode Go, 4.8)**
- Go 개요·요금·사용 범위·한도·`x-opencode-session`·사용량 API: https://opencode.ai/docs/console/go/
- 하네스 Base URL·API 경로·세션 헤더: https://opencode.ai/docs/console/harnesses/
- Inference API·응답 메타데이터(`opencode.allowance`·`billing_source`·`list_cost`): https://opencode.ai/docs/console/api/inference/
- 모델 목록 API(`go.monthly_usage`·`go.training`·`go.zdr`): https://opencode.ai/docs/console/api/models/
- 이용약관(2026-11-25 발효, 내부용·제3자 제공 제한): https://opencode.ai/legal/terms-of-service

**2차 자료(인용 시 재확인)**
- 심사 기간 평균 영업일 3~5일, 심사 중 수정 불가, 정산 거래일+40일: https://aiscope.co.kr/blog/cafe24-appstore-fees

### 변경이력

| 버전 | 날짜 | 변경 |
|---|---|---|
| 1.0 | 2026-11-29 | v1 Admin-Only 2기능 스펙, OAuth·POI·과금·원가 가드레일, 2주 마일스톤 최초 작성. PRD·REVIEW_PILOT은 변경하지 않음 |
| 1.1 | 2026-11-29 | 4장을 권장 스택(Next.js/Vercel/Supabase)에서 확정 아키텍처로 교체: Cloudflare Pages + Railway(싱가포르) + pnpm 모노레포(`apps/web`·`apps/api`·`packages/shared`) + Fastify/TypeScript/Prisma, 모듈러 모놀리스 내부 레이어, `jobs` 테이블 기반 워커, 테넌트 격리 규칙, 운영자 인증·배포·시크릿 절 추가. POI·가격 가설·카페24 제약은 그대로 유지 |
| 1.2 | 2026-11-29 | LLM 공급자를 OpenCode Go로 명시. 4.8 신설(`https://opencode.ai/inference/go` Base URL, `OPENCODE_GO_API_KEY`, Chat Completions 경로, `x-opencode-session` 필수, `/v1/models`·`/v1/usage`, 5시간 20%·주간 50%·월 한도와 `rate-limited` 처리, `opencode.allowance`·`billing_source` 기록, `LlmProvider` 어댑터와 종량제 전환 경로, 약관 문구 사실 기록). 3.6을 Go 정액 구독 기준 원가 배분식으로 개정, 4.3·4.4·4.6·5장 D4·6장 OD-14·7장 근거 갱신 |
| 1.3 | 2026-11-29 | 교차 리뷰 결함 2건 수정. ① `reply_log` 유니크 키에서 누락된 테넌트·게시판 스코프를 보완해 `(tenant_id, board_no, article_no, draft_hash)`로 정정(2.2·4.4), 테넌트 교차 충돌 금지와 재시도 멱등 처리를 F2에 명시하고 수용 기준에 교차 테넌트 테스트 추가. ② 4.1의 세션 쿠키 문장을 `admin.<도메인>`·`api.<도메인>` 커스텀 도메인 + `Domain=.<도메인>; SameSite=Lax; HttpOnly; Secure` 배포 필수 전제로 확정(기본 `*.pages.dev`·`*.up.railway.app` 조합은 불인정, 임시 검증은 Pages Functions `/api/*` Same-Origin 프록시), 4.5 쿠키 속성·만료, 4.6 `COOKIE_DOMAIN`·기동 검증·배포 통과 기준 DEP-01~05, 5장 D0·D1·D2 완료 기준 반영 |
| 1.4 | 2026-11-29 | 독립 리뷰 9건 반영. ① 4.5 비로그인 허용 경로(`/install/return`·`/login`·`/auth/verify`·`/uninstalled`와 대응 API) 명시 ② 2.0·2.1·2.2·4.4 `drafts.version`과 `expectedVersion` 승인, 409 `VERSION_CONFLICT` ③ 2.1·4.4 `publish_log` 필드 단위 `after_value`·부분 실패 재시도·`after_value` 일치 시만 복원(자동 복원 제거) ④ 3.1 상태별 권한표(구독 만료=토큰 유지·게시·롤백 허용, 앱 삭제=토큰 폐기·원격 롤백 불가) ⑤ 4.6·4.8.1·4.8.2·4.8.6 AI 장애 기능 격리(기동 fail-fast 완화, 3개 미터 재확인) ⑥ 3.5 크레딧 3단계 원장과 4.3 SDK `maxRetries: 0` ⑦ 4.4.1 작업 취소(`canceling`/`canceled`)·고아 회수·항목별 복구(`job_items`) ⑧ 2.2 수동 답글 `POST /api/v1/cs-reply/manual` ⑨ 4.8.4 종량제 어댑터 호환·4.1·DEP-05 Cloudflare Pages SPA 폴백 정정 |
| 1.5 | 2026-12-10 | 백엔드 스택을 Node.js/Fastify/TypeScript/Prisma에서 **Python 3.12+ / FastAPI + Pydantic v2 + SQLAlchemy 2.0(async) + Alembic + uv(ruff·pyright·pytest/httpx)**로 전환. 4장 도입부·4.1(런타임)·4.2(저장소 구조·타입 동기화·검증 명령·ORM 확정)·4.3(레이어·구조화 출력·SDK 재시도)·4.4(테넌트 스코프·마이그레이션)·4.5(서명 쿠키)·4.6(빌드·배포 순서·lifespan 검증·설정)·4.7(변경 기록·비교표)·4.8.1(SDK)·4.8.4(어댑터를 Python Protocol로)·5장 D0·6장 OD-12 종결과 6.1·7장 참고 링크 갱신. 프론트엔드·호스팅·DB·LLM·2~3장 계약·리뷰 11건 반영 사항은 변경 없음 |
