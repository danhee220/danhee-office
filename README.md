# 단희님 비서실 (danhee-office)

비서실 오피스 대시보드의 GitHub Pages 배포본입니다.

- `index.html` — 화면 (탭: 오피스 맵 · 회의실 · 작업실 · 비서현황 · AI한도 · 메모)
- `data.json` — 현황 데이터. 업무(`tasks`) · 비서(`team`) · 자동 점검(`checks`) · 결정 대기(`decisions`) · 방 상세(`rooms`) · `lastUpdated`
- `office-clay.jpg` — 클레이 오피스 이미지

## 현황 갱신 방법

1. `data.json`에서 `tasks` / `team` / `checks` / `decisions` / `rooms` / `lastUpdated` 값을 수정합니다.
2. 커밋 후 `main` 브랜치에 푸시합니다.

```bash
git add data.json && git commit -m "현황 갱신" && git push
```

`index.html`은 열릴 때마다 `data.json?t=<timestamp>`를 불러와 화면에 반영하고, 실패하면 파일에 들어 있는 기본값을 그대로 보여 줍니다. Pages 빌드가 끝나면 보통 1분 안에 반영됩니다.

## 주의

이 저장소는 공개(public)입니다. 전화번호·이메일·계정 ID·민원 접수번호 같은 개인정보는 넣지 않고, 공개되어도 무해한 업무 현황 요약만 담습니다.
