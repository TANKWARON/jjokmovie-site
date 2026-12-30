# 감정별 목소리 미리듣기 샘플 (Sprint 11 · 2026-12-30)

숨결컷 앱의 `세부 목소리 · 감정 선택` 패널에서 감정을 고르면 **그 감정의 실제 목소리**를 들려주기 위한
짧은 미리듣기 MP3 21개(대표 성우 3명 × 공식 감정 7종)입니다.

| 성우 (역할) | actor_id | voice_id | 파일 |
|---|---|---|---|
| 아윤 (아이 기본 성우) | `ayun` | `tc_6ae2b38a6c6f117dcc049386` | `ayun_<emotion>.mp3` |
| 한솔 (엄마 기본 성우) | `hansol` | `tc_661797923ed12f31b61c4b5f` | `hansol_<emotion>.mp3` |
| 태우 (아빠 기본 성우) | `taewoo` | `tc_6800a387534948f191cc952b` | `taewoo_<emotion>.mp3` |

* 감정 7종: `normal` · `happy` · `sad` · `angry` · `whisper` · `toneup` · `tonedown`
* 감정마다 같은 짧은 문장(14~20자)을 써서 성우·감정 차이를 바로 비교할 수 있습니다.
* Typecast `POST /v1/text-to-speech` · `model=ssfm-v31` · `language=kor` · `prompt.emotion_type=preset`
  · `audio_format=mp3` (Typecast 무료 API 플랜 크레딧 사용 · 유료 결제 없음)
* 앱은 백엔드 `GET /v1/voices/presets?include_extended=1` 의 각 성우 `emotion_preview_urls` 에서
  `https://tankwaron.github.io/jjokmovie-site/assets/voice_previews/<actor_id>_<emotion>.mp3` 를 읽습니다.
* 나머지 36명 성우는 감정별 샘플이 아직 없어 `emotion_preview_urls: {}` 이며, 앱은 기본 톤 샘플로
  대신 듣고 “미리듣기는 기본 톤 샘플이에요 · 고른 감정은 실제 영상에 적용돼요” 라고 안내합니다.
