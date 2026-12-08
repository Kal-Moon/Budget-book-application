# 앱 아이콘 & 시작 화면 최종본 (C1 확정)

확정 디자인: **C1 Royal Blue (`#2563EB`) + 순백 정면 돼지 저금통 심볼 + 골드 동전 (`#FBBF24`)**
*(아직 실제 Android 앱 리소스에는 적용 전이며, 확정 에셋만 보관 중입니다.)*

## 최종 안드로이드 규격 미리보기

![C1 최종 에셋 미리보기](./preview.png)

## 최종 파일 구성

| 파일 | 규격 | 형식 / 안전 영역 | 용도 |
|---|---|---|---|
| `foreground.png` | `1024×1024` | 투명 (`RGBA`), 지름 `640.8px` (≤ `660px`) | Android 적응형 아이콘 전경 (순백 돼지 + 골드 동전) |
| `background.png` | `1024×1024` | 단색 `#2563EB` (`RGB`) | Android 적응형 아이콘 배경 |
| `monochrome.png` | `1024×1024` | 투명 (`RGBA`, 순백 `#FFFFFF`), 지름 `640.8px` | Android 13+ 테마 아이콘 |
| `play_store_icon.png` | `512×512` | `#2563EB` 꽉 채움, 모서리 직각 (`RGB`) | Google Play 스토어 아이콘 |
| `splash_icon.png` | `1152×1152` | 투명 (`RGBA`), 지름 `742.6px` (≤ `768px`) | Android 12+ 라이트 모드 스플래시 (로열 블루 돼지 + 골드 동전) |
| `splash_icon_dark.png` | `1152×1152` | 투명 (`RGBA`), 지름 `742.6px` (≤ `768px`) | Android 12+ 다크 모드 스플래시 (순백 돼지 + 골드 동전) |

## 권장 색상 HEX

- **적응형 아이콘 배경 (`background`)**: `#2563EB`
- **스플래시 배경 — 밝은 모드**: `#F7F7F5` (`splash_icon.png` 사용)
- **스플래시 배경 — 어두운 모드**: `#0F172A` (`splash_icon_dark.png` 사용)

---

<details>
<summary>이전 검토 시안 히스토리</summary>

### 배경색 8종 비교 (C1~C8)
![배경색 8종 비교](./all-colors-comparison.png)

### 흰색 심볼 + 컬러 배경 6종 비교 (W1~G3)
![흰색 심볼 + 컬러 배경 6종 비교](./white-symbol-comparison.png)

### 색상 × 스타일 6종 비교 (A1~B3)
![색상 × 스타일 6종 비교](./variants-comparison.png)

</details>
