<p align="center">
  <img src="characters/iruka/avatar.png" alt="iRUKA portrait" width="140" />
</p>

<h1 align="center">iRUKA</h1>

<p align="center">
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=fregmented/iruka">
    <img src="https://img.shields.io/badge/LangCore%20Live2D%20Studio-Open%20iRUKA-4ae0b1?style=for-the-badge" alt="Open iRUKA in LangCore Live2D Studio" />
  </a>
  <a href="https://creativecommons.org/licenses/by-nc-nd/4.0/">
    <img src="https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-555555?style=for-the-badge" alt="CC BY-NC-ND 4.0" />
  </a>
</p>

<p align="center">
  <a href="#한국어">한국어</a> · <a href="#english">English</a>
</p>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="qa/rigkit_sanity.png" alt="iRUKA default relaxed pose" width="320" /><br />
      <sub>기본 포즈 (Live2D 팩) / Default pose (Live2D pack)</sub>
    </td>
    <td align="center" width="50%">
      <img src="iRUKA_default_T.png" alt="iRUKA original T-pose character sheet" width="320" /><br />
      <sub>원본 T포즈 캐릭터 시트 / Original T-pose sheet</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="qa/mouth_eye_qa.png" alt="iRUKA eye and mouth expression sheet" width="760" /><br />
  <sub>표정 및 눈·입 레이어 검수 시트 / Eye and mouth expression check</sub>
</p>

<details>
  <summary align="center">41개 파트 분해 시트 보기 / View 41-part layer sheet</summary>
  <p align="center">
    <img src="qa/contact.png" alt="iRUKA 41-part layer contact sheet" width="760" />
  </p>
</details>

---

<a id="한국어"></a>
## 한국어

iRUKA(이루카)는 LangCore Live2D Studio에서 바로 불러와 쓸 수 있게 만든 캐릭터 팩입니다. 민트빛 안쪽 포인트가 들어간 갈색 단발과 금빛 눈, 흰 카라와 리본이 달린 분홍 주름 원피스, 그리고 치마 뒤로 이어지는 돌고래 꼬리가 특징입니다.

원본 시트는 팔을 옆으로 펼친 T포즈입니다. Studio에서 편하게 서 있는 모습으로 보이도록 패킹할 때 양팔을 자연스럽게 내렸습니다. 파트는 `864×1152` 해상도의 투명 PNG 41장으로 구성했습니다. 눈동자와 하이라이트는 눈 흰자 안쪽에서만 그려지고 혀와 윗니도 입 안쪽 영역을 벗어나지 않도록 스텐실로 묶어 두었습니다. 머리카락과 치마, 가슴 리본, 꼬리는 움직임에 맞춰 따로 흔들립니다.

### 바로 열어보기

별도 설치 없이 웹 Studio 주소 뒤에 `?pkg=fregmented/iruka`를 붙이면 곧장 열립니다.

- 온라인 Studio: https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=fregmented/iruka
- 로컬 Studio (`langcore-live2d-studio` 개발 서버 실행 후): `http://127.0.0.1:5173/?pkg=fregmented/iruka`

### 팩 사양

| 항목 | 값 |
|---|---|
| 팩 ID | `iruka` |
| 캔버스 크기 | `864 × 1152` (3:4, schema 2) |
| 파트 수 | 41개 네이티브 RGBA PNG |
| 포인트 색 | `#4ae0b1` |
| 라이선스 | `CC-BY-NC-ND-4.0` |

### 저장소 구조

```text
langcore.json                  # ?pkg= 패키지 진입 매니페스트
characters/iruka/
  pack.json                    # 다국어 메타데이터, accent, 렌더 옵션
  rig.json                     # schema 2 리깅·피벗·스텐실 정의
  avatar.png                   # 캐릭터 배지용 정사각형 포트레이트
  LICENSE.md                   # 라이선스 전문 요약
  parts/*.png                  # 크롭된 41개 파트 텍스처
master_front.png               # 캐논 마스터 (T포즈)
iRUKA_default_T.png            # 원본 T포즈 캐릭터 시트
parts/*.png                    # 풀 캔버스 원본 분리 레이어 41장
qa/                            # 검수용 비교·표정·뒷머리 시트
```

### 라이선스

이 저장소의 캐릭터 아트와 파츠, 리깅 데이터는 CC BY-NC-ND 4.0 라이선스를 따릅니다. 저작자(`fregmented`)를 표시하면 비상업 용도로 공유할 수 있습니다. 다만 원작을 수정하거나 변형해 다시 배포하는 것은 허용하지 않습니다. 자세한 조건은 [characters/iruka/LICENSE.md](characters/iruka/LICENSE.md)와 [Creative Commons 안내 페이지](https://creativecommons.org/licenses/by-nc-nd/4.0/)에서 확인할 수 있습니다.

---

<a id="english"></a>
## English

iRUKA is a standalone character pack for LangCore Live2D Studio. She has brown bob hair with mint inner tips, golden eyes, a pink pleated dress with a white collar and front ribbon, and a dolphin tail behind the skirt.

The original character sheet uses a horizontal T-pose. During packing, the recipe lowers both arms into a relaxed standing pose so she looks natural on load. The rig runs on an `864×1152` canvas with 41 native RGBA parts. Eye irises and highlights clip inside the sclera layers, and the tongue and upper teeth clip inside the mouth cavity. Hair strands, the pleated skirt, the front ribbon, and the tail all respond to secondary physics sway.

### Live preview

Open the pack directly in LangCore Live2D Studio with no local setup:

- Hosted Studio: https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=fregmented/iruka
- Local Studio (after starting `langcore-live2d-studio` dev server): `http://127.0.0.1:5173/?pkg=fregmented/iruka`

### Pack details

| Field | Value |
|---|---|
| Pack ID | `iruka` |
| Canvas | `864 × 1152` (3:4, schema 2) |
| Parts | 41 native RGBA PNG layers |
| Accent | `#4ae0b1` |
| License | `CC-BY-NC-ND-4.0` |

### Repository layout

```text
langcore.json                  # Package manifest for ?pkg= loading
characters/iruka/
  pack.json                    # Localized metadata, accent color, render config
  rig.json                     # Schema 2 rig header, pixel pivots, stencil clips
  avatar.png                   # Square portrait badge
  LICENSE.md                   # Artwork license terms
  parts/*.png                  # 41 cropped runtime textures
master_front.png               # Canonical T-pose master
iRUKA_default_T.png            # Original T-pose character sheet
parts/*.png                    # 41 full-canvas source layers
qa/                            # Restack, expression, and rear-hair check sheets
```

### License

All character artwork, part textures, and rig files in this repository are released under CC BY-NC-ND 4.0 by `fregmented`. You may share the pack for non-commercial use with attribution, but you may not distribute modified or derivative versions. See [characters/iruka/LICENSE.md](characters/iruka/LICENSE.md) and the [Creative Commons license page](https://creativecommons.org/licenses/by-nc-nd/4.0/) for full terms.
