# 월드 에이커 : 사계절 세계 정복 — 웹 배포 & 보상형 광고 가이드

이 폴더의 `index.html`은 서버비 0원으로 바로 배포할 수 있는 단일 HTML5 게임 파일입니다.

## 1. 무료 배포 방법 (가장 쉬운 3가지)

### A. Cloudflare Pages (추천 · 가장 빠르고 무료)
1. Cloudflare 대시보드 → **Workers & Pages** → **Create** → **Pages** → **Upload assets**
2. 이 폴더의 `index.html`(또는 `world-acres-web.zip` 압축 해제 폴더)을 그대로 드래그 앤 드롭
3. 배포 완료 즉시 `https://프로젝트명.pages.dev` 주소 생성!

### B. GitHub Pages
1. GitHub에서 새 공개 저장소(예: `world-acres`) 생성
2. `index.html` 업로드 후 **Settings → Pages → Branch: main / root** 선택
3. `https://아이디.github.io/world-acres/` 주소로 바로 접속 가능

### C. itch.io / CrazyGames (글로벌 웹게임 플랫폼)
- `world-acres-web.zip` 파일을 HTML5 게임으로 그대로 업로드하면 모바일/PC 브라우저에서 바로 플레이됩니다.

---

## 2. 실제 보상형 광고 연동 방법 (`AD_CONFIG`)

`index.html` 상단 `<script>` 안의 `AD_CONFIG` 설정값만 바꾸면 됩니다.

```js
const AD_CONFIG = {
  provider: 'demo',            // 'demo' | 'adsense' | 'crazygames'
  adsenseClient: '',           // 예: 'ca-pub-1234567890123456'
  adsenseChannel: '',          // 선택: H5 Games 광고 채널
  adFrequencyHint: '30s',      // 광고 노출 최소 간격
  testMode: true               // 실제 배포·승인 완료 후 false 로 변경
};
```

### ① 구글 애드센스 H5 Games Ads (보상형 `adBreak`)
- 애드센스 승인 및 H5 Games Ads 사용 가능 상태에서 `provider: 'adsense'`, `adsenseClient: 'ca-pub-본인ID'`, `testMode: false` 로 변경
- `<head>` 안의 `AD_CONFIG`에 따라 `adsbygoogle.js`가 자동으로 로드됩니다.

### ② CrazyGames SDK
- CrazyGames 제출 시 `provider: 'crazygames'`로 변경하고, CrazyGames가 제공하는 SDK 스크립트를 `<head>`에 추가하면 보상형 광고(`requestAd('rewarded')`)가 자동 호출됩니다.

### ③ `demo` 모드 (현재 기본값)
- 광고 ID 입력 전에도 3초짜리 **보상형 광고 미리보기 창**으로 실제 보상(`+100G` 비상 군자금 / 전선 `+15명` 보충 / 패배 시 `1회 부활`) 흐름을 바로 테스트할 수 있습니다.

---

## 3. 들어간 보상형 광고 슬롯 3곳
1. **상단 HUD / 하단 패널 `📺 +100G`**: 60초 쿨다운, 즉시 군자금 +100G
2. **내 영토 선택 시 `📺 +15명`**: 60초 쿨다운, 선택한 영토에 즉시 병력 +15명 충원
3. **패배(제국 함락) 화면 `📺 부활하고 이어하기`**: 판당 1회, 잃은 마지막 영토/임의 영토를 병력 35명·골드 120G로 되살림
