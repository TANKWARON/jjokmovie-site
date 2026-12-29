# 숨결컷 샘플 극장 — 공개 샘플 영상 (무료 호스팅)

숨결컷 홈 화면 「숨결컷 샘플 극장」 카드가 재생하는 대표 샘플 4편입니다.
2026-12-28 **v2 교체본**: 모두 **960×544(16의 배수) · H.264 Main@L3.1(yuv420p, B-frame 0, faststart) · 30fps CFR · AAC 128k/48kHz · 6.2~7.7MB**.

- 재인코딩: HeyGen 원본의 12fps `on twos` 중복 박자를 검출해 제거하고, 포즈 사이를 DIS 광학흐름 보간으로 채워 30fps 균일 타임라인으로 변환.
- 1초(`g=30`) 키프레임이 만드는 1Hz 밝기·선명도 펄스(경계 diff 2.1× 스파이크)가 측정돼 **GOP 300프레임(10초)** 으로 조정(경계 diff 비율 2.12 → 1.23).
- 원본 마스터는 `downloads/` 보관본, 변환 스크립트는 `scratch/sample_replace/smooth30.py`.

| 앱 슬롯(파일명 고정) | 새 샘플 영상(책) | 파일 | 포스터 | 길이 | 용량 |
|---|---|---|---|---|---|
| `zoo_13s` | 《화난 줄 알았지? 서운한 거야!》 — HeyGen 자체음성 6컷 (일반) | `zoo_13s.mp4` | `posters/zoo_13s.jpg` | 29.25초 | 6.20MB |
| `travel_6s` | 《집에 오면 아기가 돼요》 — HeyGen 6컷 v2 | `travel_6s.mp4` | `posters/travel_6s.jpg` | 27.50초 | 6.42MB |
| `tankron_3d_6s` | 《화난 줄 알았지? 서운한 거야!》 — Seedance 2.0 Fast 6컷 v2 (영화·고급) | `tankron_3d_6s.mp4` | `posters/tankron_3d_6s.jpg` | 23.83초 | 7.69MB |
| `fold_village_7s` | 《접으면 가까워져요》 v3 — HeyGen + PixVerse V6 마법 연결본 | `fold_village_7s.mp4` | `posters/fold_village_7s.jpg` | 30.87초 | 7.33MB |

- 공개 URL: `https://tankwaron.github.io/jjokmovie-site/samples/<파일명>`
- 파일명은 2026-12-22 최초 배포 때의 4개 슬롯 이름 그대로다(앱 1.0.0 `app/lib/models/samples.dart` 가 이 URL 을 고정 참조하므로 업데이트 없이 즉시 교체 반영).
- 앱 1.0.0 에 번들된 카드 제목·부제·포스터(`app/assets/theater/*.jpg`)는 아직 옛 슬롯 내용이라 다음 앱 업데이트(`1.0.1+4`)에서 새 영상에 맞게 갱신 필요.
- 이전 4편(동물원 13초·여행 6초·3D 산책 6초·접기 7초)은 24fps·960×548·B-frame 2 의 `타닥` 끊김 원본으로 폐기.

## 카테고리별 견본 3종 + 원본 사진 4장 스트립 (2026-12-29 · 1.0.5+8)

홈 화면 4개 카테고리 박스 아래 `"이렇게 만들어져요"` 안내 카드의 **`[▶ 이런 영상이 만들어져요]`** 버튼과 **`"이 사진 4장으로 만들었어요"`** 썸네일 스트립이 쓰는 견본입니다. 기존 샘플 4편(`zoo_13s` · `travel_6s` · `tankron_3d_6s` · `fold_village_7s`)은 그대로 두고 **신규 파일명으로만 추가**했습니다.

| 카테고리 | 견본 영상 | 대표 썸네일(960×544) | 원본 사진 4장(320×320 JPG q80) | 길이 | 용량 |
|---|---|---|---|---|---|
| 일상·여행 | `cat_travel.mp4` | `cat_travel.jpg` | `cat_travel_kf1..4.jpg` | 20.07초 | 5.34MB |
| 우리 아이 | `cat_baby.mp4` | `cat_baby.jpg` | `cat_baby_kf1..4.jpg` (하이체어→별마당→핑크헬멧→레이스보닛) | 19.67초 | 3.31MB |
| 반려동물 | `cat_pet.mp4` | `cat_pet.jpg` | `cat_pet_kf1..4.jpg` (아기 론이→2.6s→4.6s→10.2s) | 20.20초 | 4.16MB |
| 그림책 | (기존 `fold_village_7s.mp4` 재사용) | (앱 에셋 `fold_village_7s.jpg`) | `cat_book_kf1..4.jpg` (《접으면 가까워져요》 클린 페이지 4쪽) | 30.87초 | 7.33MB |

- 견본 MP4 규격: **960×544(16의 배수) · H.264 Main@L3.1(yuv420p, B-frame 0, `-g 300`) · 30fps CFR · AAC 128k/48kHz · faststart** · 전 프레임 `© 박성우 · 탱크와 론` 워터마크.
- 원본 마스터: `downloads/sample_{travel,baby,pet}_v1_169.mp4`(1280×720 · 30fps · HeyGen 4컷) → `scale=960:544:flags=lanczos, setsar=1, fps=30` 재인코딩(CRF 21).
- 키프레임 썸네일: `downloads/sample_travel_kf{1..4}.png`, `attachments/2026-12-29/`의 실제 `우리 아이` 사진 4장, `scratch/cat_samples/src_frames/pet_{2,3,4}_extracted_*.png` + 아기 론이 사진, `scratch/fold_village/keyframes/kf_p03/p04/p05/p23_1920x1080.png`을 정사각 크롭 후 320×320 · JPG q80.
- 공개 URL: `https://tankwaron.github.io/jjokmovie-site/samples/<파일명>`
