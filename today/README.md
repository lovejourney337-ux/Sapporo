# 오늘 할 일 대시보드 (`/today/`)

아이폰 홈 화면에 추가해 쓰는 일일 대시보드. `index.html`은 화면만 담당하고, 내용은 전부 `data.json`에서 읽어 옵니다.

- 주소: https://lovejourney337-ux.github.io/Sapporo/today/
- 갱신: `data.json` 수정 → `git push` → GitHub Pages가 자동 반영 (보통 20~40초)

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면·스타일·동작 전체 (외부 라이브러리 없음) |
| `data.json` | 표시할 내용 전부. 이 파일만 고치면 됨 |
| `apple-touch-icon.png` (180×180) | 아이폰 홈 화면 아이콘 |
| `icon-192.png` / `icon-512.png` | 매니페스트 아이콘 |
| `icon.svg` | 브라우저 탭 파비콘 |
| `manifest.webmanifest` | 홈 화면 웹앱 설정 |

## `data.json` 스키마

```json
{
  "updatedAt": "2026-12-09 07:15",
  "dateLabel": "12월 9일 수요일",
  "weather": "날씨 한 줄",
  "routineNote": "루틴 안내 한 줄 (없으면 null 또는 삭제)",
  "meals": [{ "label": "점심", "text": "메뉴 (예약 상태)" }],
  "todayTasks": [
    {
      "id": "bible300",
      "title": "할 일 제목",
      "meta": "진도 6.0% · 18일 연속",
      "link": "https://...",
      "linkLabel": "노션 기록 열기"
    }
  ],
  "reminders": [
    { "id": "airline-meal", "dueDate": "2026-12-10", "title": "마감 제목 (10:05까지)", "meta": "선택" }
  ],
  "quickLinks": [{ "label": "❄️ 삿포로 여행 웹앱", "url": "https://..." }]
}
```

- `id`는 체크 상태를 저장하는 키입니다. **같은 항목에는 같은 id를 유지**해야 체크가 이어집니다.
- `dueDate`는 `YYYY-MM-DD`. D-Day 배지는 접속한 날짜를 기준으로 자동 계산됩니다.
- 없는 섹션은 통째로 빼도 되고, 빈 배열이면 그 카드가 숨거나 "없음" 문구가 나옵니다.

## 체크 상태 (기기 안에만 저장)

- 오늘 할 일: `todo_<날짜>_<id>` 키 → 날짜가 바뀌면 자동으로 새로 시작
- 마감·미리알림: `rem_<id>` 키 → 며칠이 지나도 완료 표시 유지 ("완료 숨기기"로 숨길 수 있음)
- 내 메모 할 일: `mymemos_v1` → 직접 추가·삭제·체크
- 마지막으로 받은 `data.json`은 `dash_last_data`에 보관해, 통신이 안 될 때 그 사본을 보여 줍니다.

체크 상태는 서버로 가지 않습니다. 아이폰과 PC의 체크가 서로 동기화되지 않는 것은 이 때문입니다.

## 손보는 법

- 색·글꼴·간격: `index.html` 맨 위 `:root` 변수 (라이트/다크 각각)
- 섹션 순서: `index.html` `<body>` 안의 `<section>` 순서
- 아이콘 교체: 같은 파일명으로 덮어쓰면 홈 화면 아이콘도 다음 추가 시 반영

## 개인정보

이 페이지는 공개 저장소에 있습니다. 이름·연락처·주소·계좌·구체적 금액은 넣지 마세요. 검색 노출을 줄이려고 `noindex` 메타를 넣어 두었지만, URL을 아는 사람은 볼 수 있습니다.
