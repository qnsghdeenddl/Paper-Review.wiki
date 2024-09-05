https://arxiv.org/abs/2311.03356

GLaMM: Pixel Grounding Large Multimodal Model

# Abstract

Large Language Model이 visual domain까지 뻗어나가 Large Multimodal Model(LMM)까지 확장되었음

초기에는 이미지 전체와 텍스트 프롬프트를 사용하여 ungrounded한 텍스트 응답을 제공하였지만, 현재는 국소 영역에 대한 grounded한 응답을 제공하는 region-level LMM이 등장

하지만 여전히 한 번에 한 object만 다룰 수 있다는 한계점이 존재

이 논문에서는 object segmentation mask와 그에 대응되는 object에 대한 자연어 설명도 생성하는 Grounding LMM(GLaMM)을 제시

textual과 visual prompt 모두에 유연하게 대응할 수 있다는 장점도 있음

아직 visually Grounded Conversation Generation(GCG)의 세팅에 대한 기준이 되는 benchmark가 존재 하지 않아 포괄적으로 평가할 수 있는 프로토콜을 제시

-> requires densely grounded concepts in natural scenes at
a large-scale.

자동화된 주석 생성 시스템을 도입하여 Grounding-anything Dataset (GranD)를 제시

# 1. Introduction

![image](https://github.com/user-attachments/assets/d35cdd59-978d-4038-9619-e4434f32bd06)

input image가 입력되면 pixel 단위로 ground하여 자연어로 응답이 생성됨

건물, 나무와 같은 사물뿐만아니라, 하늘, 잔디와 같은 자연, 도로에 깔린 잔디와 같은 사물 간의 관계까지 다양한 수준에서 output grounding이 이루어짐

여타의 현존하는 LMM(open-source와 closed-sourse를 막론하고)은 이러한 pixel단위 grounded conversation capability를 제공하지 않음

다른 모델들은 텍스트 응답을 생성할 때 시각적 맥락에 기반한 응답을 생성하는 데 한계 존재

모델들이 이미지 속 특정 부분이나 세부 사항을 텍스트 응답에 반영하지 못하는 경우가 많음

> 왜 시각적 맥락을 기반으로 응답을 생성해야 하는가?

특정 이미지에서 어떤 부분을 강조하거나 변형할 때, 그 부분에 대한 정확한 이해와 그에 맞는 텍스트 응답이 필요함

이에 사용자가 정의한 영역을 bounding box로 특정하는 방식으로 해결하고자 함

최근 연구들은 시각적 맥락을 반영하여 텍스트를 생성하는 방법을 찾아냈지만 pixel수준의 세부적인 grounding은 제공하지 못함

다른 연구는 텍스트 설명을 자연 이미지에 grounding 하는 데엔 성공했지만, 단일 객체만을 연결할 수 있어 자연스럽고 일관된 대화를 할 수 없음

GLAMM은 end-to-end training approach를 통해 심층적인 영역 이해, 픽셀 수준의 연결, 그리고 대화 능력을 동시에 제공

> Grounded Conversation Generation(GCG)

시각적 맥락을 반영한 대화(Visually Grounded Conversations)에 대한 벤치마크가 부족하다는 문제를 해결하기 위해 인 **Grounded Conversation Generation (GCG)**을 도입

GCG task는 객체 분할 마스크(Object Segmentation Masks)와 자연어 응답을 결합하여 생성하는 것을 목표로 합

지시 표현 분할(Referring Expression Segmentation), 이미지 및 영역 수준 캡셔닝(Image and Region-level Captioning), 구 표현 그라운딩(Phrase Grounding),  시각적 자료와 언어를 이용한 대화(Vision-Language Conversations) 등의 task를 하나로 통합

region-level 에서의 세부적인 이해를 위해서는 이미지 영역들에 대한 대규모의 annotation이 필요함

labeling 하는 수고를 덜기 위해 자동화된 라벨링 시스템을 도입하여 대규모 데이터셋을 생성

### Three main contribution

- the first model capable of generating natural language responses seamlessly integrated with object segmentation masks

- propose the new Grounded Conversation Generation (GCG) task

- to facilitate model training and evaluation, we create Grounding-anything Dataset (GranD), a large-scale
densely annotated dataset.

# 2. Related Work 

BLIP-2, LLaVA, InstructBLIP 등의 LLM은 이미지와 텍스트의 feature을 연결시키는 작업을 수행한뒤 명령어를 학습하는 방식으로 작동하는데, 이러한 접근 방식은 이미지의 구체적인 특정 영역에 대한 이해도가 떨어진다는 한계가 있음

Kosmos-2, Shikra 등의 최근 모델들은 이미지의 특정 영역에 대한 대화가 가능하게 하는 것을 목표로 함

위 모델들은 이미지를와 함께 위치정보와 특정 영역을 표시하는 box를 입력해 해당 영역에 대한 이해를 가능하게 함

- GPT4RoI

spatial box와 *RoI를 이용해 영역과 텍스트를 연결시켜 학습

RoI(Region of Interest): 특정 부분이나 영역을 지정해 그 부분만을 집중적으로 분석하거나 처리하는 기술

ex) 이미지에서 사람을 찾을 때, 사람이 있을 것으로 추정되는 영역을 box로 지정하여 그 부분을 집중적으로 분석

