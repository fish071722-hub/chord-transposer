# 악보 코드 전조기

악보 이미지 속 **코드 심볼만 찾아 원하는 키로 바꿔** 같은 자리에 다시 써 주는 웹 앱입니다.
글자 인식(OCR)이 브라우저 안에서 돌아가서 **AI 토큰이나 서버 없이** 작동합니다.

![전조 결과 화면](screenshot.jpg)

▶ 바로 쓰기: https://fish071722-hub.github.io/chord-transposer/  
▶ 사용설명 영상: [tutorial.mp4](tutorial.mp4)

## 기능

- **코드 자동 인식**: 악보 이미지(JPG·PNG)를 넣으면 코드 심볼을 찾아냅니다. 여러 장은 페이지 탭으로 나뉩니다.
- **조표로 키 자동 인식**: 음자리표 뒤 ♯·♭ 개수를 읽어 원래 키를 맞추고, 첫·마지막 코드로 장조/단조를 가립니다.
- **가사 줄 제외**: 오선 아래 가사는 코드로 잡지 않습니다.
- **전조**: 바꿀 키를 고르면 코드를 원래 자리에 새 키로 다시 씁니다. 새 코드가 길면 음표에 닿지 않게 폭을 줄입니다.
- **바뀐 코드 표시**: 화면에서만 빨간 `*`가 붙고, 저장 파일에는 나오지 않습니다.
- **기타 카포**: 쉬운 폼(C·D·E·G·A, Am·Em·Dm) 기준으로 카포 위치를 계산해 악보 위에 `Capo 1 (D폼 · 실음 Eb)`처럼 표시합니다.
- **코드 옮기기**: 전조 결과에서 바뀐 코드를 끌어 원하는 자리로 옮길 수 있습니다. 코드를 누르면 '제자리로'로 되돌릴 수 있어요.
- **클릭 편집**: 인식된 코드를 누르면 지울지 묻고, 빠진 코드 자리를 누르면 코드를 직접 입력해 넣습니다.
- **슬래시 코드**: `C/E`, 베이스만 적는 `/G`, `/` 뒤에 코드를 적는 `D/C7`도 입력·전조됩니다.
- **저장**: 현재 페이지 PNG, 모든 페이지 PDF.
- 휴대폰(안드로이드·iOS 브라우저)에서도 동작합니다.

## 사용법

1. `index.html`을 웹 서버로 엽니다. GitHub Pages를 켜면 그대로 쓸 수 있습니다.
   로컬에서는 `python3 -m http.server` 후 `http://localhost:8000` 접속.
   (파일을 더블클릭해 `file://`로 열면 브라우저 보안 때문에 인식 엔진이 안 뜹니다.)
2. **악보 이미지 열기** → 인식이 끝나면 원래 키가 자동으로 맞춰집니다.
3. **바꿀 키**를 고르고, 필요하면 카포 위치를 고릅니다.
4. 틀린 곳은 악보를 눌러 고치거나 끌어서 옮기고, **저장**합니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 앱 전체 (화면, 인식 후처리, 조표 읽기, 전조, 카포, 저장) |
| `lib/tesseract.min.js`, `lib/worker-boot.js` | Tesseract.js 5.1.1 (worker 앞에 언어 데이터 로더를 덧붙임) |
| `lib/tesseract-core-*.wasm.js` | Tesseract 엔진 (WebAssembly) |
| `lib/eng-traineddata-gz-b64.txt` | 영어 인식 데이터(4.0.0_best_int)를 base64로 담은 파일 |

## 한계

- 인쇄 악보 기준으로 맞췄습니다. 손글씨나 많이 기울어진 사진은 인식률이 떨어집니다.
- 조표 인식은 각 오선 앞에 음자리표가 있어야 합니다. 못 찾으면 마지막 코드로 키를 추정합니다.

## 만든 사람

물댄동산수림교회 홍성선 (RF Musiclab)

## 라이선스 고지

- [Tesseract.js](https://github.com/naptha/tesseract.js), [tesseract.js-core](https://github.com/naptha/tesseract.js-core): Apache License 2.0
- [tessdata](https://github.com/tesseract-ocr/tessdata) 영어 데이터: Apache License 2.0
- [jsPDF](https://github.com/parallax/jsPDF) (CDN 로드): MIT License
