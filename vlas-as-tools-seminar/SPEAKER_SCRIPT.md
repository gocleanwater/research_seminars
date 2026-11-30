# VLAs-as-Tools — Towards Long-horizon Embodied Agents with Tool-Aligned VLA Models 발표 대본

## S001 · VLAs-as-Tools

오늘은 Towards Long-horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models라는 논문에서 제안한 VLAs-as-Tools를 소개하겠습니다. 한 줄로 요약하면, VLM이 긴 로봇 작업을 계획하고 VLA를 tool로 호출해 실행하는 방법입니다.

## S005 · 왜 이 논문을 읽었나

지난번 RLDX-1 발표에서 플러그 삽입 실험을 봤습니다. 여러 기술을 결합한 모델이었지만, 정밀하게 방향을 맞추고 여러 동작을 이어 가야 하는 작업은 여전히 어려웠습니다. 실제 로봇의 플러그 삽입 성공률은 33.3%였습니다.

그때 석사님께서 이런 취지로 질문하셨습니다. 사람이라면 꽂기 전에 플러그 모양부터 보고 어느 방향으로 맞출지 생각하는데, 그런 순서를 VLM이 정하고 로봇에게 하나씩 시켜 보면 어떻겠냐는 이야기였습니다. 그 질문을 듣고 비슷한 접근을 찾아보다가 이 논문을 읽게 됐습니다.

이 논문에서는 상위 VLM agent가 상황을 보고 작업 순서를 정한 뒤, 필요한 동작을 VLA에 맡깁니다. Codex나 Claude가 필요한 순간에 skill을 불러 쓰는 것처럼, 여기서는 agent가 집기나 옮기기를 맡은 VLA를 tool로 부릅니다. 저자들이 VLA tool-family interface라고 부르는 연결부를 통해 어떤 동작을 무엇에 할지 전달하고, 실행 중에는 진행 상태도 돌려받습니다. agent가 계획한 일을 실제 로봇 동작으로 이어 붙이는 방식이 흥미로워 이 논문을 발표하게 됐습니다. 그럼 기존 방식에서는 긴 작업이 왜 어려웠는지부터 보겠습니다.

## S009 · Research Background

먼저 기존 접근이 긴 작업에서 어디에 어려움을 겪는지 보겠습니다.

## S010 · 긴 로봇 작업의 계획과 실행

**화면 1/7 · Figure 1 전체 보기**

Figure 1의 왼쪽에는 긴 작업을 수행하는 기존 방식 두 가지가 나옵니다. 두 방식은 계획과 실행에서 강점이 서로 다릅니다. 가운데는 저자들이 그 강점을 어떻게 연결했는지, 오른쪽은 그 연결이 실행 중에 어떻게 작동하는지 보여줍니다. 먼저 왼쪽 위를 보겠습니다.

**화면 2/7 · End-to-end VLA**

먼저 긴 로봇 작업에서 어떤 문제가 생기는지 Figure 1의 왼쪽 위부터 보겠습니다.

End-to-end VLA는 카메라 관측과 언어 지시를 받아 로봇 행동을 만듭니다. 저자들이 지적하는 건 Diffusion Policy나 IMLE Policy, Flow-matching Policy와 같은 policy 하나가 행동 예측에 더해 목표를 해석하고, 장면을 파악하고, 여러 단계의 실행까지 조율해야 한다는 점입니다. 한 policy에 이렇게 많은 일이 모이면, 작업이 길어질수록 그 부담이 커집니다. 긴 작업에는 작업을 나누는 decomposition, 어디까지 했는지 아는 progress tracking, 실패했을 때의 failure recovery, 여러 기술을 잇는 skill composition이 필요하기 때문입니다. Figure 1의 왼쪽 위는 failure recovery가 어려운 상황을 보여주는 예시입니다. 물체를 집었다가 놓치면, end-to-end VLA가 상황에 맞춰 동작을 바꾸고 작업을 이어 가기 어렵다는 겁니다.

즉, End-to-End VLAs는 로봇 동작 자체는 잘 수행하지만 여러 단계가 이어지는 작업에서는 상황에 맞춰 다음 행동을 판단하기가 어렵습니다.

**화면 3/7 · Agent + rigid skills**

반대쪽 접근이 아래의 Agent + rigid skills입니다. SayCan이나 Code as Policies처럼 상위 planner가 목표를 나누고 skill을 골라 조합합니다. 계획은 잘 하지만, 실행에 쓰는 skill은 rule과 parameter를 사람이 설계하고 조정한 고정된 도구인 경우가 많습니다. 저자들은 그래서 실행의 적응성이 제한된다고 봅니다.

두 접근을 나란히 놓으면, 한쪽은 실행이 강하고 계획이 약하며, 다른 쪽은 계획이 강하고 실행이 약합니다. 저자들은 이것을 complementary gap이라고 부릅니다.

**화면 4/7 · VLAs-as-Tools**

이 그림은 논문에서 제안한 방법을 간단히 보여줍니다. 물체에 다가가 집은 뒤 지정된 곳에 놓는 작업을 예로 들었습니다. 왼쪽은 계획과 실행이 어떻게 연결되는지, 오른쪽은 그 작업이 시간에 따라 어떻게 진행되는지를 보여줍니다.

**화면 5/7 · 제안 구조 · VLM agent와 VLA tool family**

왼쪽 패널 전체를 보겠습니다. 위의 VLM agent는 전체 목표를 여러 동작으로 나누고, 지금 어떤 동작을 할지 정합니다. 왼쪽의 VLM과 VLA tool 사이부터 보시면, VLM이 Grasp, Open, Place 같은 tool을 호출합니다. 실행 중에는 tool이 progress feedback을 돌려줍니다.

아래쪽은 이 tool들이 어디서 나오는지 보여줍니다. 바탕이 되는 VLA 모델을 Tool-Aligned Post-Training, 줄여서 TAPT로 학습시켜 집기나 열기, 놓기처럼 동작별로 전문화한 tool을 만듭니다. 이 tool들이 가운데의 VLA tool family입니다.

**화면 6/7 · 실행과 replanning의 시간 흐름**

오른쪽 패널은 방금 본 왼쪽 구조를 시간 순서로 펼친 그림입니다. 위쪽 VLM loop에서는 처음 계획을 세우고, 가운데 interface로 tool call과 progress feedback을 주고받습니다. 아래쪽 VLA loop에서는 그 계획에 따라 물체에 다가간 뒤 잡습니다.

이 그림에서는 잡다가 물체를 놓칩니다. 그때 가운데의 event trigger가 올라오고 위쪽 VLM이 새 계획을 보냅니다. 아래쪽에서는 그 계획에 따라 물체를 다시 잡고, 지정된 곳에 놓아 작업을 마칩니다.

**화면 7/7 · 두 방식의 강점을 결합하면?**

앞에서 본 두 방식에는 각각 살릴 만한 강점이 있습니다. 기존 agent는 작업을 나누고 다음 동작을 정하는 데 강하고, VLA는 관측과 지시를 바탕으로 로봇 동작을 만들어 내는 데 강합니다. 그래서 저자들은 작업을 나누고, 진행을 추적하고, 실패에 대응하는 일을 상위 VLM에 맡겼습니다. 각 동작은 현재 관측과 호출 지시에 맞춰 움직이는 VLA tool이 맡도록 했습니다.

저자들의 제안을 가설로 풀어 쓰면 이렇습니다. VLM이 전체 작업을 조율하고, 각 동작을 학습된 VLA tool에 맡기면, 기존 두 방식이 각각 어려워했던 계획과 실행을 보완해 긴 작업을 더 잘 끝낼 수 있지 않을까, 하는 겁니다.

## S012 · Research Questions and Hypotheses

이 방식이 기대한 효과를 내려면 두 가지 문제를 풀어야 합니다. 저자들은 그 문제를 두 질문으로 정리합니다.

## S011 · 두 가지 질문

첫 번째 질문은 “TAPT를 거치면 VLA를 믿고 호출할 수 있을까?”입니다. 여기서 믿고 호출한다는 건, agent가 요청한 동작을 실제로 해 준다는 뜻입니다. Fang 등의 실험에서는 콜라를 집는 시범을 익힌 π₀.₅에 같은 장면에서 “환타를 집어”라고 지시했습니다. 열 번 중 한 번은 환타 대신 콜라를 집었습니다. agent가 올바른 지시를 보내도 VLA가 장면이나 시범에서 익숙해진 패턴을 따라 다른 물체를 집을 수 있다는 겁니다. 그래서 저자들은 TAPT로 호출 지시와 행동을 짝지어 학습하면, 바뀐 지시도 더 자주 달성할 것으로 봤습니다.

두 번째 질문은 “그런 tool들을 agent에 어떻게 연결해야 긴 작업을 이어 갈 수 있을까?”입니다. AtomicVLA나 RoboClaw 같은 연구에서도 이미 작업을 나누고 학습된 skill을 조합했습니다. 저자들이 짚은 한계는 이런 skill이 시스템 안의 실행 단위에 머무르는 경우가 많다는 점입니다. 이 논문은 agent가 보낼 호출에 동작 종류와 이번 지시를 함께 적습니다. 예를 들어 Grasp가 동작 종류라면, “환타를 집어”가 이번 지시입니다. 실행 중 돌아오는 progress로 현재 동작을 계속할지, 다음 동작으로 넘어갈지 판단하고, 진행이 막히면 agent에 다시 계획을 요청합니다. 실험에서는 이 연결까지 포함한 시스템이 긴 작업을 얼마나 잘 끝내는지 확인합니다.

