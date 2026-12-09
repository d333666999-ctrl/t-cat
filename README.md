# T-Cat 차 전문점 쇼핑몰

## 파일 안내
- `index.html`: 모바일 대응 쇼핑몰 화면과 장바구니/주문 기능
- `schema.sql`: Supabase 테이블, RLS, 정책, 예시 상품 6개
- `img/`: 직접 생성한 PNG 및 편집 가능한 SVG 이미지

## 시작하기
1. Supabase 프로젝트의 SQL Editor에서 `schema.sql` 전체를 실행합니다.
2. `index.html`을 열고 상단 설정의 `SUPABASE_URL`, `SUPABASE_KEY` 두 값을 프로젝트 URL과 Publishable key 또는 anon public key로 바꿉니다.
3. GitHub 저장소 최상위에 `index.html`, `schema.sql`, `img` 폴더를 올립니다.
4. 저장소 Settings > Pages에서 배포 설정을 완료합니다. 화면 명칭이나 선택지는 계정 상태에 따라 다를 수 있으므로 확인 필요.
5. GitHub Pages 주소로 접속해 상품 조회와 주문 저장을 테스트합니다.

## 주의
- secret / service_role 키를 HTML에 넣지 마세요.
- 데모 정책은 누구나 주문을 추가할 수 있도록 공개되어 있습니다. 실제 운영 전에는 스팸 방지, 개인정보 처리 안내, 서버 측 상품 가격 검증을 추가해야 합니다.
- 주문 목록을 읽는 정책은 만들지 않았으며, 화면도 주문 행을 다시 조회하지 않습니다.
- 장바구니는 방문자의 브라우저 localStorage에만 저장됩니다.
