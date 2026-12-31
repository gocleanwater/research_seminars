<div align="center">

# 📚 Research Seminars

**논문의 구조부터 실험 결과까지, 하나의 흐름으로.**

로봇 AI 논문을 함께 살펴보기 위한 HTML 발표 자료와 발표 대본을 모아둡니다.

[**발표 자료 둘러보기 →**](https://gocleanwater.github.io/research_seminars/)

</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://gocleanwater.github.io/research_seminars/rldx-1-seminar/"><img src="./assets/rldx-1-cover.png" alt="RLDX-1 발표 표지" width="100%"></a>
      <h3>🤖 RLDX-1</h3>
      <p>움직임·기억·물리 센싱을 결합한 범용 로봇 조작 모델</p>
      <p><a href="#rldx-1"><b>발표와 대본 보기 ↓</b></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://gocleanwater.github.io/research_seminars/vlas-as-tools-seminar/"><img src="./assets/vlas-as-tools-cover.png" alt="VLAs-as-Tools 발표 표지" width="100%"></a>
      <h3>🧰 VLAs-as-Tools</h3>
      <p>VLM agent가 VLA를 tool로 호출하는 긴 작업 로봇 조작</p>
      <p><a href="#vlas-as-tools"><b>발표와 대본 보기 ↓</b></a></p>
    </td>
  </tr>
</table>

<a id="rldx-1"></a>

## 🤖 RLDX-1

*RLDX-1 Technical Report* · RLWRLD / KAIST · 2026

로봇 행동 모델의 **구조 → 데이터 → 학습 → 추론 → 평가**를 연결하는 세미나입니다.

| 구성 | 다루는 내용 | 발표 | 대본 |
| :--- | :--- | :---: | :---: |
| **전체** | Part 1과 Part 2를 이어서 보기 | [열기](https://gocleanwater.github.io/research_seminars/rldx-1-seminar/) | [읽기](./rldx-1-seminar/SPEAKER_SCRIPT.md) |
| **Part 1** | 모델 구조 · 학습 데이터 · 학습 과정 | [열기](https://gocleanwater.github.io/research_seminars/rldx-1-seminar/part-1.html) | [읽기](./rldx-1-seminar/SPEAKER_SCRIPT_PART1.md) |
| **Part 2** | 추론 최적화 · 실험 결과 · 분석 | [열기](https://gocleanwater.github.io/research_seminars/rldx-1-seminar/part-2.html) | [읽기](./rldx-1-seminar/SPEAKER_SCRIPT_PART2.md) |

<a id="vlas-as-tools"></a>

## 🧰 VLAs-as-Tools

*Towards Long-horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models* · [arXiv:2605.13119](https://arxiv.org/abs/2605.13119)

긴 로봇 작업에서 **VLM agent가 학습된 VLA들을 tool로 호출**하는 방식을 다루는 세미나입니다.

| 구성 | 다루는 내용 | 발표 | 대본 |
| :--- | :--- | :---: | :---: |
| **전체** | Figure 2 호출 구조 · TAPT · Appendix D RL · 실험과 결론 · 예상 질문 | [열기](https://gocleanwater.github.io/research_seminars/vlas-as-tools-seminar/) | [읽기](./vlas-as-tools-seminar/SPEAKER_SCRIPT.md) |
| **20분** | Figure 2 호출 예시 · TAPT · 두 가설의 대표 결과 · 한계와 Q&A | [열기](https://gocleanwater.github.io/research_seminars/vlas-as-tools-seminar/20min/) | [읽기](./vlas-as-tools-seminar/20min/SPEAKER_SCRIPT.md) |

## 💻 발표 화면 사용법

| 키 | 동작 |
| :---: | :--- |
| <kbd>←</kbd> <kbd>→</kbd> | 이전 · 다음 화면 |
| <kbd>G</kbd> | 목차 |
| <kbd>F</kbd> | 전체 화면 |

**오프라인 발표:** 저장소를 내려받아 각 발표 폴더의 `index.html`을 브라우저로 열면 됩니다.
그림·폰트·실행 코드가 HTML에 내장되어 있어 별도 설치가 필요 없습니다.

<details>
<summary><strong>📦 저장소 구성</strong></summary>

<br>

```text
research_seminars/
├── index.html                   # 세미나 목록 (GitHub Pages 첫 화면)
├── assets/                      # 발표 표지 이미지
├── rldx-1-seminar/
│   ├── index.html               # 발표 진입 페이지
│   ├── presentation.html        # 전체 발표
│   ├── part-1.html · part-2.html
│   └── SPEAKER_SCRIPT*.md       # 전체 · Part별 대본
└── vlas-as-tools-seminar/
    ├── index.html               # 전체 발표
    ├── SPEAKER_SCRIPT.md        # 전체 대본
    └── 20min/                   # 20분 발표와 대본
```

GitHub에는 발표 실행 파일, 최신 대본, 표지 이미지만 게시합니다.
편집 원본과 공부 기록은 로컬에 보존합니다.

</details>