발표에서는 Figure 2로 interface의 흐름을 먼저 보고, 그 흐름에 맞게 VLA를 학습시키는 TAPT로 넘어가겠습니다.

## S019 · Method

Figure 2에서 그릇을 서랍에 넣는 과정부터 보겠습니다.

## S020 · Figure 2: 호출과 피드백

**화면 1/12 · 그릇을 서랍에 넣기**

이제 Figure 2로 이 시스템이 실제로 어떻게 돌아가는지 보겠습니다. 왼쪽이 High-level VLM Agent, 가운데 초록색이 VLA Tool-Family Interface, 오른쪽 보라색이 VLA Tool-Family입니다. 맨 오른쪽 Execution 열에 이 그림의 예시가 있습니다. 그릇을 서랍에 넣는 작업인데, reach로 그릇에 다가가고, grasp로 그릇을 잡고, move로 그릇을 서랍 안으로 옮깁니다. 그림 시점에는 reach와 grasp가 Done이고 move가 Executing입니다.

이 그릇 예시에서 호출이 어떻게 만들어지고, 어디로 전달되고, 무엇이 돌아오는지 화살표를 따라 확대해서 보겠습니다.

**화면 2/12 · ① VLM agent가 호출을 정한다**

왼쪽 VLM agent는 카메라 관측과 “그릇을 서랍에 넣어라”라는 전체 목표를 받습니다. 위쪽 Available tools 화살표로 Tools definition bank에서 부를 수 있는 tool 목록도 받습니다. 장면을 파악하고, 이 예시에서는 작업을 그릇에 다가가기, 잡기, 서랍으로 옮기기로 나눕니다. 실행할 차례가 되면 Subtask series 경로를 따라 호출을 Tools router로 보냅니다.

이제 reach를 끝내고 grasp를 보낼 차례라고 해보겠습니다. 이때 agent가 무엇을 보고 무엇을 보내는지 Eq. (1)로 두 단계에 나눠 보겠습니다.

**화면 3/12 · Eq. (1) · 목표와 상태에서 호출을 만든다**

agent가 계속 기억하는 목표 $q$는 그릇을 서랍에 넣는 것입니다. 지금은 reach를 마쳤으니 agent가 보는 상태 $s_k$에는 현재 관측과 이전 호출, 돌아온 실행 feedback이 반영됩니다. 상위 agent $\Pi_\phi$는 이 목표와 상태를 바탕으로 이번 실행 요청 $c_k$를 정합니다. 여기서 $k$는 로봇이 한 번 움직일 때마다 올라가는 번호가 아니라 몇 번째 tool 호출인지를 뜻합니다.

그렇다면 “그릇을 잡아”라는 요청을 router에는 어떤 형태로 보낼까요? 같은 식의 뒷부분을 보면 두 항목으로 나뉘어 있습니다.

**화면 4/12 · Eq. (1) · 호출에는 무엇이 들어가나?**

호출 $c_k$는 두 항목의 쌍입니다. $g_k$가 grasp면 잡기 동작을 맡는 tool을 고르고, $z_k$가 ‘the bowl’이면 이번에 잡을 대상이 그릇이라는 뜻입니다. move 호출이라면 instruction에 ‘in the drawer’처럼 목적지도 들어갑니다. 오른쪽 $\mathcal G\times\mathcal Z$는 label 집합과 instruction 집합에서 하나씩 짝지어 호출 메시지를 표현한다는 뜻입니다.

이제 이 두 항목이 router에서 어느 쪽으로 가는지 그림으로 돌아가 보겠습니다.

**화면 5/12 · ② Router에서 두 갈래로**

Tools router에 도착한 호출이 두 갈래로 나갑니다. 위쪽 Tool-Family label은 오른쪽의 adapter 선택으로 이어집니다. label이 grasp니까 잡기용 adapter가 선택됩니다. 아래쪽 Subtask instruction은 VLA Backbone으로 가서 이번에 잡을 대상인 그릇을 지정합니다. Backbone에는 로봇의 Observation도 들어갑니다.

그림 위쪽의 보라색 화살표는 별도의 경로입니다. VLA 쪽의 tool 목록이 Tools definition bank에 등록되고, 앞에서 본 Available tools 경로를 따라 agent가 그 목록을 받습니다.

**화면 6/12 · ③ 선택된 tool이 실행한다**

오른쪽 확대 화면을 보겠습니다. 선택된 grasp adapter가 LoRA를 통해 공유 backbone에 보정을 더합니다. 그 상태에서 backbone이 관측과 ‘the bowl’이라는 instruction을 처리하고, Action Head가 로봇으로 보낼 행동을 만듭니다. 맨 오른쪽은 이런 호출들을 이어서 실행한 모습입니다. reach와 grasp는 이미 끝났고, 지금은 move를 실행하고 있습니다.

여기서 grasp 호출 하나만 떼어 보겠습니다. 그릇을 잡으려면 관측을 보고 팔과 그리퍼를 여러 번 움직여야 합니다. 이 관계를 Eq. (2)에서 한 시점의 행동과 호출 전체의 기록으로 나눠 씁니다.

**화면 7/12 · Eq. (2) · 한 시점의 행동을 만든다**

이 식의 $t$는 로봇 제어 시점입니다. 호출 번호 $k$ 하나 안에서 여러 $t$가 지나갑니다. grasp tool $T_{g_k}$는 $o_t$로 지금 손과 그릇이 어디에 있는지 보고, $z_k$로 이 호출에서 무엇을 잡는지 받습니다. $h_t$는 필요할 때 쓰는 짧은 실행 이력입니다. 이런 조건에서 policy가 내는 행동이 $a_t$입니다. 다음 시점에는 그때의 관측을 보고 행동을 이어갑니다.

**화면 8/12 · Eq. (2) · 호출 전체의 실행을 묶는다**

이번 grasp를 시작한 시점이 $t_k$이고, 그 호출의 실행 길이를 $H_k$라고 씁니다. 예를 들어 제어 행동이 두 번이라면 시작 관측에서 첫 행동을 하고, 다시 관측하고 두 번째 행동을 합니다. 마지막 행동 뒤 관측까지 포함하면 관측은 세 개, 행동은 두 개입니다. 식에서 관측 인덱스가 행동 인덱스보다 하나 더 가는 이유입니다. 한 호출에서 이렇게 이어진 관측과 행동을 묶은 것이 $\tau_k$입니다. 실제 실행 중에는 진행을 판단할 수 있도록 tool이 별도의 progress 신호도 보냅니다.

**화면 9/12 · ④ Progress가 돌아온다**

Figure 2 오른쪽 아래에 Progress Head도 있습니다. VLA가 한 번 추론할 때 행동 chunk와 현재 호출의 progress를 함께 냅니다. 별도의 모델 호출은 필요 없습니다. 값은 0에서 1 사이입니다. grasp 실행에서 값이 1에 가까우면, 모델은 이번 grasp의 끝에 가까워졌다고 예측한 겁니다. 그릇을 서랍에 넣는 전체 작업의 단계는 VLM이 실행 이력을 바탕으로 따로 추적합니다.

예측값은 보라색 Progress 경로를 따라 초록색 Feedback space로 갑니다. 한 시점의 값만 보면 잠깐 느려졌는지, 실제로 진행이 멈췄는지 알기 어렵습니다. 그래서 monitor는 Progress chunk에 쌓인 값의 흐름을 봅니다.

**화면 10/12 · ⑤ Monitor가 고르는 세 가지**

Progress monitor가 완료 기준을 충족했다고 판단하면 위쪽 Subtask completion 경로로 router에 알립니다. 그러면 계획에 있던 move로 넘어갑니다. 아직 기준에 닿지 않았어도 grasp가 계속 진행되면 같은 tool을 실행합니다. 기준에 닿기 전에 progress가 정체되면 왼쪽 Feedback 경로로 VLM에 알려 다음 동작을 다시 정하게 합니다. VLM이 매 제어 시점에 다시 추론하지 않아도 개입할 시점을 알 수 있는 이유입니다.

이 실행이 다음 호출을 고르는 데 어떻게 반영되는지를 Eq. (3)으로 보겠습니다.

**화면 11/12 · Eq. (3) · 실행 결과로 agent 상태를 갱신한다**

식 왼쪽은 실행 뒤 갱신된 상태 $s_{k+1}$입니다. 오른쪽의 $U$에는 이전 상태 $s_k$, 보낸 호출 $c_k$, 실행 trajectory $\tau_k$, 진행이나 완료를 알리는 feedback $r_k$가 들어갑니다. $\mathcal R$은 그런 feedback 메시지의 집합입니다. §3의 식은 어떤 정보를 반영하는지 표현하며, $U$의 구현이나 VLM에 전달하는 입력 형식까지는 정하지 않습니다.

예를 들어 정상적으로 grasp를 마쳤다면, 그릇을 잡는 단계가 끝났다는 사실을 반영합니다. 이렇게 갱신한 상태로 다음 호출을 정하는 것이 처음 본 Eq. (1)과 이어집니다.

**화면 12/12 · 다시 전체도로**

