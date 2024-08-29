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

# 3. Method

## 3.1 GLaMM Architecture

## 3.2. Grounded Conversation Generation (GCG)

# 4. Data Annotation Pipeline

## 4.1. Object Localization and Attributes (Level-1)

##  4.2. Relationships and Landmarks (Level-2)

## 4.3. Scene Graph and Dense Captioning (Level-3)

## 4.4. Extra Contextual Insights (Level-4)

## 4.5. Building GranDf for GCG

## 5. Experiments

## 6. Conclusion



