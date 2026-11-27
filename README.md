# 쇼츠 스튜디오 PRO (shorts-studio-pro)

관제탑(`stock-dashboard-live`)과 **완전히 분리된 독립 도메인** 쇼츠 전용 편집기 PWA.

| 항목 | 내용 |
|---|---|
| 사이트 | https://shorts-studio-pro.vercel.app |
| 화면 | `index.html` (sd_live/public/shorts-editor.html 기반) |
| PWA | `manifest.json` (id·start_url·scope = `/`), `sw.js` (`shorts-studio-pro-v1`) |
| API | `https://stock-dashboard-live-6frm.vercel.app/api/content-ai`, `/api/tts` (크로스 오리진) |
| 잠금 | 가족 PIN 0623 (화면 가림) |

## 관제탑과의 관계

- 오리진이 달라 서비스워커·캐시·localStorage 키가 물리적으로 분리된다. 관제탑 배포/캐시 갱신과 서로 영향을 주지 않는다.
- AI·TTS 서버 함수만 관제탑 Vercel 프로젝트 것을 그대로 쓴다(키를 한 곳에서 관리). 두 API 는 `Access-Control-Allow-Origin: *` + `OPTIONS 204` 로 크로스 오리진을 이미 허용한다.
- 오프라인 셸은 편집기 화면·매니페스트·아이콘만 담는다. `/api/*` 는 가로채지 않는다.

## 로컬 확인

```bash
python3 -m http.server 8899   # 이 폴더에서 실행 후 http://localhost:8899
```
