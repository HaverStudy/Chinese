---
title: KW Zhongwen GY
emoji: 🇨🇳
colorFrom: red
colorTo: yellow
sdk: static
pinned: false
---

# 🇨🇳 Gayeon-zh — 중국어 인터랙티브 리더 (중→한)

크로아티아어 리더(Gayeon-hr)를 **중국어-한국어 리더**로 전환한 단일 파일(Single-File) 웹앱입니다.
외부 빌드·프레임워크·API 키 없이 무료 공개 엔드포인트만으로 동작합니다.

## ✨ 주요 기능

- **🔤 병음 켜기/끄기** — 모든 글자 위에 성조 병음(ruby)을 표시합니다. 내장 사전 2만 자 + 다음자·경성 보정 1,900여 어구
- **단어 클릭 사전** — 단어의 중국어 병음 + 한국어 뜻, 소속 문장과 한국어 해석을 함께 표시
- **문단별 한국어 해석** — 전체 본문 한국어 번역 토글(문단 단위 캐시)
- **중국어 음성 낭독** — 기기 음성(남성 목소리 우선 자동 선택, 목소리 직접 선택 가능) + 구글 클라우드 음성, 속도 조절 0.7x~1.3x
- **뉴스 URL 자동 추출** — Worker 프록시 → Jina 리더 2단 폴백, 중국 언론사(人民网·新华网·澎湃·中新网·网易·新浪·腾讯·知乎·公众号·BBC中文) 프로파일, 광고/쿠키/추천 제거
- **직접 입력 / 예문 바로 열기 / 원문 다듬기** — 중국어 글을 붙여넣어 바로 학습
- **?debug=1 디버그 패널** — 로그 200줄 버퍼, 오디오/TTS 이벤트 로깅, 1단계·2단계 초기화 진단 배지

## 🚀 배포 (GitHub Pages)

1. 이 저장소에 index.html 하나만 올립니다.
2. Settings → Pages → Deploy from a branch (main / root) 설정.
3. https://<계정>.github.io/<저장소이름>/ 에서 바로 사용.

## 🎧 따뜻한 남자 목소리 팁

- 기본 엔진 **📱 기기 음성**이 윈도우(Edge/Chrome)에서 **Yunxi·Yunjian·Yunyang·Kangkang(남성)** 목소리를 자동 선택합니다.
- 툴바의 **기기 목소리 선택** 드롭다운에서 원하는 목소리를 고르면 기억됩니다.
- 기기 음성이 실패하면 구글 클라우드 음성으로 자동 이어서 재생합니다.

## ⚙️ 동작 원리

| 기능 | 사용 무료 서비스 |
|---|---|
| 단어/문장/문단 번역 | Google Translate gtx (zh-CN→ko), 실패 시 Worker 프록시 → MyMemory |
| 음성(클라우드) | Worker /tts?tl=zh-CN → translate.google.com 직접 폴백 |
| 음성(기기) | Web Speech API (zh-CN 음성) |
| 기사 추출 | Cloudflare Worker 프록시 → r.jina.ai 폴백 |
| 병음 | 내장 사전(자체 경량화) + 다음자 보정표 — 네트워크 불필요 |

자세한 유지보수 정보는 HANDOFF.md를 참고하세요.