반면 LISA같은 경우엔 vision language moedl이 만들어 낸 이미지에 대한 임베딩을 사용하고, SAM decoder를 통해 이미지를 세분화시키는 mask를 생성해 냄

하지면 역시 특정 영역의 이미지를 이해하지는 못한다는 한계 존재

> LMM을 구분할 수 있는 네 가지 범주

![image](https://github.com/user-attachments/assets/ccf77f7c-0221-4c40-abea-527d186fe3a0)

1. 텍스트 응답에는 뛰어나지만, 이미지의 특정 영역을 이해하는 능력이 부족한 모델

2. 외부 시각 모듈을 사용하여 이미지를 분석하는 모델

3. LMM 자체만으로 이미지를 이해하는 모델

4. 외부 시각 모듈과 LMM을 함께 사용하는 모델

- end-to-end 방식을 사용해 이미지를 주면, 그 이미지 속에서 물체를 찾고, 무엇인지 인식하는 모든 과정은 중간 단계 없이 처음부터 끝까지 한 번에 학습

- GLaMM이 해당 범주에 속함

이미지의 세밀한 부분을 픽셀 단위로 분석하고, 여러 번의 대화를 통해 더 많은 정보를 얻으며, 특정 영역과 전체 이미지를 모두 다룰 수 있는 유연성을 갖춘 모델을 제시

# 3. Method

GLaMM은 object segmentation mask를 자연어와 매끄럽게 연결시켜 visually grounded한 대화가 가능하게 하는 것을 목표로 함

## 3.1 GLaMM Architecture

GLaMM의 다섯 가지 구성 요소

i) Global Image Encoder

ii) Region Encoder

iii) LLM

iv) Grounding Image Encoder

v) Pixel Decoder

위 요소들이 결합하여 이미지 전체(scene-level), 특정 영역(region-level), 픽셀 단위(pixel-level) grounded text response를 생성

![image](https://github.com/user-attachments/assets/39c2a19c-24cd-46ee-9666-a3fd95776c79)

위 그림에서 Global Image Encoder는 이미지 전체를, Region Encoder는 이미지의 특정 영역을, 그리고 Grounding Image Encoder와 Pixel decoder는 이미지의 세부적인 부분을 이해하고 픽셀 단위로 분석하는 역할을 수행

V-L projection layer에서는 이미지의 특징이 자연어로 변한됨 

즉, 이미지 정보를 텍스트 정보로 연결하는 역할

L-P projection layer에서는 이미지 속 물체를 구분하는 작업에 필요한 텍스트를 받아 픽셀 분석 공간으로 변환

텍스트 정보를 기반으로 이미지 속 특정 영역을 분석

Grounded Conversation Generation (GCG) task

이미지 속의 segmentation mask와 그에 대응되는 특정한 문구를 연결

> Scene-Level Understanding

이미지 전체에 대한 분석을 위해 ViT-H/14 CLIP 모델을 사용하는데, 이 모델은 글로벌 이미지 인코더 역할을 하며 이미지를 feature 벡터로 변환하는 역할을 수행함

이에 따라 Ximg가 해당 모델을 통해 특징 벡터 Ix로 변환됨 

Ix는 V-L projection layer를 f를 통해 언어 공간으로 매핑되고 이 변환된 이미지 정보 f(Ix)와 사용자의 질문이나 명령인 xt가 입력되면 LLM이 이 둘을 결합하여 yt를 생성 

![image](https://github.com/user-attachments/assets/333e2cf7-0279-4f36-942b-ea0fefc5af1c)

> Region-Level Understanding


> Pixel-Level Grounding

Grounding Image Encoder를 V, pixel decoder를 P라고 했을 때, SAM(Segment Anything Model) 인코더라는 사전 학습된 모델을 사용하여 V가 이미지 속에서 특정 물체를 구분하고 특징을 추출함

P는 SAM-decoder와 유사한 구조로 설계되었고, 이미지에서 물체를 구분하는 segmentation mask를 생성하는 역할

SEG라는 특별한 토큰을 추가하여 사용자가 특정 물체를 구분하라는 명령을 했을 때 사용됨.

예를 들어, "이미지에서 빨간 옷을 입은 사람을 구분해줘"라는 명령을 입력하면, <SEG> 토큰이 포함된 명령이 모델을 활성화시켜, 이미지 속에서 해당 물체를 구분

텍스트 명령에서 나온 <SEG> 토큰에 대응하는 정보는 L-P 투영 레이어를 통해 디코더의 특징 공간으로 변환

L-P 투영 레이어는 lseg라는 마지막 레이어 임베딩을 받아서 디코더의 특징 공간으로 변환


## 3.2. Grounded Conversation Generation (GCG)

GCG의 목표는 특정문구가 그에 대응되는 segmentation mask에 직접적으로 연결되게 하는 것

위의 그림을 예로 들면 사진 속 남성이 <A man>과 대응되어 같은 색으로 붉게 색칠되게 하는 것 

> GCG Output Representation



> Evaluation Criteria

# 4. Data Annotation Pipeline

## 4.1. Object Localization and Attributes (Level-1)

##  4.2. Relationships and Landmarks (Level-2)

## 4.3. Scene Graph and Dense Captioning (Level-3)

## 4.4. Extra Contextual Insights (Level-4)

## 4.5. Building GranDf for GCG

## 5. Experiments

## 6. Conclusion



