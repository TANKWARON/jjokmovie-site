# 쪽무비 공개 웹페이지 (`docs/`) — GitHub Pages 켜는 방법

Google Play 제출에 필요한 **무료 공개 페이지 3종**과 스토어 그래픽 자산입니다. 외부 CDN·폰트·스크립트 요청이 **0건**이라 오프라인에서도 그대로 열립니다.

| 파일 | 용도 | Play Console 입력란 |
|---|---|---|
| `index.html` | 모바일 우선 한국어 랜딩(4카테고리·확정 요금제·무료 미리보기·AI 고지) | (선택) 웹사이트 |
| `privacy.html` | **개인정보처리방침** (시행일 2026-12-22) | 앱 콘텐츠 → 개인정보처리방침 |
| `account-deletion.html` | **계정 및 데이터 삭제 안내** (앱 내 삭제 + 이메일 요청) | 앱 콘텐츠 → 데이터 삭제(URL) |
| `assets/app_icon_512.png` | 앱 아이콘 원본 (`512×512` PNG) | 스토어 등록정보 → 앱 아이콘 |
| `assets/feature_graphic_1024x500.png` | 대표 그래픽 배너 (`1024×500` PNG) | 스토어 등록정보 → 그래픽 이미지 |

> 개인정보 보호: 공개 HTML에는 **개인 집 주소·휴대폰 번호를 적지 않았습니다.** 문의는 `psw850305@gmail.com` 하나만 씁니다. 페이지를 고칠 때도 주소·전화번호를 추가하지 마세요.

---

## 1. GitHub Pages 켜기 (10초)

저장소 **`TANKWARON/TANK-WARON`** → **Settings** → 왼쪽 **Pages** →

- **Build and deployment**
  - **Source**: `Deploy from a branch`
  - **Branch**: `main` · 폴더 **`/docs`** → **Save**

1~2분 뒤 아래 주소가 열립니다.

- 랜딩: `https://tankwaron.github.io/TANK-WARON/`
- 개인정보처리방침: `https://tankwaron.github.io/TANK-WARON/privacy.html`
- 계정 및 데이터 삭제: `https://tankwaron.github.io/TANK-WARON/account-deletion.html`

> ⚠️ **저장소가 현재 `PRIVATE`입니다.** GitHub Free 요금제에서는 **private 저장소에 GitHub Pages를 켤 수 없습니다**(GitHub Pro 이상 필요). 켜는 방법은 둘 중 하나:
> 1. 저장소를 **Public**으로 전환 — Settings → General → Danger Zone → Change visibility (코드·문서가 공개되므로 비밀값이 없는지 먼저 확인)
> 2. 또는 GitHub Pro로 업그레이드해 private 저장소에서 Pages 사용
>
> 당장 공개 저장소로 바꾸기 어렵다면, 같은 HTML 파일을 **Google Sites**나 **Notion 공개 페이지**에 그대로 올려 URL을 받아도 Play Console 심사는 통과합니다. (Google Sites는 HTML 파일을 직접 올릴 수 없어 본문을 붙여 넣거나, 공개 저장소 하나를 따로 만드는 방법이 가장 간단합니다.)

### 주소가 바뀌면 고칠 곳

GitHub Pages를 켠 뒤 실제 주소가 위와 다르면, `STORE_LISTING_KO.md`의 URL과 Play Console 입력값만 바꾸면 됩니다. HTML 안에는 절대 주소가 없어 수정할 필요가 없습니다(모두 상대 경로).

---

## 2. Play Console에 넣는 값

| Play Console 항목 | 값 |
|---|---|
| 개인정보처리방침 URL | `https://tankwaron.github.io/TANK-WARON/privacy.html` |
| 데이터 삭제 요청 URL | `https://tankwaron.github.io/TANK-WARON/account-deletion.html` |
| 앱 아이콘 | `docs/assets/app_icon_512.png` (512×512 PNG, 텍스트 없음) |
| 대표 그래픽 | `docs/assets/feature_graphic_1024x500.png` (1024×500 PNG) |
| 앱 이름·설명·데이터 보안·콘텐츠 등급 | `planning/picturebook-anime-app/STORE_LISTING_KO.md` |

---

## 3. 게시 전 체크리스트

- [ ] `main` 푸시 후 GitHub Pages가 켜져 랜딩이 열린다
- [ ] 로그아웃 상태의 폰 브라우저로 `privacy.html`·`account-deletion.html`이 열린다
- [ ] `privacy.html`·`account-deletion.html` 안에 개인 주소·전화번호가 0건이다
- [ ] 앱에 **계정 삭제 경로**(홈 → 계정 메뉴 → 계정 삭제, `DELETE /v1/me`)가 실제로 동작한다 — `account-deletion.html`의 1번 방법과 일치해야 함
- [ ] 스토어 문구(`STORE_LISTING_KO.md`)와 개인정보처리방침·데이터 보안 설문의 수집 항목이 서로 일치한다
- [ ] 아이콘·대표 그래픽에 깨진 글자·개인정보가 없다

---

## 4. 로컬에서 미리 보기

```bash
cd jjokmovie_app/docs
python3 -m http.server 8000
# → http://localhost:8000/
```
