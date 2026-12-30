# SpiralColoring — 내 사진으로 만드는 나선 색칠 도안

사진을 창에 끌어다 놓으면, 나선을 따라 칠할수록 그림이 나타나는 색칠 도안을 만들어 주는 macOS 앱입니다.

| 원본 | 색칠 도안 | 다 칠하면 |
|:---:|:---:|:---:|
| ![원본](docs/assets/original.jpg) | ![도안](docs/assets/template.jpg) | ![완성](docs/assets/finished.jpg) |

- 사진 끌어 놓기, 마우스로 위치 조절, 확대
- 나선 바퀴 수 · 선 굵기 · 밝기 · 대비 · 선명도 조절
- A4 PDF(벡터) 또는 300dpi PNG 로 저장, 정답용 완성본 저장
- 사진은 Mac 안에서만 처리하며 어디에도 전송하지 않습니다.

## 설치

```bash
brew install --cask bemoregt/tap/spiralcoloring
```

(Apple Silicon / Intel 유니버설 빌드, macOS 14 Sonoma 이상)

```bash
open -a SpiralColoring
```

## 잘 나오는 사진

얼굴이 크게 나오고, 배경이 단순하며, 밝고 어두움이 뚜렷한 사진이 좋습니다. 칠하기가 너무 촘촘하면 바퀴 수를 40 정도로 줄이세요.

## 랜딩 페이지

https://bemoregt.github.io/spiralcoloring/