전체도로 돌아오겠습니다. 위쪽 경로로는 작업의 각 호출이 VLM에서 VLA tool로 가고, 아래쪽 경로로는 실행 중의 progress와 feedback이 돌아옵니다. 그러면 이 progress 값은 실제 실행에서 어떻게 움직일까요? 바로 다음 Figure 6에서 같은 pick 호출의 성공과 정체 사례를 보겠습니다.

## S033 · Progress: 완료와 정체

**화면 1/2 · 완료: threshold를 넘는다**

Figure 2에서는 progress가 monitor로 돌아오는 길을 봤습니다. Figure 6은 monitor가 판단에 쓰는 progress가 실제 실행에서 어떻게 움직이는지 보여줍니다. 두 줄 모두 같은 호출, pick("butter", "plate 1")입니다. 오른쪽 그래프의 가로축은 subtask control step, 세로축은 예측한 progress입니다.

위쪽은 성공한 rollout입니다. 왼쪽 세 장면 위에 시점과 progress가 적혀 있습니다. $t=0$에서 $p=0.02$, $t=290$에서 $0.42$, 그리고 잡기를 마친 $t=580$에서 $0.98$이고, 세 번째 장면에는 SECURED가 표시되어 있습니다. 그래프 (b)의 점선이 completion threshold $\tau=0.90$입니다. progress가 오르는 동안 monitor는 같은 tool을 계속 실행하고, 이 선을 넘으면 다음 tool로 넘어갑니다. 그래프에는 이 지점이 transition으로 표시되어 있습니다.

**화면 2/2 · 정체: 진행이 멈춘다**

아래쪽은 같은 호출이 실패한 rollout입니다. $t=0$에서 $0.02$, $t=315$에서 $0.39$, $t=635$에서도 $0.39$이고, 세 번째 장면에는 MISSED가 표시되어 있습니다. 그래프 (d)에서 progress는 threshold에 못 미친 채 평평하게 이어지고, 끝에 stall이 표시되어 있습니다.

저자들에 따르면 runtime monitor는 threshold 하나만 보지 않습니다. 연속된 샘플을 smoothing하고, 일정 시점 전과 비교한 progress 증가량, 즉 최근의 변화를 함께 봅니다. 그래서 완료 기준에 못 미친 채 증가가 멈추면 replanning을 요청합니다. 실패가 최종적으로 확정되기 전에 agent가 개입할 시점을 알 수 있는 것입니다. 이렇게 같은 pick 호출에서도 progress 흐름을 보고 다음 단계로 넘어가거나 계획을 다시 세웁니다. 이 흐름이 이어지려면 VLA가 각 호출에서 지정한 동작과 대상을 따라야 합니다.

## S030 · TAPT: 호출 단위 데이터

**화면 1/5 · TAPT의 세 단계**

지금까지 그릇을 서랍에 넣는 loop를 따라왔습니다. 이 loop는 VLA가 받은 호출을 그대로 실행한다는 전제 위에 있습니다. 그런데 grasp를 호출하면 VLA가 정말 요청한 그릇을 잡을까요? 앞에서 저자들은 기존 VLA가 호출된 지시보다 익숙한 장면 단서나 시범 데이터의 반복 패턴에 끌릴 수 있다고 했습니다. 또 보통의 VLA는 긴 작업 전체의 시범으로 학습됩니다.

TAPT, Tool-Aligned Post-Training은 이 문제에 대한 저자들의 답입니다. 실행할 때 부르는 단위 그대로 VLA를 학습시킵니다. 세 단계입니다. 첫째, 학습 데이터를 호출 단위로 다시 만듭니다. 둘째, tool-family label이 실제 실행 경로를 고르도록 residual adapter를 붙입니다. 셋째, 요청된 행동과 그 호출의 progress를 함께 학습합니다. imitation learning과 reinforcement learning 모두 이 호출 단위를 씁니다. 첫 단계부터 보겠습니다.

**화면 2/5 · Figure 7: 경계와 label은 다른 단계**

Figure 7은 시범 하나를 호출 단위 데이터로 바꾸는 automatic labeling pipeline입니다. 이 그림의 시범은 그릇을 접시에 놓는 작업으로, Figure 2와 목적지는 다르지만 reach, grasp, move 다음에 release가 붙는 같은 흐름입니다.

위쪽을 왼쪽부터 읽으면, 1번 raw trajectory video를 2번 multimodal video-language model이 먼저 전체적으로 봅니다. 아래 Trajectory-level context의 Global summary가 그 결과로, 그릇을 집어 접시 위에 놓는다는 요약입니다. 그다음 두 단계를 구별해야 합니다. 청록 상자의 3번 state-change-based segmentation은 구간을 어디서 자를지, 즉 경계 후보를 찾습니다. 주황 상자의 4번 definition-conditioned labeling은 잘린 구간마다 어떤 tool family인지 label을 정합니다. 5번이 그 결과인 invocation-aligned output입니다. 경계 후보부터 보겠습니다.

**화면 3/5 · 경계 후보: 그리퍼 전환과 상대 움직임**

아래쪽 그림의 주황 상자, Gripper 곡선에는 47번 프레임에 gripper closes, 98번 프레임에 gripper opens가 표시되어 있습니다. 저자들은 그리퍼가 열리고 닫히는 전환이 grasp와 release의 경계를 분명하게 준다고 설명합니다.

청록 상자의 Rel. trans. vel.과 Rel. ang. vel.은 end-effector와 물체 사이의 상대 이동 속도와 상대 각속도입니다. 그리퍼 상태가 같은 구간은 이런 움직임 변화로 나눕니다. 그림의 62번 경계에서는 그리퍼 곡선은 그대로이고, 상대 이동 속도가 오르기 시작합니다. 저자들은 이 움직임 단서가 push, pull, rotate처럼 비슷한 동작을 구분하는 데 쓰인다고 설명합니다. 다만 원문은 이 단서들이 경계를 제안할 뿐, 단서만으로 label을 정하지는 않는다고 밝힙니다.

**화면 4/5 · Family label: 전체 맥락과 Table 6 정의**

이제 4번, label을 정하는 단계입니다. 모델은 짧은 구간 영상, 앞에서 만든 전체 요약, 상태 변화 단서, 그리고 Table 6의 operational definition을 함께 받습니다. 화면은 Table 6의 앞 네 줄입니다. 주황 상자의 grasp는 end-effector가 물체 주위에 자리 잡은 뒤 그리퍼를 닫아 안정적으로 잡고, 그리퍼가 다 닫혀 물체가 end-effector와 함께 움직이면 구간이 끝난다고 정의됩니다. 모델은 접촉, 이동 방향, 물체의 변위, 종료 조건이 가장 잘 맞는 family를 고릅니다.

구간의 단서가 전체 맥락이나 family 정의와 충돌하면, label을 억지로 붙이지 않고 confidence를 낮추거나 사람의 manual review로 보냅니다. 이렇게 해서 Figure 7의 시범은 reach('bowl'), grasp('bowl'), move('on', 'plate'), release('bowl')의 네 구간이 됩니다.

**화면 5/5 · IL 단위와 RL 단위**

이렇게 만든 구간은 imitation learning과 reinforcement learning에 같은 단위로 쓰입니다.

IL 단위 $x_{\mathrm{IL}}$은 한 구간의 관측 $o_{1:T}$, 지시 $z$, tool label $g$, 행동 $a_{1:T}$, progress target $p^\star_{1:T}$를 묶은 것입니다. $T$는 그 구간의 길이입니다. 즉 grasp('bowl') 구간에서 어떤 행동을 했고 진행이 어땠는지를 가르칩니다.

RL도 전체 작업이 아니라 같은 호출 하나를 단위로 삼습니다. 그 호출이 시작될 상태에서 출발하고, 그 호출을 끝냈는지로 reward를 줍니다. 저자들의 표현으로는 IL은 호출 하나의 행동과 progress를 가르치고, RL은 agent가 실제로 그 호출을 부를 상태에서 그 호출을 끝낼 수 있는지를 봅니다. RL의 시작 상태와 reward는 실험에서 RL 결과를 보기 직전에 Appendix D의 식으로 자세히 보겠습니다.

## S031 · Tool-family residual adapter

**화면 1/3 · Label이 실행 경로를 고른다**

TAPT의 두 번째 단계입니다. label $g$는 VLA 안에서 무엇을 바꿀까요? 저자들은 label이 언어 토큰 하나로 덧붙여지는 데 그치면 안 되고, VLA의 실행 경로를 바꿔야 한다고 말합니다. grasp, release, pull, rotate는 같은 장면에서 일어날 수 있지만, 필요한 행동, 끝나는 조건, progress의 의미가 다르기 때문입니다.

그래서 grasp를 호출하면 grasp용 adapter를 씁니다. 청록 상자의 Tool-Family Residual Adapters에 tool마다 adapter가 하나씩 있고, 주황 상자처럼 선택된 adapter가 LoRA로 backbone에 더해집니다. Eq. (4)가 이 adapter를 정의합니다. 사전학습된 backbone의 선택된 linear layer $W$는 그대로 두고, tool family $g$마다 보정 $\Delta W_g$를 하나씩 둡니다. 이 보정은 두 작은 행렬 $B_g$와 $A_g$의 곱이고, rank가 $r$ 이하로 입력·출력 차원보다 훨씬 작습니다. 입력 feature $x$에 대해 layer는 $y=Wx+\Delta W_gx$를 계산합니다. $Wx$는 모든 tool이 공유하는 계산이고, $\Delta W_gx$는 grasp 같은 현재 tool에 맞춘 보정입니다. 어느 adapter를 쓸지는 label $g$가 결정적으로 정합니다.

