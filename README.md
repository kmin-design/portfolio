# Pilot Episodes — web archive

One page (`index.html`), one view per project (`#tweak`, `#turn-zero`, …).

## 영상 넣는 법
파일 이름만 맞춰서 `videos/`, `images/`에 넣으면 자리에 자동으로 들어감.

| 페이지 | 파일 |
|---|---|
| Tweak | `videos/tweak-demo.mp4` |
| asque | `videos/asque-prototype.mp4` |
| Turn Zero | `videos/turn-zero-demo.mp4` |
| Already Aired | `images/already-aired-matrix.png` |
| A Companion That Flies (자리만) | `videos/flybot.mp4` |
| Dremo & Minimo | `images/dremo-minimo.jpg` |
| AI Kitchen | `images/ai-kitchen.jpg` |
| POV | `videos/pov-exhibition.mp4` |
| Morph | `videos/morph-app-demo.mp4` |
| It's Not Raining AI | `videos/forecast-demo.mp4` |

- 홈 리스트 썸네일(선택, 16:10): `images/thumb-tweak.jpg`, `thumb-asque`, `thumb-turn-zero`, `thumb-flybot`, `thumb-already-aired`, `thumb-two-bodies`, `thumb-pov`, `thumb-morph`, `thumb-forecast` (.jpg). 없으면 회색 칸에 제목만 보임. Dremo·Kitchen은 본문 이미지를 썸네일로 같이 씀
- MP4(H.264), 한 개 30MB 이하 권장 (GitHub는 100MB 제한)
- 압축: `ffmpeg -i in.mov -vf "scale=1600:-2" -c:v libx264 -crf 26 -preset veryfast -an out.mp4`
- 공개 전에 `index.html` 맨 아래 `SHOW_SLOTS = true` → `false` (아직 없는 영상 자리가 사라짐)

## GitHub Pages
1. 새 저장소(예: `portfolio`)에 이 폴더 내용 전체 업로드
2. Settings → Pages → Branch: `main` / root → Save
3. 주소: `https://<아이디>.github.io/portfolio/`  (프로젝트 링크: `…/portfolio/#turn-zero`)
