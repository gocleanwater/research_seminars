<div align="center">

# 📚 Research Seminars

**논문의 구조부터 실험 결과까지, 하나의 흐름으로.**

딥러닝 기초부터 로봇 AI까지, 직접 읽고 정리한 HTML 발표와 대본, 노션 글을 모아둡니다.

[**🖥️ 발표 둘러보기**](https://gocleanwater.github.io/research_seminars/) &nbsp;·&nbsp; [🤖 로봇 AI](#robot) &nbsp;·&nbsp; [🧠 딥러닝 기초](#basics) &nbsp;·&nbsp; [📝 노션 글](#notes) &nbsp;·&nbsp; [⌨️ 사용법](#usage)

</div>

## 🗺️ 한눈에 보기

화살표는 앞의 내용이 뒤에서 다시 쓰이는 관계입니다. 처음이라면 왼쪽부터 보면 이어집니다.

```mermaid
flowchart LR
    C["📝 ResNet"] -->|"Residual Connection"| T["🔤 Transformer"]
    T -->|"VLM, VLA의 바탕"| A["🤖 RLDX-1"]
    T -->|"VLM, VLA의 바탕"| B["🧰 VLAs-as-Tools"]
    T -->|"ViT, MAE"| S["🧩 SSL"]
    C -->|"이미지 encoder"| S
    C -->|"Residual Connection"| N["⏱️ TCN"]
    L["🎯 Likelihood"] -->|"log p(x), ELBO"| V["🎲 VAE"]
```

<a id="robot"></a>

## 🤖 로봇 AI

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://gocleanwater.github.io/research_seminars/rldx-1-seminar/"><img src="./assets/rldx-1-cover.png" alt="RLDX-1 발표 표지" width="100%"></a>
      <h3>🤖 RLDX-1</h3>
      <p>움직임·기억·물리 센싱을 결합한 범용 로봇 조작 모델</p>
      <p><a href="https://gocleanwater.github.io/research_seminars/rldx-1-seminar/"><b>▶ 발표</b></a> · <a href="./rldx-1-seminar/SPEAKER_SCRIPT.md">대본</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://gocleanwater.github.io/research_seminars/vlas-as-tools-seminar/"><img src="./assets/vlas-as-tools-cover.png" alt="VLAs-as-Tools 발표 표지" width="100%"></a>
      <h3>🧰 VLAs-as-Tools</h3>
      <p>VLM agent가 VLA를 tool로 호출하는 긴 작업 로봇 조작</p>
      <p><a href="https://gocleanwater.github.io/research_seminars/vlas-as-tools-seminar/"><b>▶ 발표</b></a> · <a href="./vlas-as-tools-seminar/SPEAKER_SCRIPT.md">대본</a></p>
    </td>
  </tr>
</table>

| 구성 | 다루는 내용 | 발표 | 대본 |
| :--- | :--- | :---: | :---: |
| **RLDX-1 Part 1** | 모델 구조 · 학습 데이터 · 학습 과정 | [열기](https://gocleanwater.github.io/research_seminars/rldx-1-seminar/part-1.html) | [읽기](./rldx-1-seminar/SPEAKER_SCRIPT_PART1.md) |
| **RLDX-1 Part 2** | 추론 최적화 · 실험 결과 · 분석 | [열기](https://gocleanwater.github.io/research_seminars/rldx-1-seminar/part-2.html) | [읽기](./rldx-1-seminar/SPEAKER_SCRIPT_PART2.md) |
| **VLAs-as-Tools** ([arXiv](https://arxiv.org/abs/2605.13119)) | Figure 2 호출 구조 · TAPT · Appendix D RL · 실험과 결론 | [열기](https://gocleanwater.github.io/research_seminars/vlas-as-tools-seminar/) | [읽기](./vlas-as-tools-seminar/SPEAKER_SCRIPT.md) |

<a id="basics"></a>

## 🧠 딥러닝 기초

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://gocleanwater.github.io/research_seminars/likelihood-seminar/"><img src="./assets/likelihood-cover.png" alt="Likelihood 발표 표지" width="100%"></a>
      <h3>🎯 Likelihood</h3>
      <p>본 데이터를 가장 잘 설명하는 parameter 고르기</p>
      <p><a href="https://gocleanwater.github.io/research_seminars/likelihood-seminar/"><b>▶ 발표</b></a> · <a href="./likelihood-seminar/SPEAKER_SCRIPT.md">대본</a> · <a href="https://sudden-neptune-99c.notion.site/Likelihood-383ac364b18880b8bb33efdc37984007">노션 글</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://gocleanwater.github.io/research_seminars/vae-seminar/"><img src="./assets/vae-cover.png" alt="VAE 발표 표지" width="100%"></a>
      <h3>🎲 VAE</h3>
      <p>이미지를 latent의 분포로 압축하고, 거기서 새 이미지를 만드는 모델</p>
      <p><a href="https://gocleanwater.github.io/research_seminars/vae-seminar/"><b>▶ 발표</b></a> · <a href="./vae-seminar/SPEAKER_SCRIPT.md">대본</a> · <a href="https://sudden-neptune-99c.notion.site/VAE-383ac364b188804d8289e2598ca359a0">노션 글</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://gocleanwater.github.io/research_seminars/transformer-seminar/"><img src="./assets/transformer-cover.png" alt="Transformer 발표 표지" width="100%"></a>
      <h3>🔤 Transformer</h3>
      <p>RNN 없이 attention만으로 문장을 읽고 번역하는 모델</p>
      <p><a href="https://gocleanwater.github.io/research_seminars/transformer-seminar/"><b>▶ 발표</b></a> · <a href="./transformer-seminar/SPEAKER_SCRIPT.md">대본</a> · <a href="https://sudden-neptune-99c.notion.site/Transformer-Attention-is-All-You-Need-383ac364b188802eb8cadbb416e1ffa7">노션 글</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://gocleanwater.github.io/research_seminars/tcn-seminar/"><img src="./assets/tcn-cover.png" alt="TCN 발표 표지" width="100%"></a>
      <h3>⏱️ TCN</h3>
      <p>RNN 없이 convolution만으로 시퀀스를 다루는 구조</p>
      <p><a href="https://gocleanwater.github.io/research_seminars/tcn-seminar/"><b>▶ 발표</b></a> · <a href="./tcn-seminar/SPEAKER_SCRIPT.md">대본</a> · <a href="https://sudden-neptune-99c.notion.site/TCN-Dilated-Convolutions-384ac364b188800e8d65f655afc3d9aa">노션 글</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://gocleanwater.github.io/research_seminars/ssl-seminar/"><img src="./assets/ssl-cover.png" alt="SSL 발표 표지" width="100%"></a>
      <h3>🧩 SSL</h3>
      <p>사람이 붙인 label 없이 이미지 표현을 배우는 논문 네 편</p>
      <p><a href="https://gocleanwater.github.io/research_seminars/ssl-seminar/"><b>▶ 발표</b></a> · <a href="./ssl-seminar/SPEAKER_SCRIPT.md">대본</a> · <a href="https://sudden-neptune-99c.notion.site/SSL-Self-Supervised-Learning-38fac364b18880378b0ec4a400161c71">노션 글</a></p>
    </td>
  </tr>
</table>

| 주제 | 다루는 내용 | 원문 |
| :--- | :--- | :--- |
| 🎯 **Likelihood** | Probability와 Likelihood · MLE · 딥러닝의 Loss · KL과 MAP | [Deep Learning 책](https://www.deeplearningbook.org/) |
| 🎲 **VAE** | ELBO · Reparameterization Trick · 학습과 생성 · 실험 | [1312.6114](https://arxiv.org/abs/1312.6114) |
| 🔤 **Transformer** | RNN과 Attention · Transformer 구조 · 실험 · Vision Transformer | [1706.03762](https://arxiv.org/abs/1706.03762) |
| ⏱️ **TCN** | Dilated · Causal Convolution · TCN 구조 · RNN과 비교 | [1803.01271](https://arxiv.org/abs/1803.01271) |
| 🧩 **SSL** | SimCLR · MoCo · BYOL · MAE | [SimCLR](https://arxiv.org/abs/2002.05709) · [MoCo](https://arxiv.org/abs/1911.05722) · [BYOL](https://arxiv.org/abs/2006.07733) · [MAE](https://arxiv.org/abs/2111.06377) |

<a id="notes"></a>

## 📝 노션 글

발표로 만들지 않은 CNN 논문 정리입니다. 전체 목록은 [**Variants of CNN**](https://sudden-neptune-99c.notion.site/Variants-of-CNN-37aac364b18880108a05fce786a62592)에 있습니다.

| 글 | 논문 |
| :--- | :--- |
| [**ResNet**](https://sudden-neptune-99c.notion.site/ResNet-Deep-Residual-Learning-for-Image-Recognition-37aac364b18880b69054c0de181001d3) | *Deep Residual Learning for Image Recognition* |
| [**GoogLeNet**](https://sudden-neptune-99c.notion.site/GoogLeNet-Going-deeper-with-convolutions-383ac364b188802bbfa0cf026af3c31b) | *Going Deeper with Convolutions* |
| [**SENet**](https://sudden-neptune-99c.notion.site/SeNet-Squeeze-and-Excitation-Networks-383ac364b18880518edfe9dbb2ad74a0) | *Squeeze-and-Excitation Networks* |
| [**Xception**](https://sudden-neptune-99c.notion.site/Xception-Deep-Learning-with-Depthwise-Separable-Convolutions-383ac364b18880098878e82d652ee300) | *Deep Learning with Depthwise Separable Convolutions* |
| [**CBAM**](https://sudden-neptune-99c.notion.site/CBAM-Convolutional-Block-Attention-Module-383ac364b1888051bd3bed8373d72d85) | *Convolutional Block Attention Module* |

<a id="usage"></a>

## ⌨️ 발표 화면 사용법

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
├── rldx-1-seminar/              # 전체 · Part 1 · Part 2 발표와 대본
├── vlas-as-tools-seminar/
├── likelihood-seminar/
├── vae-seminar/
├── transformer-seminar/
├── tcn-seminar/
└── ssl-seminar/
    ├── index.html               # 전체 발표
    └── SPEAKER_SCRIPT.md        # 전체 대본
```

GitHub에는 발표 실행 파일, 최신 대본, 표지 이미지만 게시합니다.
편집 원본과 공부 기록은 로컬에 보존합니다.

</details>
