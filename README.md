<div align="center">

# 📚 Research Seminars

**논문의 구조부터 실험 결과까지, 하나의 흐름으로.**

논문을 함께 살펴보기 위한 HTML 발표 자료와 발표 대본을 모아둡니다.

[발표 자료 둘러보기 →](https://gocleanwater.github.io/research_seminars/)

</div>

---

## 🤖 RLDX-1 Technical Report

로봇 행동 모델의 **구조 → 데이터 → 학습 → 추론 → 평가**를 연결하는 세미나입니다.

| 발표 | 다루는 내용 | 바로가기 |
| :--- | :--- | :---: |
| **전체 발표** | Part 1과 Part 2를 이어서 보기 | [발표 열기](https://gocleanwater.github.io/research_seminars/rldx-1-seminar/) |
| **Part 1** | 모델 구조 · 학습 데이터 · 학습 과정 | [Part 1 열기](https://gocleanwater.github.io/research_seminars/rldx-1-seminar/part-1.html) |
| **Part 2** | 추론 최적화 · 실험 결과 · 분석 | [Part 2 열기](https://gocleanwater.github.io/research_seminars/rldx-1-seminar/part-2.html) |

### 📝 발표 대본

화면의 흐름에 맞춰 정리한 발표 대본입니다.

[**전체 대본**](./rldx-1-seminar/SPEAKER_SCRIPT.md) ·
[**Part 1 대본**](./rldx-1-seminar/SPEAKER_SCRIPT_PART1.md) ·
[**Part 2 대본**](./rldx-1-seminar/SPEAKER_SCRIPT_PART2.md)

### 💻 로컬에서 발표하기

저장소를 내려받은 뒤 `rldx-1-seminar/index.html`을 브라우저로 열면 됩니다.
그림·폰트·실행 코드가 HTML에 내장되어 있어 별도 설치 없이 발표할 수 있습니다.

---

## 🧰 VLAs-as-Tools

*Towards Long-horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models*

긴 로봇 작업에서 **VLM agent가 학습된 VLA들을 tool로 호출**하는 방식을 다루는 세미나입니다.
**문제 → 호출 구조 → TAPT 학습 → 실험 → 결론**을 Part 없이 하나의 발표로 이어서 봅니다.

| 발표 | 다루는 내용 | 바로가기 |
| :--- | :--- | :---: |
| **전체 발표** | Figure 2 호출 구조 · TAPT · Appendix D RL · 실험과 결론 · 예상 질문 | [발표 열기](https://gocleanwater.github.io/research_seminars/vlas-as-tools-seminar/) |
| **20분 발표** | Figure 2 호출 예시 · TAPT · 두 가설의 대표 결과 · 한계와 Q&A | [발표 열기](https://gocleanwater.github.io/research_seminars/vlas-as-tools-seminar/20min/) |

### 📝 발표 대본

[**전체 대본**](./vlas-as-tools-seminar/SPEAKER_SCRIPT.md) · [**20분 대본**](./vlas-as-tools-seminar/20min/SPEAKER_SCRIPT.md)

### 💻 로컬에서 발표하기

저장소를 내려받은 뒤 `vlas-as-tools-seminar/index.html`을 브라우저로 열면 됩니다.

---

<details>
<summary><strong>📦 저장소 구성과 파일 관리</strong></summary>

GitHub에는 **발표 실행 파일과 최신 대본**을 보관합니다.

```text
research_seminars/
├── index.html                   # 세미나 목록
├── .nojekyll                    # GitHub Pages 설정
├── README.md
├── rldx-1-seminar/
│   ├── index.html               # 발표 진입 페이지
│   ├── presentation.html        # 전체 발표
│   ├── part-1.html              # Part 1
│   ├── part-2.html              # Part 2
│   ├── SPEAKER_SCRIPT.md        # 전체 대본
│   ├── SPEAKER_SCRIPT_PART1.md  # Part 1 대본
│   └── SPEAKER_SCRIPT_PART2.md  # Part 2 대본
└── vlas-as-tools-seminar/
    ├── index.html               # 발표 (Part 없이 한 파일)
    └── SPEAKER_SCRIPT.md        # 대본
```

편집 원본, 제작 도구, 공부 기록, 피드백, 검토 이미지, 참고 PDF와 과거 버전은
로컬에 보존하고 `.gitignore`로 Git 추적에서 제외합니다.
새 발표에 별도 실행 자산이 필요하면 파일 허용 목록에 추가합니다.

2026-11-27에 과거 커밋과 버전 태그에도 같은 허용 목록을 적용했습니다.
정리 전 전체 이력의 복구 백업은 로컬에 별도로 보관합니다.

</details>
