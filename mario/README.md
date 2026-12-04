# local-llm-mario-test

> **Prompt:** `"Super Mario Bros 클론 → 단일 HTML (원문 프롬프트는 확인 후 기재)"`

- 🕹️ **Play:** https://bluepaun.github.io/local-llm-minecraft-test/mario/
- 🖥️ **HW:** AMD Ryzen AI Max+ 395 “Strix Halo” (128 GB unified memory) · llama.cpp

모든 결과물은 **모델의 원샷(one-shot) 생성 수준**을 확인하기 위해 위 프롬프트를 **딱 한 번**만 적용해서 얻었습니다.
후속 지시·수정·디버깅을 전혀 하지 않았기 때문에 **일부 파일은 실행에 실패할 수 있습니다.**
상태 열은 headless Chrome으로 각 페이지를 실제로 띄워 렌더 루프 동작·catch되지 않은 오류를 자동 확인한 결과이며,
플레이 품질까지 검증한 것은 아닙니다.

**같은 저장소의 다른 실험:** [🧱 Minecraft](https://bluepaun.github.io/local-llm-minecraft-test/) · **[🍄 Mario](https://bluepaun.github.io/local-llm-minecraft-test/mario/)**

| # | 게임 | 파일 | 실행 상태 | 크기 |
|---|---|---|---|---|
| 01 | `01-qwen3.8-27b-fp8` | single | ✅ 실행 확인 | 32.5 KB |
| 02 | `02-qwen3.8-flash-next-helogen` | single | ✅ 실행 확인 | 37.3 KB |
| 03 | `03-qwen3.8-flash-next-iq3-s` | single | ✅ 실행 확인 | 37.3 KB |
| 04 | `04-qwen4-35b-fp8` | single | ✅ 실행 확인 | 17.0 KB |

- ✅ 실행 확인: canvas가 생성되고 렌더 루프(rAF/timer)가 도는 것을 확인
- ⛔ 실행 실패: 로드/실행 시 오류로 화면이 그려지지 않거나 루프가 돌지 않음 (원인 표기)
- ⚠️ 부분 동작: 화면은 뜨지만 조작 시 오류 등 문제

### 실험 메모

`helogen`(Halogen) · `iq3_s`(Strata) 은 모델명이 아니라 같은 **Qwen3.8-Flash-Next**를 띄운 서빙 스택/엔진입니다
([halogen-flash-server](https://github.com/peonist-ai/halogen-flash-server), [strata-nvfp4](https://github.com/sergqwer/strata-nvfp4)).

※ `test03` 폴더에는 생성 후속 작업 흔적(`.pi/shot.mjs` 등 검증 스크린)이 남아 있어, 이 항목만 원샷 여부가 미확인입니다.