**화면 2/3 · 호출 동안 adapter가 유지된다**

그러면 호출 하나 동안 행동은 어떤 policy에서 나올까요? 실행할 때 agent가 $c_k=(g_k,z_k)$를 보내면, 선택된 residual path는 그 호출이 끝날 때까지 유지됩니다. Eq. (5)는 앞의 Eq. (2)에서 tool을 $T_{g_k}$라고 썼던 것을, 공유 파라미터 $\theta$와 이번 호출의 adapter 파라미터 $\phi_{g_k}$로 이루어진 정책 $\pi_{\theta,\phi_{g_k}}$로 구체화한 식입니다. 입력은 똑같이 관측 $o_t$, 지시 $z_k$, 짧은 이력 $h_t$입니다. Progress Head도 같은 backbone feature를 씁니다.

저자들은 adapter가 low-rank라서 tool family를 늘려도 파라미터가 조금만 는다고 설명합니다. Appendix E.1의 Table 11에서 OpenVLA-OFT에 adapter를 붙이면, adapter 없는 OpenVLA-OFT 대비 파라미터는 1.09배, inference time은 1.07배입니다.

**화면 3/3 · 새 동작은 새 adapter로**

그렇다면 기존 tool로 할 수 없는 새 동작이 필요할 때는 어떻게 할까요? 저자들은 기존 family를 새로 조합해서 표현할 수 있는 작업이라면 planner가 새 호출 순서를 만들면 되지만, 사전학습과 adaptation 데이터에 없던 primitive는 새 시범이 있어야 한다고 말합니다. 시범이 생기면 backbone과 기존 adapter는 고정하고 새 tool의 adapter만 학습할 수 있습니다.

Appendix C.2의 Table 8이 이것을 시험합니다. Stage 1에서 reach, grasp, move, release, rotate 다섯 개를 배우고, Stage 2에서 pull, Stage 3에서 push를 추가합니다. 이전 데이터 replay 없이, 새 동작이 생길 때마다 전체 policy를 계속 fine-tuning하는 방식과 비교합니다. New는 새로 추가한 tool의 성공률, Ret.은 이전에 배운 tool의 보존율입니다.

청록 상자의 S3 New, 새로 배운 push의 성공률은 두 방식 모두 98.8%입니다. 차이는 주황 상자의 보존에서 납니다. Stage 3 뒤 기존 skill 보존율은 전체 fine-tuning이 86.4%, adapter만 추가한 방식이 97.6%이고, 일곱 family를 모두 쓴 최종 LIBERO-Long 성공률은 82.4%와 95.0%입니다. tool family를 얼마나 잘게 나누는지에 대한 Table 7 비교는 Q&A 뒤 보충 화면에 두었습니다.

## S032 · TAPT 학습 목표

**화면 1/3 · 행동과 progress를 함께**

앞에서 호출을 어떻게 잘라 데이터로 만들고, label로 어느 adapter를 고르는지 봤습니다. Figure 2에서 그 VLA가 내보낸 것은 행동과 progress였죠. TAPT의 imitation learning은 두 출력을 함께 학습합니다. 호출 하나를 학습할 때 각각 무엇과 비교할까요? Eq. (6)이 그 목표입니다. 데이터는 호출 단위로 정리한 corpus $\mathcal D^{\mathrm{inv}}_{\mathrm{mid}}$에서 뽑고, 한 샘플은 앞에서 본 $(o,z,g,a,p^\star)$입니다.

괄호 안의 첫째 항은 시범 행동의 negative log-likelihood입니다. label $g$로 고른 adapter 경로 $\pi_{\theta,\phi_g}$가 그 구간의 시범 행동 $a_t$를 재현하도록 학습합니다. 둘째 항은 Progress Head의 예측 $\hat p_t$와 target $p_t^\star$의 제곱오차를 구간 길이 $T$로 평균 낸 것이고, $\lambda_{\mathrm{prog}}$로 비중을 정합니다. Appendix A에 따르면 $\lambda_{\mathrm{prog}}=0.1$입니다. 두 항을 함께 최적화해서 VLA가 interface의 양쪽, 즉 호출을 실행하는 일과 progress를 돌려주는 일을 모두 배웁니다.

**화면 2/3 · Progress target은 시간 위치**

그럼 progress의 정답, target은 무엇일까요? Appendix A에 따르면 target은 $p_t^\star=(t-1)/(T-1)$, 구간 안의 정규화된 시간 위치입니다. 구간의 첫 프레임은 0, 마지막 프레임은 1이고, 그 사이는 시간에 따라 일정하게 오릅니다.

그래서 target은 물리적인 상태가 아니라 시간에서 옵니다. 예를 들어 grasp 시범 두 개가 있다고 하겠습니다. 두 시범 모두 절반이 지났어도, 하나는 이미 그릇을 잡았고 다른 하나는 아직 손을 맞추는 중일 수 있습니다. 두 프레임의 target은 모두 0.5입니다.

실행할 때는 Progress Head가 현재 backbone feature $b_t$에서 $\hat p_t=\psi_\omega(b_t)$로 progress를 예측합니다. Figure 6에서 0.39에 머문 값도 이 예측값입니다. 저자들은 이 값이 시간 위치로 학습한 temporal proxy라서, 물리적 실행 상태와 상관되지만 의미상의 완료를 정확히 보정한 값은 아니라고 밝힙니다.

**화면 3/3 · 학습 단계의 이름**

실험 표에서 이 학습 단계들이 이름으로 나오기 때문에 여기서 정리하겠습니다. IA는 invocation-aligned의 약자입니다. 먼저 IA Post-train은 benchmark에 맞추기 전에, 호출 단위로 나눈 공통 데이터 DROID-split에서 한 epoch 학습하는 중간 단계입니다. 다음 IA SFT는 LIBERO-Long-split, RoboTwin-split처럼 benchmark별 시범을 호출 단위로 나눠 supervised adaptation하는 단계입니다. “-split”은 앞의 pipeline으로 나눈 데이터라는 뜻입니다. RL을 쓰는 실험에서는 같은 호출 단위 reward를 GRPO로 최적화하고, 구현은 RLinf를 썼습니다.

Table 3과 Table 4에서 TAPT는 IA SFT, IA Post-train, residual adapters를 모두 켠 executor를 뜻합니다. Tool-family interface는 실행할 때의 구성이라 표에서 따로 켜고 끕니다.

## S034 · RL: 호출 하나를 연습하기

**화면 1/7 · 세 식이 답하는 질문**

앞에서는 시범을 보고 그릇 잡기 행동과 progress를 학습했습니다. RL을 적용하는 경우에는 같은 grasp 호출을 simulator에서 직접 시도해 보고, 정해진 시간 안에 그릇을 잡았는지에 따라 reward를 받습니다. Appendix D의 식을 따라, 이 호출 하나를 어디서 시작하고 어떻게 연습시키는지 보겠습니다.

화면의 세 식이 Appendix D의 원문 그대로입니다. 그릇 잡기, grasp(bowl)을 RL로 연습시킨다고 하면 정해야 할 것이 세 가지입니다. Eq. (7)은 어디서 시작하는지, Eq. (8)은 무엇을 성공으로 세는지, Eq. (9)는 무엇을 높이도록 학습하는지입니다. 여기서 $g$는 grasp, $z$는 bowl입니다. 한 식씩 보겠습니다.

**화면 2/7 · Eq. (7): 어디서 시작하나**

먼저 Eq. (7), grasp(bowl)은 어디서 연습을 시작할까요? 원문은 호출 $(z,g)$마다 하나의 bounded subtask MDP를 정의하고, 그 시작 분포가 이 호출이 시작되어야 할 상태에서 출발한다고 설명합니다. $\mathcal S^0_{z,g}$는 그런 상태들의 모음입니다. 이 상태는 시범의 구간 경계, 또는 앞 호출이 성공한 실행에서 얻습니다. grasp(bowl)이라면 전체 작업의 처음이 아니라, reach(bowl)이 끝나 손이 그릇 근처에 있는 상태입니다.

식의 오른쪽은 이 모음에 있는 상태 $\bar s$마다 같은 확률 $1/|\mathcal S^0_{z,g}|$을 주는 분포 $\rho_{z,g}$입니다. $\delta(s=\bar s)$는 $s$가 $\bar s$일 때만 값을 갖기 때문에, 결국 모음 안에서 하나를 고르게 뽑는다는 뜻입니다. 이렇게 뽑은 $s_0$가 이번 연습의 시작 상태입니다.

**화면 3/7 · Eq. (8): 무엇을 성공으로 세나**

다음은 Eq. (8), 무엇을 성공으로 셀까요? 호출마다 상태 기반 completion predicate $\psi_{z,g}(s)$가 있고, 값은 0 아니면 1입니다. RL 실험에서는 이것을 simulator state로 판정합니다. Table 9에 따르면 grasp는 목표 물체가 gripper에 잡혀 있는지를 접촉과 gripper 상태 정보로 확인합니다. LIBERO가 이미 정의한 공간 관계, 예를 들어 물체가 용기 안에 있거나 표면 위에 있는 조건은 LIBERO의 원래 predicate를 그대로 쓰고, reach나 grasp 같은 중간 호출에는 저자들이 상태 predicate를 추가했습니다.

