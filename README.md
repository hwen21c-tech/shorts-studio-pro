# 쇼츠 스튜디오 PRO (shorts-studio-pro)

관제탑(`stock-dashboard-live`)과 **완전히 분리된 독립 도메인** 쇼츠 전용 편집기 PWA.

| 항목 | 내용 |
|---|---|
| 사이트 | https://shorts-studio-pro.vercel.app |
| 화면 | `index.html` (sd_live/public/shorts-editor.html 기반) |
| PWA | `manifest.json` (id·start_url·scope = `/`), `sw.js` (`shorts-studio-pro-v1`) |
| API | `https://stock-dashboard-live-bice.vercel.app/api/content-ai`, `/api/tts` (크로스 오리진) |
| 잠금 | 가족 PIN 0623 (화면 가림) |

## 최근 추가 (2026-11-27 · 아이디어 탭 7종 + 편집기 2종)

| 위치 | 기능 | 조작 |
|---|---|---|
| 아이디어 | 📊 바이럴 점수 진단 | 스토리보드 생성 시 로컬 점수 먼저 · `🔍 AI 진단` = `/api/content-ai` `idea_viral_score` |
| 아이디어 | 🎯 A/B 후킹 3안 | 스토리 후킹 3안 즉시 표시 · `🎲 다시 뽑기` = `idea_hooks` · 카드 클릭 = 1번 컷 + 상단 배너 적용 |
| 아이디어 | 🎨 브랜드 킷 | 색·폰트·자막·워터마크·환경음·마스코트 저장/적용 (localStorage + 채널 프리셋 동시 등록) |
| 아이디어 | 🌧️ 환경음 | 빗소리·모닥불·카페·바람·도시 · BGM과 별도 볼륨 · 녹화 오디오 믹서 연결 |
| 아이디어 | 🗣️ 화자 A/B | 컷별 화자 · 화자별 성우(voiceA/B) · 자막 위 A/B 라벨 |
| 아이디어 | 🌐 다국어 복제 | en/ja/es/zh `idea_translate` · `↩` 원복 · 번역본 성우는 기기 음성 |
| 아이디어 | 🐱 마스코트 · 🔴 오버레이 | 고양이·로봇·여우·곰 / 속보바·카톡·베댓 카드 (캔버스·녹화 포함) |
| 아이디어 | 🎛️ 화면 효과 | 음파 파형 · 비트 펄스 · 마지막 1.5초 구독 엔드카드 (기본 꺼짐) |
| 편집 | 🛡️ 세이프존 | 프리뷰 전용 오버레이(우측 버튼·하단 설명 영역) · 녹화 미포함 |
| 편집 | ⏱️ 대본 길이 맞춤 | 컷별/전체 `길이(초)`를 대본·성우 분량에 자동 동기화 |
| 편집 | 🔊 원본 현장음 · J-Cut | 현장음 볼륨 기본 20%(녹화 믹서 연결) · 다음 컷 목소리 0.35초 선행 |

## 관제탑과의 관계

- 오리진이 달라 서비스워커·캐시·localStorage 키가 물리적으로 분리된다. 관제탑 배포/캐시 갱신과 서로 영향을 주지 않는다.
- AI·TTS 서버 함수만 관제탑 Vercel 프로젝트 것을 그대로 쓴다(키를 한 곳에서 관리). 두 API 는 `Access-Control-Allow-Origin: *` + `OPTIONS 204` 로 크로스 오리진을 이미 허용한다.
- 오프라인 셸은 편집기 화면·매니페스트·아이콘만 담는다. `/api/*` 는 가로채지 않는다.

## 로컬 확인

```bash
python3 -m http.server 8899   # 이 폴더에서 실행 후 http://localhost:8899
```
