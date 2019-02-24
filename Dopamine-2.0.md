> 현재 진행 중인 문서입니다.

> 아직 영어가 서툴러서 오역이 생길 수 있습니다. 
머신러닝 및 딥러닝에 대한 지식이 깊이 않은 관계로, 잘못된 번역이 발생할 수 있습니다. 

> 위의 2가지 중에 한가지라도 보이는 경우에 이슈를 통해서 조언을 남겨주시면 반영하도록 하겠습니다.

원문 : https://opensource.googleblog.com/2019/02/dopamine-2.0.html

# 도파민 2.0: 자기강화학습 연구를 위한 더욱 유연함을 제공하는 라이브러리

2019년 2월 6일, 수요일

[강화학습(Reinforcement learning (RL))](https://ko.m.wikipedia.org/wiki/강화_학습)은 머신 러닝 분야에서 가장 각광받는 부분 중에 하나가 되었습니다. 그리고 지난 몇 년 동안 많은 발전이 있었습니다. 그 결과로, 강화학습 분야에 있어서 연구나 학습을 위해 좀 더 명확하고 신뢰할 수 있는 프레임워크에 대한 요구가 증가되었습니다.

그래서 지난 8월, 우리는 [도파민](https://github.com/google/dopamine)이라는 프레임워크를 발표했습니다. 이 프레임워크는 유연한 강화학습을 위해서 만들어졌습니다. 초기 버전에서는 우리는 강화학습의 특별한 형식에 초점을 맞추었는데요. 그 형식은 값을 기반으로 하는 에이전트 방식입니다. 이 방식은 [아타리 2600이라는 아케이드에서 학습을 제공하는 프레임워크](https://github.com/openai/atari—py)에서 사용된 방식입니다.

우리가 개발한 프레임워크는 [실시간 코딩 세션(Live coding session)](https://youtu.be/FWFoyFjeAaM), 그리고 [최근에 공개된 강화학습을 위한 벤치마킹](https://storage.googleapis.com/obstacle-tower-build/Obstacle_Tower_Paper_Final.pdf)에도 사용되었으며, the Ocroverse에서 발표한 [“2018년의 새로운 오픈 소스 프로젝트”](https://octoverse.github.com/projects)에 선정되었으며, 그리고 [GitHub에 있는 우리 저장소](https://github.com/google/dopamine)가 7000개 이상의 별을 받은 것을 보았습니다. 그 프레임워크가 이렇게 훌륭히 잘 전달되고 있는 것을 보면서 매우 감동했습니다.

우리가 받은 요청 중에 가장 공통적인 부분은 더 많은 환경에 대해서 지원을 해달라는 것이었습니다. 
그리고 우리는 그것을 받아들여, [OpenAI’s Gym](https://gym.openapi.com)에서 제공하는 좀 더 단순한 환경에서 새로운 알고리즘을 테스트 하기에 매우 유용하도록 개선했습니다.

그리고 도파민 2.0을 발표하게 되었으며 매우 기쁘게 생각합니다. 도파민 2.0에서는 Discrete-Domain Gym 환경들을 지원하는 기능이 추가되었습니다.

프레임워크의 코어 부분은 바뀌지 않았으며,  단순히 인터페이스를 일반화했습니다.
그리고 하위 호환성을 위해서 사용자들은 여전히 [1.0 버전](https://github.com/google/dopamine/releases/tag/v1)을 다운로드 받을 수 있습니다.

그리고 [CartPole](https://github.com/openai/gym/blob/master/gym/envs/classic_control/cartpole.py)와 [Acrobot](https://github.com/openapi/blob/master/gym/envs/classic_control/acrobot.py)라는 클래식 제어 환경을 위한 환경 설정들을 포함합니다. 이 환경 내에서는 도파민 에이전트를 수분 내에 학습 시킬 수 있습니다. 그리고 기본적인 아타리 2600 게임을 위한 학습 시간(기본 GPU에서는 약 5일가랑 소요)과 비교했을 때, 그래서 이들 환경들을 활용하여, 아이디어를 좀 더 규모가 큰 아타리 게임에서 실행하기 전에 훨씬 더 빠르게 반복적으로 확인할 수 있습니다. 

그리고 [Colaboratory](https://colab.research.google.com/notebooks/welcome.ipynb)라는 것도 제공됩니다. 이것은 Cartpole와 Acrobot 환경에 있는 에이전트가 얼마나 학습이 되었는지를 표시해주는 도구입니다.

그리고 [GymPreprocessing 클래스](https://github.com/google/dopamine/blob/master/dopamine/discrete_domains/gym_lib.py#L194)는 어떻게 도파민이 커스텀 환경에서 사용될 수 있는지에 대한 예제를 제공합니다.

우리는 [도파민 2.0](https://github.com/google/dopamine)으로 인해서 생겨날 새로운 기회들을 생각하면 흥분됩니다. 
그리고 연구 커뮤니티가 이것을 이용해서 무엇을 만들어낼지 기대됩니다.

By [Pablo Samuel Castro](https://mobile.twitter.com/pcastr) and [Marc G. Bellemare](https://mobile.twitter.com/marcgbellemare), Dopamine Team