여기서 $\tau=(s_0,a_0,\dots,s_H)$는 길이가 제한된 rollout입니다. 앞의 Figure 6에서는 threshold를 $\tau$로 썼는데, 여기서는 rollout을 가리키는 다른 기호입니다. Eq. (8)은 $t=0$부터 $H$까지 중 한 번이라도 $\psi_{z,g}(s_t)=1$이 되면 reward 1, 아니면 0을 줍니다. 즉 horizon 안에 한 번이라도 그릇을 실제로 잡으면 성공입니다. 이 판정은 학습할 때 simulator가 주는 값이고, 실행 중 monitor가 보는 Progress Head의 추정치와는 다른 값입니다.

**화면 4/7 · Eq. (9): 무엇을 높이나**

마지막으로 Eq. (9), RL은 무엇을 높이도록 학습할까요? 오른쪽 첫 줄이 답입니다. grasp(bowl)이라면 그릇 근처에서 시작해, 정해진 시간 안에 실제로 그릇을 잡을 확률을 높입니다.

식으로 보면, 아래 조건부터 읽습니다. 연습할 호출 $(z,g)$를 고르고, $\mathcal M_{z,g}$에서 policy $\pi_{\theta,\phi_g}(\cdot\mid z)$로 rollout $\tau$를 만듭니다. 이 rollout은 Eq. (7)의 시작 상태에서 출발합니다. 그리고 Eq. (8)의 reward $R$의 기대값을 가장 크게 만드는 $\theta$와 $\Phi$를 찾습니다. $\theta$는 공유 backbone입니다. $\mathcal M_{z,g}$와 $\Phi$는 원문에 따로 풀어 쓰여 있지 않은데, 이 식에서는 각각 그 호출의 bounded subtask MDP, 그리고 tool family별 adapter들로 읽을 수 있습니다. $R$은 0 아니면 1이므로, 기대 reward가 곧 그 호출을 horizon 안에 끝낼 확률입니다. 저자들은 RL 단계가 현재 호출의 expected completion을 최적화한다고 표현하고, 실험에서는 이것을 GRPO로 구현했습니다.

**화면 5/7 · GRPO: 같은 호출의 시도를 비교**

그러면 GRPO는 이 성공 확률을 어떻게 높일까요? GRPO, Group Relative Policy Optimization은 같은 조건에서 여러 번 시도한 결과를 그룹으로 묶고, 그룹 안에서 reward를 비교해 policy를 업데이트하는 방법입니다. 설명을 위해 같은 시작 상태에서 grasp(bowl)을 네 번 시도했다고 하겠습니다. 결과가 성공, 실패, 성공, 실패라면 reward는 $[1,0,1,0]$이고 평균은 0.5입니다. 네 번 중 두 번 성공했다는 뜻입니다.

평균보다 reward가 높은 두 시도는 양의 advantage를 받아 그 행동이 더 자주 나오도록, 낮은 두 시도는 음의 advantage를 받아 덜 나오도록 업데이트됩니다. 이렇게 하면 Eq. (9)의 성공 확률이 오르는 쪽으로 policy가 움직입니다. 이 계산 방식은 GRPO 원 논문의 설명이고, 이 논문에는 GRPO와 RLinf로 구현했다는 것까지 적혀 있습니다.

**화면 6/7 · Table 10: 손을 어디에 둘까**

다시 Eq. (7)의 질문으로 돌아가서, 그릇 잡기를 연습할 때 손을 어디에 둘까요? Table 10은 시작 상태 모음 $\mathcal S^0_{z,g}$를 어디서 가져올지 세 가지를 비교합니다. 왼쪽에 grasp(bowl)에서 각 줄이 어떤 자리인지 적었습니다.

첫째 줄은 전체 작업의 시작입니다. 첫 호출에는 맞지만, grasp를 여기서 시작하면 손이 그릇에서 멀리 있어서 앞 단계를 policy가 스스로 다시 해야 합니다. 둘째 줄은 초기 policy나 시범의 구간 경계, 즉 예전 reach가 끝난 자리입니다. 첫 번째 subtask RL은 이것으로 할 수 있지만, 앞의 subtask가 학습으로 바뀐 뒤에는 어긋날 수 있다고 적혀 있습니다. 셋째 줄은 학습한 tool들을 이어서 실행했을 때 생긴 경계, 즉 현재 reach가 끝난 자리입니다. 저자들은 이것이 호출 사이의 인계를 개선하고 전체 작업 성공률을 높인다고 적었습니다. 이 표는 수치 없이 정성적으로 비교한 것입니다.

왜 어긋날까요? 저자들은 앞 tool이 학습으로 바뀌면, 끝날 때의 gripper 자세, 물체와의 접촉, 접근 방향, 물체의 작은 위치가 원래 모음과 달라질 수 있다고 설명합니다. 즉 reach가 끝나는 자세가 바뀌면, grasp가 연습한 시작 자세와 어긋날 수 있습니다.

**화면 7/7 · Reset pool 갱신**

그래서 저자들은 시작 상태 모음을 갱신했습니다. subtask RL을 한 차례 한 뒤, 학습한 tool들을 이어서 실행하고, 앞 호출이 성공할 때마다 그 경계 상태를 저장해서 다음 RL의 $\mathcal S^0_{z,g}$로 썼습니다. 저자들에 따르면 실험에서 각각 좋아진 subtask를 이어 붙였더니 전체 작업 성공률이 오히려 떨어지는 경우가 있었고, 이 갱신으로 오래된 초기 pool만으로는 얻지 못한 전체 작업 성능을 되찾았습니다.

다만 처음부터 다양한 시작 자세로 연습시키는 방법과 이 갱신 방법의 비용이나 성공률, 그리고 환경이 바뀔 때 얼마나 자주 갱신해야 하는지는 비교되지 않았습니다. 이 질문은 Q&A 뒤 보충 화면에 정리해 두었습니다. 이제 실험에서 시범으로 학습했을 때와 호출 단위 RL로 학습했을 때 각각 어떤 결과가 나왔는지 보겠습니다.

## S039 · Experiments and Evaluation

이제 이 구조가 실제로 얼마나 잘 작동했는지 실험을 보겠습니다.

## S040 · 실험의 세 질문

저자들은 실험으로 세 가지를 묻습니다.

첫째, VLAs-as-Tools로 긴 작업을 더 잘 끝내는가입니다. 이 질문은 전체 작업의 success rate로 봅니다. 여기서 성공은 중간 subtask 하나가 아니라, 예를 들어 그릇이 최종적으로 서랍 안에 들어가야 성공입니다. Imitation learning은 Table 1, reinforcement learning은 Figure 3, 추가 benchmark는 Table 2, 실제 로봇은 Table 5입니다.

둘째, TAPT가 VLA를 호출 지시에 더 충실하게 만드는가입니다. 긴 작업의 성공만으로는 이걸 알 수 없기 때문에, invocation fidelity라는 별도 지표로 Table 3에서 봅니다. 셋째, 어떤 구성이 성능에 기여하는가는 Table 4의 ablation입니다. 여기에 더해 부록의 Table 14로, 실행 중 상위 VLM을 얼마나 자주 부르는지도 보겠습니다.

실험은 simulation의 다섯 benchmark와 지시 충실도를 보는 LIBERO-IF, 그리고 실제 Franka 로봇의 세 작업에서 이뤄졌습니다. 주요 backbone은 OpenVLA-OFT와 $\pi_{0.5}$이고, OpenVLA를 추가 baseline으로 씁니다. Appendix G에 따르면 같은 benchmark 안에서는 모든 방법에 같은 작업, 초기 상태, 평가 예산, 성공 조건을 적용했습니다.

## S041 · Table 1: IL 결과

**화면 1/3 · 세 가지 deployment mode**

Table 1은 imitation learning으로 benchmark에 맞춘 결과입니다. 먼저 비교 조건부터 보겠습니다. backbone마다 세 줄이 있고, Adaptation과 Deployment mode 열이 조건입니다.

Standalone은 SFT한 VLA를 하나의 task policy로 그대로 실행합니다. Direct planner는 같은 SFT VLA 위에 상위 planner가 주기적으로 언어 지시를 줍니다. 세 번째 줄이 제안 방식으로, TAPT로 학습한 VLA를 VLA tool-family interface로 agent와 연결합니다. 수치는 전체 작업 success rate이고, 빨간 괄호는 같은 backbone의 Standalone 대비 차이입니다. 열은 LIBERO-Long과, RoboTwin에서 Franka 한 팔로 수행할 수 있는 8개 작업을 모은 RoboTwin-SA입니다.

**화면 2/3 · LIBERO-Long 열**

LIBERO-Long 열을 위에서부터 보겠습니다. Standalone에서 Direct planner로 가면 OpenVLA는 77.2에서 77.0, OpenVLA-OFT는 92.0에서 80.2, $\pi_{0.5}$는 92.4에서 80.4로 바뀝니다. 각각 −0.2, −11.8, −12.0%p입니다. 반면 TAPT + interface는 82.4, 95.6, 97.2로, Standalone보다 5.2, 3.6, 4.8%p 높고 세 줄 가운데 가장 높습니다.

