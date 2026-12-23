# [GameArt Studio](https://github.com/kimdaewoong2022/GameArt_Rust_Codex)

안녕하세요, **kimdaewoong2022**입니다. 1인 개발자와 소규모 팀을 위한 **Windows용 게임 아트 도구**를 공개합니다. 한국어로 캐릭터와 배경을 기획한 뒤 내 PC에서 이미지를 만들고 검수할 수 있습니다.

**[소스 코드 · GameArt_Rust_Codex](https://github.com/kimdaewoong2022/GameArt_Rust_Codex)** · [생성 예시 더 보기](https://github.com/kimdaewoong2022/GameArt_Rust_Codex#052-실제-생성-예시) · [GPU 호환성](https://github.com/kimdaewoong2022/GameArt_Rust_Codex/blob/main/docs/gpu-compatibility.md) · [의견 보내기](https://github.com/kimdaewoong2022/GameArt_Rust_Codex/issues)

## 기준 이미지 한 장으로 만드는 여섯 컷

각 줄의 첫 그림을 바탕으로 **정면·측면·후면**과 대화 장면에 쓸 **표정 세 가지**를 만들었습니다.

| 기준 이미지와 3면도 | 미소 · 놀람 · 찡그림 |
|:---:|:---:|
| ![붉은 방패를 든 경비병의 기준 이미지와 정면, 측면, 후면](https://raw.githubusercontent.com/kimdaewoong2022/GameArt_Rust_Codex/1d75a57c0cd197b8065bc5c6869faa83930aed1d/docs/images/shield-guard-views.jpg) | ![은발 경비병의 미소, 놀람, 찡그린 표정](https://raw.githubusercontent.com/kimdaewoong2022/GameArt_Rust_Codex/1d75a57c0cd197b8065bc5c6869faa83930aed1d/docs/images/shield-guard-expressions.jpg) |
| ![수정 지팡이를 든 마법사의 기준 이미지와 정면, 측면, 후면](https://raw.githubusercontent.com/kimdaewoong2022/GameArt_Rust_Codex/1d75a57c0cd197b8065bc5c6869faa83930aed1d/docs/images/crystal-mage-views.jpg) | ![보라색 후드를 쓴 마법사의 미소, 놀람, 찡그린 표정](https://raw.githubusercontent.com/kimdaewoong2022/GameArt_Rust_Codex/1d75a57c0cd197b8065bc5c6869faa83930aed1d/docs/images/crystal-mage-expressions.jpg) |

- [**표정 편집**](https://github.com/kimdaewoong2022/GameArt_Rust_Codex/blob/main/docs/character-gear.md)에서는 얼굴 영역을 지정해 머리카락과 의상은 그대로 두고 표정만 바꿀 수 있습니다.
- [**배경 화풍 비교**](https://github.com/kimdaewoong2022/GameArt_Rust_Codex/blob/main/docs/style-consistency.md#배경)에서 기준 그림이 등대 마을과 조선소, 항해 관측소의 색감에 어떤 영향을 줬는지 확인해 보세요.
- 원본과 결과를 겹쳐 보며 장비와 의상을 검수한 뒤, 승인한 이미지를 [**PNG 또는 무손실 WebP로 내보냅니다**](https://github.com/kimdaewoong2022/GameArt_Rust_Codex/blob/main/docs/delivery.md).

## 직접 써 보기

GPU나 모델이 없어도 [Windows에서 앱을 빌드](https://github.com/kimdaewoong2022/GameArt_Rust_Codex#새-windows-pc에서-모델-없이-시작하기)해 작업 대기열을 시뮬레이션할 수 있습니다. 실제로 이미지를 만들려면 로컬 ComfyUI와 [모델 3개](https://github.com/kimdaewoong2022/GameArt_Rust_Codex/blob/main/docs/runtime.md#필수-모델-3개)를 따로 준비하세요.

`Rust` · `Tauri` · `React` · `TypeScript` · `ComfyUI` · `FLUX.2 Klein 4B Distilled`
