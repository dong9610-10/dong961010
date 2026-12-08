# Architecture (제안 · 미구현)

## 모듈
- Import: URL 식별, 공식 API 어댑터, 수동 텍스트/CSV, 오류/중복 처리.
- Catalog: 허용된 독립 음반/곡 정보, 출처, 이용 허가, 실제 외부 링크. 플랫폼 제공 콘텐츠와 독립 데이터 구분.
- Taste: 허용된 입력과 사용자 제공 태그로 장르/분위기 분포 계산. 부족한 정보는 미확인 상태로 유지.
- Theme: 취향 프로필 → 색상, 조명, 가구, 배치 등 결정론적 테마 설정. 동일 입력/seed 재현.
- Shop UI: 2.5D 또는 3D 렌더러와 데이터 분리. 인터랙티브 진열대 및 앨범 상세. 접근 가능한 리스트 대체 화면.
- Recommendation: 확인된 카탈로그 필터/랭킹 및 이유. 모델 출력 ID 검증. AI 점원은 허용된 후보만 안내. 모델 장애 시 적법한 규칙 기반 후보.
- Persistence: 내 매장 설정, 공개 상태, 찜, 큐레이션. 공개 거리에서 비공개 데이터 제외.
- Server: 인증/권한, 비밀 키, 외부 호출, 제한 및 입력 검증. 브라우저에서 비밀 키 사용 금지.

## 데이터 구조 초안
Track(id, title, artist, album, genreTags, moodTags, provenance, licenseStatus, allowedUsage, externalLinks)
TasteProfile(userId, tags, weights, sourceType)
Shop(id, ownerId, name, themeConfig, visibility, updatedAt)
ShopShelf(shopId, trackId, kind, period)
Favorite(userId, trackId)
ImportSession(id, userId, sourceType, status, errorCode)
공개 API는 Shop의 공개 필드와 표시 허용 음악만 반환. 원본 URL/토큰/비공개 목록은 공유하지 않는다.

## 데이터 흐름
입력 → 정책/권한 및 출처 검사 → 허용된 정규화 또는 사용자 입력 → 취향 프로필 → 테마/진열 → 추천 후보 → 검증 → UI. 플랫폼 제한 데이터는 별도 경로로만 처리하며 LLM으로 보내지 않는다.

## 테스트 전략
Unit: 중복/오류 입력, 테마 결정성, 추천 필터, 공개 상태, 외부 링크 검증.
Integration: 지원 API mock과 실제 권한 확인을 구분, 저장 복원, 접근 제어, 실패 처리.
E2E: 입력부터 매장 생성, 진열대 클릭, 점원 추천, 저장, 공개 거리 방문, 비공개 차단까지.
실제 음악 플랫폼 인증 없이는 연동 PASS 금지. 실제 다른 사용자 매장은 두 사용자 세션으로 검증한다.
