# 아이키키 1페이지 안내 (인스타 프로필 링크)

`@ikiki_kids_jecheon` 인스타그램 프로필 링크용 **제천 아이키키** 안내 페이지입니다.
외부 유료 멀티링크 툴 없이 4개 블록(2열 프로그램 하이라이트 · 상태 배지 일정 타임라인 · 지도 카드 · FAQ 아코디언)으로 직접 구현했습니다.

- 라이브: https://rlagudrl0842-hub.github.io/hub/ikiki/
- `index.html` — 페이지 전체(CSS·JS 인라인, 의존성 없음)
- `logo.webp` / `favicon.png` — 공식 A4 리플렛에서 추출한 로고 배지
- `map.webp` — 센터 위치 정적 지도(© OpenStreetMap contributors)
- `og.jpg` — 카카오톡·문자 공유 썸네일(1200×630)

## 수정할 때

글자는 `index.html` 안에서 바로 고치면 됩니다. 자주 고칠 값:

| 무엇 | 위치 |
| --- | --- |
| 대표 전화 | `tel:+821051580277`, `sms:+821051580277` (여러 곳) |
| 주소 | `충청북도 제천시 의병대로26나길 1` (지도 링크 3곳 + `ADDR` 변수) |
| 일정·상태 배지 | `#schedule` 안 `.tag open/recruit/always` |
| FAQ | `#faq` 안 `<details>` 목록 |

금액·인원은 확인된 값만 적고, 견적은 상담 안내로 둡니다.

이 페이지는 `hub` 저장소의 GitHub Pages(main / root)로 배포됩니다.