저자들은 이 결과를, 표준 SFT policy를 agent loop 안에 넣는 것만으로는 부족하고, executor를 호출에 맞게 학습시키는 것이 주된 이득이라고 해석합니다.

**화면 3/3 · RoboTwin-SA 열**

RoboTwin-SA 열입니다. OpenVLA-OFT는 16.88에서 48.75로 31.87%p, $\pi_{0.5}$는 39.38에서 62.50으로 23.12%p 올랐습니다. 저자들이 말하는 최대 +31.87%p가 이 칸입니다. 다만 절대 성공률은 각각 48.75%와 62.50%입니다.

주황 상자의 OpenVLA는 다르게 읽어야 합니다. 제안 방식 5.00%는 Standalone 1.88%보다 3.12%p 높지만, Direct planner 13.80%보다는 8.80%p 낮습니다. 이 8.80%p는 표에서 계산한 차이입니다. 즉 이 칸에서는 Standalone 대비 개선은 있지만 세 조건 중 가장 높지는 않고, 본문과 Appendix G는 이 경우의 원인을 따로 설명하지 않습니다.

## S042 · Figure 3: RL 결과

**화면 1/2 · LIBERO-Long에서 단계별 추가**

Table 1에서는 시범으로 학습한 결과를 봤습니다. Figure 3 (a)는 강화학습으로 학습한 결과를 LIBERO-Long에서 네 조건으로 비교합니다. Standard RL은 긴 작업 전체의 성공에 reward를 줍니다. Invocation-aligned RL은 Method에서 본 것처럼 호출 하나의 성공에 reward를 주고, TAPT는 여기에 TAPT 구성을 더하며, 마지막 줄은 interface까지 붙인 전체 구성입니다.

OpenVLA-OFT는 78.8, 79.0, 80.0, 82.6이고, $\pi_{0.5}$는 80.0, 89.0, 89.2, 91.2입니다. 전체 구성은 Standard RL보다 각각 3.8, 11.2%p 높고, interface를 붙인 마지막 단계만 보면 TAPT 대비 2.6, 2.0%p 높습니다. 저자들은 이 마지막 차이를 high-level planning과 agent–tool interaction의 이득으로 봅니다.

**화면 2/2 · CALVIN의 기존 subtask 구조**

(b)는 CALVIN입니다. 여기서는 저자들의 데이터 분할 대신, CALVIN이 원래 제공하는 subtask annotation으로 Eq. (7)의 시작 상태와 Eq. (8)의 reward를 정했습니다. 성공 판정도 CALVIN의 상태 기반 판정을 그대로 씁니다. $\pi_{0.5}$로 Standard RL 76.0에서 Invocation-aligned RL 78.8, 전체 TAPT 82.3으로 올랐습니다. 저자들은 이 결과로 개선이 자신들의 데이터 분할 방식에만 묶여 있지 않다고 해석합니다.

## S043 · Table 2: 최신 벤치마크

Table 2는 더 최근의 long-horizon benchmark 두 개입니다. RoboMemArena는 기억이 필요한 여러 단계 실행을, RoboLab-120은 시각, 관계, 절차의 일반화를 봅니다. 비교 대상은 같은 $\pi_{0.5}$ baseline이고, 두 조건 모두 2,500 step 한도에서 같은 seed로 평가했습니다.

여기에는 지표가 둘입니다. Full-task SR은 전체 작업 성공률이고, Partial progress는 필요한 단계 중 몇 개를 마쳤는지의 평균입니다. 이 partial progress는 평가 지표라서, 앞에서 본 Progress Head의 출력과는 다른 값입니다.

RoboMemArena는 성공률이 26.15에서 30.00으로 3.85%p, partial progress가 48.99에서 58.16으로 9.17%p 올랐습니다. RoboLab-120은 28.5에서 34.8로 6.3%p, 36.7에서 42.8로 6.1%p 올랐습니다. 개선 폭과 함께 보면, 전체 성공률 자체는 30.00%와 34.8%입니다.

저자들은 RoboMemArena의 한 복구 사례도 보고합니다. tool 호출은 끝났는데 물리적 목표는 아직 충족되지 않았을 때, agent가 이 불일치를 감지해 남은 계획을 다시 만들고 실패한 pick-and-place를 다시 호출해 작업을 마쳤다는 설명입니다.

## S044 · 실제 Franka 결과

**화면 1/2 · 세 작업**

실제 로봇 실험입니다. Franka Research 3 한 대와 정면 RealSense D435 카메라 한 대를 썼고, wrist camera는 없습니다. Figure 4가 세 작업입니다.

왼쪽 위 Simple은 빨간 큐브를 왼쪽 그릇에, 노란 큐브를 오른쪽 그릇에 넣는 작업으로, 표준 tool 호출 8회입니다. 오른쪽 위 Conditioned는 빨강을 노랑 위에 쌓고, 원래 배치로 되돌린 뒤, 이번에는 노랑을 빨강 위에 쌓습니다. 호출 12회입니다. 아래 Long은 쌓기와 그릇 옮기기, 큐브 넣기를 두 번 이어가는 작업으로 호출 24회입니다.

두 방법은 작업마다 같은 30개 시범으로, A100 8대에서 30K step씩 학습했고, 추론은 RTX 4090 한 대에서 했습니다. 같은 20개 초기 배치에서 평가했고, 성공은 작업마다 정한 최종 상태 조건으로 판정했습니다. 시간 한도는 Simple과 Conditioned가 60초, Long이 120초입니다.

**화면 2/2 · Table 5**

Table 5가 결과입니다. 왼쪽이 fine-tuned $\pi_{0.5}$, 오른쪽이 VLAs-as-Tools이고, 20회 중 성공 횟수입니다. Simple은 4회에서 13회입니다. Conditioned에서는 빨강을 노랑 위에 안정적으로 쌓고, 원래 배치로 되돌린 뒤, 이번에는 노랑을 빨강 위에 안정적으로 쌓아야 성공입니다. 이 기준으로 1회에서 13회가 되었습니다. Long은 5회에서 9회이고, 평균 성공률은 16.7%에서 58.3%입니다.

저자들은 Conditioned를 가장 분명한 근거로 꼽습니다. 같은 장면이 서로 다른 작업 단계에서 다시 나타나고, 그 단계마다 다음 행동이 다르기 때문에, 완료한 단계를 추적하는 planner가 필요하다는 설명입니다. 이 질문은 발표 뒤 예상 질문에서 Figure 4와 함께 다시 보겠습니다. Long은 9/20, 45%로 세 작업 중 가장 낮습니다.

## S045 · Table 3: Invocation fidelity

**화면 1/2 · LIBERO-IF와 두 지표**

두 번째 질문, TAPT가 호출 지시에 더 충실하게 만드는가입니다. 저자들은 긴 작업의 성공만으로는 VLA가 agent에게 더 믿을 만한 tool이 되었는지 알 수 없다고 말합니다. 그래서 LIBERO-IF를 만들었습니다.

LIBERO-IF는 LIBERO-10의 익숙한 장면을 그대로 두고, 호출하는 목표를 바꾼 10개 작업입니다. 대상 물체나 공간 관계, 멈출 지점을 바꿉니다. 상위 계획은 고정하고 executor의 TAPT 구성만 하나씩 켭니다.

지표는 둘입니다. Faithful은 새 지시를 해냈는지 봅니다. 성공 뒤에도 계속 실행해서 익숙한 원래 목표까지 수행하는지 확인하는 게 Biased이고, Appendix G에 따르면 이렇게 이어서 실행하는 구간의 길이는 100입니다. 표의 Non-biased는 100%에서 그 비율을 뺀 값입니다.

**화면 2/2 · TAPT 구성을 켤 때**

Table 3에서 첫 줄은 TAPT 구성이 하나도 없는 executor, 마지막 줄은 IA SFT, IA Post-train, residual adapters를 모두 켠 전체 TAPT입니다.

첫 줄과 마지막 줄을 비교하면, OpenVLA-OFT는 Faithful이 19.4에서 54.0으로 34.6%p, Non-biased가 31.2에서 47.4로 16.2%p 올랐습니다. $\pi_{0.5}$는 Faithful이 24.8에서 54.8로 30.0%p, Non-biased가 39.6에서 54.6으로 15.0%p 올랐습니다. 초록에서 말한 Non-biased Rate +15.0이 이 값입니다. 중간 줄을 보면 구성을 하나씩 켤 때마다 Faithful이 올라가고, 바로 윗줄 대비 가장 큰 증가는 residual adapters를 켠 마지막 줄에서 나옵니다. 이것은 표에서 계산한 차이로, OpenVLA-OFT +13.4, $\pi_{0.5}$ +16.6%p입니다.

저자들은 executor가 요청된 호출을 더 자주 따르고, 원래 학습 작업으로 되돌아가는 경향이 줄었다고 해석합니다. 전체 TAPT 뒤에도 Faithful Rate는 두 backbone 모두 54% 수준입니다.

## S047 · Figure 5: 실패 복구

Figure 5는 실패 복구의 정성 사례입니다. 지시는 모카포트 두 개를 스토브 위에 올리는 것입니다.

