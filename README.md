# 쌀먹 통합 대시보드 (GitHub Pages)

공모전·경품·설문 응모 현황을 보는 **정적 웹 대시보드**입니다. 서버 없이 `index.html` + `data.json` 두 파일로 돌아갑니다.

- 사이트: https://withoutloves9.github.io/ssalmuk-dashboard/
- 원본(노션): 🪙 쌀먹 통합 허브 — https://www.notion.so/4324922da6008111a1e2ee7500dc06be
- 동기화 스크립트: `work/ssalmuk-dashboard/sync_hub.py`

## 무엇을 보여주나

- KPI 5칸: 총 건수 / 제출완료 / 준비중 / 보류 / 발표임박(7일)
- 탭: 전체 · 제출완료 · 준비중 · 보류 · 발표임박 · 응모 후보
- 검색(이름·주최·ID), 정렬(마감 임박 · 기대값 · 최근 수정 · 이름)
- 응모 후보는 기대값(0~100) 막대와 함께 표시
- 노션 허브 링크

## 갱신 방법

1. 노션 **🪙 쌀먹 통합 허브**의 표에서 상태·마감·행을 고친다.
2. 작업 환경에서 `python3 work/ssalmuk-dashboard/sync_hub.py pull --write`
   → 노션 표를 읽어 `work/archive/entries.json`·`recommended_targets.json`의 공개 필드와 이 저장소의 `data.json`을 함께 갱신한다.
3. `data.json`을 커밋·푸시하면 사이트에 반영된다.

원장에 새 건을 먼저 적었다면 `sync_hub.py push`로 노션 표에 없는 행만 추가한다(기존 행은 건드리지 않음).

## 개인정보

이 저장소와 사이트에는 **이름·전화번호·이메일·생년월일·주소·비밀번호·서명을 싣지 않습니다.** 공모전·경품명, 주최, 상태, 날짜, 경품, 공식 URL, 일반 요약만 있습니다. `sync_hub.py`는 노션에 넣기 전에 개인정보를 마스킹합니다.
