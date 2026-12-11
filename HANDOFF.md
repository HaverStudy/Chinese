# 📘 Gayeon-zh 핸드오프 메모 (v6.0-ZH-KO)

다른 AI·개발자가 이어서 작업할 때 참고할 명세입니다.

## 1. 개요
- 원본: 크로아티아어-영어 리더 (Gayeon-hr, 단일 HTML 1,881줄)
- 전환 결과: **중국어-한국어 리더**, 단일 파일 index.html (약 211KB, 병음 사전 내장)
- 목표 언어쌍: 중국어(간체, zh-CN) → 한국어(ko)
- API 키·LLM 호출 없음. 무료 공개 엔드포인트 + 사용자 Cloudflare Worker만 사용

## 2. 아키텍처 (원본에서 유지된 구조)
- 1단계 window.onerror 훅 + 2단계 초기화 배지(#jsBadge)
- localStorage 키: zh_reader_device_voice_v2(선택한 남성 음성 이름), zh_reader_pinyin_v1(병음 모드) — 엔진 선택 키(voice_pref)는 제거됨
- 세션 캐시: wordCache, sentCache, paraKoCache
- 2단 추출: Worker 프록시(10s) → r.jina.ai(20s), 차단 페이지 감지(Cloudflare 챌린지/安全验证)
- 디버그: ?debug=1 패널, 로그 200줄, 오디오 이벤트 로깅, window.__zhReaderTest 훅(테스트용)

## 3. 새로 추가된 모듈
### 3-1. 병음 엔진 (인라인, 네트워크 불필요)
- window.PY_DICT: 자체 경량화 사전 문자열. 자→병음(성조 부호) 20,924자.
  - 원본: mozillazg/pinyin-data (pinyin.txt)에서 U+4E00~U+9FFF 첫 독음만 추출
  - 파싱: ensurePyMap() — 정규식 /([\u3400-\u4dbf\u4e00-\u9fff\uf900-\ufaff〇])([a-z\u00c0-\u024f]+)/gi
- PY_OV_WORDS: 다음자·경성 보정표(약 1,900 어구, '단어:병음 병음' 형식, 첫 글자별 최장 일치 탐욕 매칭)
- pinyinSegments(text) → [{ch, py}], pyText(text) → 띄어쓰기 병음 문자열, rubyForChar() → <ruby> 렌더링
- 보정표 확장 시 주의: **최장 일치 우선이므로 짧은 단어가 긴 단어의 앞부분을 가로채지 않게** 긴 어구를 함께 등록할 것
  (예: 好学(hào) 때문에 好好学习 오보정 → '好好学习:hǎo hǎo xué xí' 추가로 해결)

### 3-2. 중국어 문장 분리 (splitSentences)
- 종결: 。！？!?…；;  / 소수점 보호: (\d)\.(\d), 한자.영문 보호
- 원문 크로아티아어 약어 보호 로직은 제거됨

### 3-3. 단어 분절 (segmentWords)
- Intl.Segmenter('zh-CN', {granularity:'word'}) 우선, 미지원 브라우저는 정규식 폴백(한자 1자/라틴·숫자 런)
- 클릭 가능한 .word 스팬 렌더링은 tokenizeSentence() — 병음 모드일 때 단어 내부를 ruby로 감쌈

### 3-4. 추출 파이프라인 중국어화
- SITE_PROFILES: people.com.cn, xinhuanet/news.cn, thepaper.cn, chinanews, 163, sina, qq, zhihu, weixin-mp, bbc.com
- HARD_BOILERPLATE/HARD_BOUNDARY_RX/AD_BRIDGE_RX: 중국어 쿠키·저작권·추천·광고 문구
- classifyTextBlock: CJK 비율·CJK 글자 수 기반 (cjkRatio<0.45 → noise, 종결+25자 → prose)
- hasCredibleArticleBody: CJK≥30자+종결 문단 2개 이상 (뉴스 문단이 30~50자임을 반영해 45→30으로 완화)

## 4. 번역 엔드포인트 (한국어로 교체)
| 용도 | URL |
|---|---|
| 단어 | translate.googleapis.com/translate_a/single?client=gtx&sl=zh-CN&tl=ko&dt=t&dt=bd |
| 문장/문단 | translate.googleapis.com/translate_a/single?client=gtx&sl=zh-CN&tl=ko&dt=t |
| 폴백 | api.mymemory.translated.net/get?langpair=zh-CN|ko |

- gtx 직접 호출 → 실패 시 Worker 프록시(429 시 skipGtxWorker) → MyMemory 순서 유지
- 한국어 품질이 낮을 경우 tl=ko 대신 tl=ko-KR 시험 가능

## 5. TTS (중국어 남성 음성 전용, 툴바 컨트롤 1개)
- UI: `#voiceSelect` 하나뿐. 옵션 = "🎙 남성 목소리 자동 선택" + `maleZhVoices()` 목록(여성 음성은 `FEMALE_TOKENS`로 제외). 구버전의 deviceVoiceSelect·GOOGLE 엔진 선택은 제거됨.
- `MALE_TOKENS` 우선순위: yunxi → yunjian → yunyang → yunfeng → yunhao → kangkang → yunjie → yunxia (Edge Natural 음성은 이름에 "(Natural)" 포함 → UI에 "(자연)" 표시)
- `pickZhVoice()`: 저장된 남성 음성(DEVICE_VOICE_KEY) → 토큰 우선순위 → 첫 남성. 남성 음성이 하나도 없으면 기능 유지를 위해 임의 zh 음성으로 폴백(여성일 수 있음).
- 목소리 변경 시 "你好，很高兴认识你。"를 즉시 재생해 어떤 남성 음성이 선택됐는지 귀로 확인.
- 낭독은 항상 `speakDeviceSingle(text, done, runId, true)` — zh 음성이 없거나 오류면 `playGoogleTtsText`(구글 클라우드, 여성 톤일 수 있음)로 자동 이어서 재생. "남성만"이 엄격해야 하면 이 폴백 호출만 제거하면 됨.
- 구글 폴백 URL: Worker /tts?tl=zh-CN&q= 1차 → translate.google.com/translate_tts?tl=zh-CN 2차
- ⚠️ 확인 필요: 기존 Worker가 tl 파라미터를 통과시키는지 (DEVICE 음성이 기본이므로 영향 제한적)
- 더 나긋나긋한 남성 목소리: Worker에 Edge TTS(zh-CN-YunxiNeural) 프록시 추가가 다음 단계
  (Edge TTS는 토큰 발급이 필요해 순수 브라우저 직통은 불안정)

## 6. 알려진 한계·개선 포인트
- [ ] Worker 도메인 허용 목록·레이트 리밋 검증 (WORKER_PROXY_BASE 하드코딩)
- [ ] 다음자 보정표는 약 1,900어 — 긴 문맥 다의어는 여전히 오보정 가능
- [ ] 병음은 글자 단위 — 단어 단위 병음 병합(erhua 등)은 미지원
- [ ] 번역 캐시를 IndexedDB로 영속화하면 재방문 지연 감소
- [ ] 인라인 스크립트를 extractor/translator/pinyin/tts/ui 모듈로 분리하면 단위 테스트 용이
- [ ] 설정 객체화로 다른 언어 리더(일본어 등) 확장 가능
- [ ] HSK 레벨·단어 출현 빈도 표시, 단어 뜻에 예문 추가
- [ ] 간체→번체 전환 토글

## 7. 테스트 방법
- ?debug=1로 열면 window.__zhReaderTest에 순수 함수가 노출됨
- 단위 테스트 항목(구현 시 검증된 것): splitSentences, pyText/pinyinSegments, classifyTextBlock,
  clusterMainArticleBlocks, parseJinaMarkdown, tokenizeSentence, renderReader(병음 토글), pickZhVoice
- Windows 샌드박스에서 node를 스폰할 수 없을 때는 new Function/vm.Script로 컴파일·실행 검증