위 줄 SFT baseline에서는 저자 설명에 따르면 왼쪽 모카포트를 떨어뜨린 뒤에도 원래 궤적을 계속 이어가고, 노란 띠처럼 외부 계획 없이 복구하지 못해 Task fail로 끝납니다.

아래 줄 TAPT + Agent Loop에서는 각 장면 아래에 호출이 적혀 있습니다. Release(left moka pot) 다음, 빨간 글씨로 표시된 Reach(right moka pot)부터 노란 띠가 시작되고, 띠에는 progress 이상이 agent의 replanning을 일으켜 subtask를 회복했다고 적혀 있습니다. 호출은 Drawback(reach), 다시 Reach(right moka pot), Grasp(right moka pot)로 이어지고, Move(on the stove)와 Release(right moka pot)로 작업을 마칩니다. 저자들은 본문에서 agent가 progress feedback으로 실패한 잡기를 감지하고, 물러난 뒤 해당 VLA tool을 다시 호출했다고 설명합니다. 그리고 이것을 실행 오류가 긴 작업 전체로 번지지 않고 해당 subtask 안의 국소적인 수정으로 해결된 사례로 제시합니다.

## S048 · Table 14: VLM 호출 수

Figure 5처럼 progress가 replanning을 일으키는 구조라면, 상위 VLM은 실제로 얼마나 자주 불리게 될까요? Appendix E.2의 Table 14가 이것을 셉니다. 비교하는 두 방식은 VLM이 5 step마다 실행을 직접 확인하는 Direct VLM monitoring과, interface에서 progress가 replanning을 요청할 때만 VLM을 부르는 방식입니다. 두 방식 모두 처음 계획을 세우는 호출은 빼고, 실행 중의 호출만 episode 평균으로 셉니다.

주황 상자의 OpenVLA-OFT 줄에서 청록 상자의 두 호출 수를 보면, 호출은 평균 58.2회에서 0.304회로 줄었습니다. 로봇이 응답을 기다리며 멈추는 구조라면 대기 시간도 줄 수 있습니다. 전체 작업 시간은 이 실험에서 따로 측정하지 않았습니다.

왼쪽의 Intervene Freq.는 replanning을 한 번이라도 요청한 episode의 비율로 12.2%이고, Replan SR은 그 episode들 가운데 최종 성공한 비율로 34.4%입니다. 두 값은 분모가 다릅니다. 저자들은 structured progress feedback이 적은 VLM 호출로 복구를 돕는다고 해석합니다.

## S049 · Ablation

이제 Table 4에서 각 구성을 켜고 끌 때 성공률이 어떻게 달라지는지 보겠습니다.

## S046 · Table 4: Ablation

**화면 1/3 · TAPT 구성을 하나씩**

세 번째 질문, 어떤 구성이 기여하는가입니다. Table 4는 LIBERO-Long 전체 작업 success rate이고, 왼쪽 체크가 켠 구성입니다. 위 네 줄은 interface 없이 TAPT 구성만 차례로 켭니다.

첫 줄 기본은 92.0과 92.4입니다. IA SFT를 켜면 두 backbone 모두 1.0%p 올라 93.0과 93.4가 됩니다. IA Post-train을 더하면 OpenVLA-OFT는 94.2로 오르지만, $\pi_{0.5}$는 93.4에서 91.2로 2.2%p 내려갑니다. 저자들은 공개된 post-training 데이터가 $\pi_{0.5}$의 원래 고품질 학습 분포와 덜 맞았기 때문일 가능성을 제시합니다. 이 원인을 따로 검증한 실험은 없습니다. residual adapters를 켜면 94.8과 96.0이 되어, $\pi_{0.5}$의 하락도 회복됩니다.

**화면 2/3 · 기본 SFT에 interface 추가**

아래 두 줄이 interface의 효과를 봅니다. 여기서는 interface를 어떤 executor에 붙였는지에 따라 두 쌍으로 나눠 비교해야 합니다.

첫 번째 쌍은 첫 줄과 다섯째 줄입니다. 첫 줄은 TAPT 구성도 interface도 켜지 않은 기본 SFT 조건이고, 다섯째 줄은 여기에 interface만 붙인 조건입니다. $\pi_{0.5}$ 열에서 92.4%가 80.4%로 12.0%p 내려갔고, OpenVLA-OFT도 92.0%에서 80.2%로 11.8%p 내려갔습니다.

**화면 3/3 · 전체 TAPT에 interface 추가**

두 번째 쌍은 넷째 줄과 마지막 줄입니다. 넷째 줄은 IA SFT, IA Post-train, residual adapters를 모두 켠 전체 TAPT이고, 마지막 줄은 여기에 interface를 더한 조건입니다. $\pi_{0.5}$는 96.0%에서 97.2%로 1.2%p, OpenVLA-OFT는 94.8%에서 95.6%로 0.8%p 올랐고, 이 줄이 표에서 가장 높습니다. 아래에 두 쌍을 같은 단위로 나란히 적었습니다. 차이는 모두 표에서 계산한 %p입니다.

같은 interface라도 학습하지 않은 executor에 붙이면 떨어지고, TAPT로 맞춘 executor에 붙이면 오른 것입니다. 저자들은 planner로 감싸는 것만으로는 정렬되지 않은 executor를 믿을 수 있게 만들 수 없고, 호출에 맞춘 실행과 양방향 agent–tool interaction이 상호보완적이라고 해석합니다.

## S054 · Conclusion

전체 작업 성공률과 호출 지시 준수 결과를 정리하겠습니다.

## S050 · 주요 결과 정리

저자들은 VLAs-as-Tools를, 계획 능력을 가진 multimodal agent 아래에서 VLA를 호출 가능한 전문 executor로 쓰는 framework로 정리합니다. 긴 작업의 decomposition, progress monitoring, recovery는 VLM agent가 맡고, VLA tool은 범위가 정해진 로봇 실행만 맡습니다. TAPT는 invocation fidelity를 높이면서, 사전학습에서 얻은 의미 능력을 버리지 않고 tool을 전문화하는 방법입니다.

저자들은 결론에서 작업 성공률, 지시 정렬, few-shot adaptation, planner 강건성이 개선되었다고 말합니다. 각각을 실험에 연결하면 이렇습니다. 작업 성공률은 simulation 다섯 benchmark의 Table 1, Figure 3, Table 2에서 보았고, 초록은 $\pi_{0.5}$의 평균 향상을 8.9%p로 요약합니다. 실제 Franka에서는 로봇 한 대, 카메라 한 대로 세 작업을 작업마다 20회 평가해, 평균 16.7%에서 58.3%가 되었습니다. 지시 정렬은 LIBERO-IF의 Table 3입니다. few-shot adaptation은 LIBERO-Long의 Table 12로, 10-shot OpenVLA-OFT에서 최대 11.5%p였습니다. planner 강건성은 실제 로봇이 아니라 LIBERO-Long에서 따로 한 Table 13 실험으로, OpenVLA-OFT tool을 고정하고 상위 VLM 네 종을 바꿨을 때 95.0에서 95.6% 사이였습니다.

## S055 · Limitations

이 결과를 해석할 때 저자들이 밝힌 검증 범위와 한계도 짚겠습니다.

## S056 · 저자가 밝힌 한계

저자들이 결론에서 직접 밝힌 한계는 두 가지입니다.

첫째, 실제 로봇 검증은 로봇 한 대, 카메라 한 대, tabletop 작업 세 개에 한정되어 있습니다. 더 넓은 환경은 future work로 남겨 두었습니다.

둘째, 사전학습과 adaptation 데이터에 없던 primitive는 여전히 새 demonstration이 필요합니다. 기존 tool을 다시 조합해서 할 수 있는 작업이라면 planner가 새 호출 순서를 만들 수 있지만, 아예 새로운 동작은 시범이 있어야 합니다. 시범이 생겼을 때 새 adapter만 학습해 추가하는 방법은 앞에서 본 Appendix C.2의 Table 8입니다.

이와 함께 Appendix A에서 저자들은 progress의 성격을 밝혀 둡니다. progress는 시간 위치로 학습한 temporal proxy이기 때문에, 물리적 실행 상태와 상관된 값이지 의미상의 완료를 정확히 보정한 값은 아니라고 말합니다.

## S057 · My Takeaways

마지막으로 논문을 읽으며 남은 두 가지 질문을 말씀드리겠습니다.

## S058 · Tool 사이를 잇는 데 남은 질문

저는 앞 동작이 끝나는 자세가 새 환경에서 달라져도, 뒤 동작이 자연스럽게 이어질지가 궁금했습니다. 예를 들어 그릇 잡기를 처음부터 여러 위치와 각도에서 연습시키면, reset-state pool을 다시 모으는 부담을 줄일 수 있을까요?

또 VLM을 부르는 횟수가 줄었으니, 실제로 동작 사이의 전환과 전체 작업이 얼마나 빨라지는지도 보고 싶었습니다. 처음에 이야기한 플러그처럼 방향을 맞추고 여러 동작을 이어 가야 하는 작업이라면, 성공률과 함께 전환에 드는 시간도 재 보면 좋겠다고 생각했습니다.

## S060 · Q&A

들어 주셔서 감사합니다. 질문 받겠습니다.

## S070 · 예상 질문: 왜 상위 agent?

**화면 1/2 · 같은 장면, 다른 다음 호출**

