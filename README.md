# 목회 AI 연구소 · 2026년 12월 파트너 레터

파트너 목사님께 보내는 12월 자료를 한 폴더에 묶은 정적 사이트입니다. 빌드 도구가 필요 없습니다. 11월 `partner-11mo`와 같은 틀(디자인 사양서 Soft Fusion v2.0)입니다.

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 메인: 인사말, 월간지 뷰어, 12월 일정, 전자책, 스킬, AI 브리핑 4종 |
| `magazine.html`, `magazine/` | 11월호 월간지 10쪽(JPG, 썸네일)과 PDF |
| `book/viewer.html` | 전자책 PDF 뷰어 (PDF.js, 쪽 이동, 확대) |
| `book/intro.html` | 책 소개서 (목차, 프롬프트 15종, 읽는 법, 책 정보) |
| `book/ebook-replaced-world.pdf` | 『대체되는 세상, 대체되지 않는 사람』 전자책 (198쪽, 약 3.8MB) |
| `skills/index.html` | 강해설교 코치 스킬 설치·사용법 |
| `skills/downloads/` | 클로드용, 제미나이용, ChatGPT·코덱스용 ZIP |
| `skills/*-guide.html` | 스킬 안내 문서 3종 |
| `briefings/` | 종합(`winter-overview`), 클로드, GPT, 제미나이(`gemini/`) 브리핑 |
| `assets/` | 공통 CSS/JS, 로고, 표지, 소장 사진, OG 이미지, 배경음악 |

원본 자료는 `../12월 파트너 선물/`에 그대로 있습니다.

## 배포

폴더 자체가 아니라 **이 폴더 안의 내용**을 올립니다. (Vercel 드래그, 또는 GitHub Pages 저장소 루트. `.nojekyll` 포함)

## 수정할 곳

- 부크크 종이책 링크: `assets/config.js`의 `bookkUrl`에 주소를 넣으면 "부크크 종이책 보기" 버튼이 나타납니다. (12월 5일 발행 예정)
- 배경음악: `assets/music-a.mp3` (원본 `Sunlight_on_the_Pews.mp3`)
- 인사말: `index.html`의 `#letter` 구간. 월간지·전자책·브리핑 내용을 바탕으로 쓴 초안이므로 소장님 말투로 다듬어 주세요.

## 확인 필요

1. 인사말은 자료(월간지, 책, 브리핑)의 사실만으로 쓴 초안입니다. 소장님이 읽고 고쳐 주세요.
2. 월간지 9쪽의 홈페이지 주소가 `www.ministry-ai-lap.org`(lab이 아니라 lap)로 적혀 있습니다. 실제 주소가 맞는지 확인하세요. 이미지라 사이트에서 고칠 수 없고 원본을 고쳐 다시 만들어야 합니다.
3. 12월 일정의 시간·장소·신청 방법은 자료에 없어 넣지 않았습니다. 이지철 목사 찬양 과정은 12월 8일(화, 예정)로 바꿨습니다. 월간지 이미지(8·9쪽 달력)에는 아직 5일로 적혀 있어 원본을 고쳐 다시 만들어야 합니다.
4. 배경음악 `Sunlight_on_the_Pews`가 생성형 음악(예: Suno 무료 요금제)이라면 비상업 용도로 제한될 수 있습니다. 출처를 확인하세요.
5. (처리함) 소크라테스식 코치 ZIP 2종(클로드·제미나이)은 안내 문서 v2.1에 맞춰 SKILL.md에 Phase 0·4.5·4.7·6, 이어하기 코드, 막혔을 때 규칙을 넣고 rubrics.md에 Phase 4.5 기준을 더했습니다. 대시보드 템플릿은 그대로입니다. 실제 대화에서 단계가 안내대로 도는지는 아직 시험하지 못했습니다. 원본 ZIP은 `../12월 파트너 선물/스킬/`에 그대로 있습니다.
6. 종합 브리핑(`winter-overview.html`)은 명조 글꼴과 보라색 톤이라 Soft Fusion 사양(흰 배경, Pretendard, 네이비)과 다르고 로고도 없습니다.
7. 스킬 설치 메뉴 이름(클로드 설정, ChatGPT 스킬 메뉴)은 도구 버전에 따라 달라질 수 있어 "달라질 수 있다"고 적어 두었습니다.

## 원본에서 고친 것

- `skills/expository-coach-guide.html`: 소장님 ChatGPT 계정에 묶인 두 링크(`chatgpt.com/skills…`, `chatgpt.com/library…account_id=personal`)를 사이트 안 링크와 ZIP 내려받기로 바꿨습니다. 파트너는 열 수 없는 주소입니다.
- `skills/socratic-coach-gemini-guide.html`: "이미 계정에 스킬이 등록되어 있으므로"를 파트너에게 맞는 문장으로 바꿨습니다.
