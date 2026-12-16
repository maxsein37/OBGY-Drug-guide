# obgy-drug-guide

Personal, passcode-locked reference web app (single page, offline after first load).

The page contents are encrypted (AES-256-GCM, key derived with PBKDF2-HMAC-SHA256)
and are unreadable without the passcode. Everything the app displays ships inside
`index.html`; no external requests are made at runtime.

## 내장 자료

- Briggs 10판 약물 항목 1,403건 + Callen 단독 1건 (합계 1,404건)
- Callen Table H-1 149건, 외용 스테로이드 역가표 109행
- 국내 허가 완제의약품 제품명 사전 77,176개 키 (식약처 의약품안전나라, 2026-12)
- 직접 등록 한글 사전 486건 (제품·성분명)

빌드: `build_kr_extra.py`(제품명 사전) → `extract.py`(payload) → `build.py`(암호화).
검증: `test_logic.py`(검색 로직), `test_render.py`(결과 없음 화면·드럭인포 버튼).