예상 질문입니다. VLA도 매 순간 새 관측을 보고 움직이는 closed-loop policy인데, 왜 상위 agent가 따로 필요할까요? 논문에서 이 질문에 답하는 장면이 두 가지 있습니다. 첫째는 stage tracking, 어디까지 했는지를 추적하는 일입니다.

Figure 4의 Conditioned 과제를 보겠습니다. 로봇은 빨간 큐브를 노란 큐브 위에 쌓고, 빨간 큐브를 원래 자리로 되돌린 뒤, 이번에는 노란 큐브를 빨간 큐브 위에 쌓아야 합니다. 그러면 첫 번째 장면과 세 번째 장면처럼, 원문에도 Same scene으로 표시된 같은 배치가 다시 나타납니다. 처음에는 빨간 큐브를 집어야 했지만, 이번에는 노란 큐브를 집어야 합니다. 저자들은 같은 시각 입력이 서로 다른 작업 단계에서 나타나고 단계마다 필요한 다음 행동이 다르기 때문에, 명시적인 작업 상태가 없는 end-to-end policy는 이 두 상태를 구별하기 어렵다고 설명합니다. VLAs-as-Tools에서는 planner가 완료한 단계를 추적해 맞는 tool을 부릅니다.

그 결과가 Table 5의 Conditioned 줄입니다. 두 번의 쌓기를 모두 안정적으로 끝내야 성공으로 셌고, fine-tuned $\pi_{0.5}$는 20회 중 1회, VLAs-as-Tools는 13회 성공했습니다. 저자들은 부록 Figure 8의 rollout도 기준선이 같은 장면이 반복된 뒤 잘못된 단계를 반복한 예로 설명합니다. 다만 그림의 정지 장면만으로 위쪽 rollout의 구체적인 실패 원인을 확인하기는 어렵습니다.

**화면 2/2 · 실패 뒤 다시 호출**

둘째는 replanning입니다. 앞에서 본 Figure 5의 아래 줄입니다. 주황 상자 안에서, 빨간 글씨의 Reach(right moka pot)부터 노란 띠가 시작되고, 띠에는 progress 이상이 agent의 replanning을 일으켜 subtask를 회복했다고 적혀 있습니다. 호출은 Drawback(reach)로 물러난 뒤, 다시 Reach(right moka pot), Grasp(right moka pot)로 이어지고, 청록 상자가 그 세 장면입니다. 저자들은 agent가 progress feedback으로 실패한 잡기를 감지하고, 물러난 뒤 해당 VLA tool을 다시 호출했다고 설명합니다. 반대로 SFT baseline은 모카포트를 떨어뜨린 뒤에도 원래 궤적을 이어가다 실패했고, 저자들은 이를 하나로 이어진 rollout이 앞에서 생긴 상태 변화에 맞춰 뒤의 행동을 고치지 못한 사례로 봅니다.

정리하면, VLA tool은 지금 호출을 실행하고, progress는 그 호출이 멈추는지를 알려 주며, 상위 VLM agent는 어떤 단계를 끝냈는지 추적하고 문제가 생기면 다음 호출을 다시 정합니다. Conditioned 과제는 단계 추적이, Figure 5는 replanning이 필요한 경우를 보여 줍니다.

## S071 · 보충: tool family 구성·비용

**화면 1/2 · Table 7: taxonomy 비교**

S031에서 미뤄 둔 질문입니다. tool family를 다르게 나누면 얼마나 달라질까요? Appendix C.1의 Table 7은 $\pi_{0.5}$로 LIBERO-Long에서 두 taxonomy를 비교합니다. pick, place, open, close, rotate 다섯 개의 Coarse는 96.6%, 지금 쓰는 reach, grasp, move, release, pull, push, rotate 일곱 개는 97.2%로, 표에서 계산하면 0.6%p 차이입니다. 두 목록은 나누는 정도뿐 아니라 구성도 다릅니다. 저자들은 이 작은 차이를 근거로 성능이 정확한 taxonomy 선택에 크게 민감하지 않고, 움직임과 접촉 primitive를 나누는 것이 유용한 inductive bias가 된다고 해석합니다.

**화면 2/2 · Table 11: adapter 비용**

Appendix E.1의 Table 11은 adapter의 비용입니다. 모든 값은 adapter 없는 OpenVLA-OFT를 1로 둔 배수입니다. OpenVLA-OFT에 tool family adapter를 붙이면 파라미터 1.09배, inference time 1.07배로, 저자들 표현으로 9%와 7% 증가입니다. $\pi_{0.5}$는 파라미터 0.44배에서 0.50배, inference time 1.26배에서 1.34배인데, 이 값도 OpenVLA-OFT 기준 배수입니다. 이 표는 모델의 inference time이고, tool 사이 전환이나 전체 작업 시간은 따로 보고되지 않았습니다.

## S072 · 보충: RL 성공 판정

S034에서 grasp의 성공 판정만 말씀드렸는데, Table 9 전체입니다. Move는 LIBERO가 원래 가진 포함 관계나 표면 위 관계를 그대로 쓰고, reach, grasp, release, rotate, push는 저자들이 로봇과 물체 상태로 predicate를 추가했습니다. 예를 들어 reach는 end-effector가 대상에서 작업별 거리 threshold 안에 들어오면, rotate는 스토브 손잡이 각도 같은 관절 상태가 작업별 기준을 넘으면 성공입니다. 이 판정은 RL reward를 주는 데 쓰이고, 실행 중 Progress Head의 추정치와는 다른 것입니다.

## S073 · 보충: few-shot·planner 교체

**화면 1/2 · Table 12: 적은 시범**

Table 12는 benchmark에 맞추는 SFT 시범 수를 10개, 20개로 줄였을 때의 LIBERO-Long 결과입니다. 저자들은 invocation-aligned post-training이 재사용할 수 있는 호출 의미를 만들었다면, 적은 시범으로도 성능을 회복할 것이라고 보고 이 실험을 했습니다. OpenVLA-OFT는 10-shot에서 8.0%가 19.5%로 11.5%p, 20-shot에서 33.8%가 36.4%로 2.6%p 올랐습니다. $\pi_{0.5}$는 10-shot 43.4%에서 49.8%, 20-shot 60.0%에서 65.6%로 각각 6.4, 5.6%p 올랐습니다. 가장 큰 향상인 11.5%p의 절대 성공률은 19.5%입니다.

**화면 2/2 · Table 13: planner 교체**

Table 13은 OpenVLA-OFT VLA tool family를 고정하고 상위 VLM만 바꾼 LIBERO-Long 결과입니다. Gemini 3 Flash 95.6%, GPT 5.4 95.4%, Qwen3.5-397B-A17B 95.4%, Qwen3VL-235B-A22B 95.0%로 차이는 0.6%p 이내입니다. 저자들은 interface가 특정 planner 하나에 묶여 있지 않다고 해석합니다. 이 값은 전체 시스템의 성공률이고, planner를 따로 학습했는지나 개별 subtask 선택의 정확도는 본문과 부록에서 확인되지 않았습니다.

## S074 · 보충: 후속 질문

**화면 1/2 · 학습과 progress**

발표 중 짚은 후속 질문을 원문에서 확인한 것과 보고되지 않은 것으로 나눠 두었습니다.

첫째, 처음부터 grasp를 다양한 위치와 각도에서 연습시키면 reset pool을 갱신할 필요가 줄까요? 원문은 한 차례 RL 뒤 실제 경계 상태로 갱신하는 절차와 그 효과를 Table 10에서 수치 없이 정리합니다. 시작 상태를 다양화하는 방법과 갱신하는 방법의 데이터 수집·학습 비용과 성공률, 그리고 배포 후 물체나 배치가 바뀔 때 얼마나 자주 갱신해야 하는지는 비교되지 않았습니다.

둘째, progress threshold 0.90은 어떻게 정했고, progress는 얼마나 정확할까요? Figure 6은 $\tau=0.90$을 표시하고, monitor는 smoothing과 최근 progress 증가량을 함께 씁니다. 저자들은 progress를 temporal proxy라고 설명합니다. 0.90을 고른 근거, 연속 샘플 수나 비교 시점의 길이, 그리고 너무 일찍 또는 늦게 다음 tool로 넘어가는 비율은 보고되지 않았습니다.

**화면 2/2 · 실행 시간과 확장**

셋째, VLM 호출이 줄면 작업 전체도 빨라질까요? Table 14는 실행 중 VLM 호출 수, Table 11은 정규화된 모델 inference time, Appendix F는 실제 로봇의 시간 한도 60초와 120초를 보고합니다. 하지만 tool 사이를 전환하는 데 걸리는 시간이나 작업 전체의 평균 소요 시간은 보고되지 않았습니다.

넷째는 논문의 내용이 아니라 공부하면서 나온 후속 아이디어입니다. 여러 tool을 동시에 호출할 수 있을까요? 논문의 설계에서는 monitor가 현재 활성 호출 하나의 progress를 보고, 그 호출이 끝나면 다음 호출로 넘어갑니다. 예를 들어 두 팔이 서로 간섭하지 않는 작업이라면 병렬 호출을 생각해 볼 수 있지만, 그러려면 호출 사이의 의존성, 공간 충돌, 한쪽이 실패했을 때의 처리를 정해야 합니다. 원문은 이런 방식을 구현하거나 평가하지 않았습니다.

