# 프로젝트 - 방명록 파이프라인 완주

6주차부터 만든 방명록 앱으로 Docker → Kubernetes → GitHub Actions → Argo CD 파이프라인을 끝까지 돌리고, 설정을 바꿔 가며 결과를 예측·비교했다.

## 발표 자료 보는 방법

`presentation.html`은 GitHub에서 열면 코드로 보이므로, 저장소를 내려받아 브라우저로 연다.

- 이동: `←` `→` (또는 화면 클릭)
- 캡처 이미지는 `images/` 폴더에 있어야 표시된다.

## 결과

- Argo CD: Synced / Healthy
- 배포 이미지: `ghcr.io/omori-aubrey/guestbook:dece634`
- Pod 3개 1/1 Running, 모든 변경은 PR로 진행 (#17 ~ #31)

| # | 바꾼 것 | 결과 |
|---|---|---|
| 1 | APP_TITLE → 내 이름 | 확인 타이밍 실수 → 실패담 |
| 2 | THEME_COLOR → #D8BFD8 | 성공 (config-version 주석으로 반영) |
| 3 | replicas 2 → 3 | 성공 |
| 4 | 포트 5000 → 8000 | 예측 적중 (반만 바꾸면 새 Pod 0/1, 기존 Pod 유지) |
| 5 | probe 경로 오류 | 예측 적중 |
| 6 | 코드 수정 → 새 이미지 | 예측 적중 (머지 커밋 해시 태그) |
| 7 | 없는 이미지 태그 | 예측 적중 (Synced인데 Degraded) |

## 실패담

1. **하이픈 하나로 Sync: Unknown**: `ports`에 `- name`, `- containerPort`를 따로 써서 포트 2개로 해석됨 → 하이픈 제거(PR #23). CI는 검사한 것만 보장한다.
2. **반영되기 전에 확인**: Argo CD 동기화 전, PR 머지 전, refresh 전에 확인해서 옛 상태를 봄 → 머지 → refresh → 리비전 확인 → rollout status 순서를 루틴으로 만듦.

## 파일

| 파일 | 설명 |
|---|---|
| presentation.html | 발표 자료 (HTML 슬라이드) |
| images/ | 슬라이드에 들어가는 캡처 |
