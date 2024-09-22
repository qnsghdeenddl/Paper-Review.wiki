https://arxiv.org/abs/2306.14824

# 0. Abstract

MLLM(Multimodal Large Language Model)은 텍스트와 함께 이미지, 영상, 소리 등의 다양한 형태의 데이터를 처리할 수 있는 모델

특히 KOSMOS-2는 텍스트와 이미지를 연결시키는 방식으로 작동

> Grounding

텍스트를 실제 시각적 객체와 연결하는 과정

"고양이"라는 단어가 등장하면, 이 단어를 이미지 속 고양이의 bounding box에 연결하여 모델이 "고양이"가 실제로 이미지의 어느 부분을 가리키는지 이해할 수 있게 만듦

> GRIT

KOSMOS-2는 GRIT이라는 데이터셋으로 훈련되었는데, GRIT는 이미지-텍스트 쌍으로 이루어진 거대한 데이터셋

> Markdown 형식의 refer expression

“[text span](bounding boxes)” 와 같이 Markdwon 형식으로 특정 대상을 지칭함

![image](https://github.com/user-attachments/assets/6e1a31b3-ee21-4a81-8e38-8ef1f8e644a9)

# 1. Introduction

MLLM(Multimodal Large Language Model)은 학습 데이터가 거의 없거나(few-shot) 아예 없는 상황(zero-shot)에서도 텍스트, 이미지, 오디오 등의 다양한 데이터에 대한 응답을 생성할 수 있음

텍스트로 된 구체적인 설명없이 사용자가 이미지의 특정 부분을 가리켜 AI와 대화할 수 있는 grounding 능력을 갖추고 있음

텍스트가 아닌 시각적인 응답(bounding box 등의 방법으로)을 제공할 수 있으며 이는 텍스트로만 구성된 응답에 비해 덜 모호하다는 이점이 있음

명사와 참조 표현(referring expression)을 이미지의 특정 부분과 연결시켜 정확한 정보가 많이 담겨있는 응답을 제공할 수 있음

> KOSMOS 2

transformer 기반 *인과 언어 모델로 다음 단어를 예측하는 task를 사용하여 훈련됨

*주어진 입력에 따라 순차적으로 다음 단어를 예측하는 언어 모델로 기존의 정보에 기반해 이후에 나올 정보를 예측하는 데 중점을 둠

대규모의 grounded image-text 쌍으로 이루어진 데이터셋을 사용

텍스트에서 명사구나 참조 표현을 추출하고, 해당 텍스트가 가리키는 이미지 속 객체의 위치를 연결하는 파이프라인을 만들어 AI가 이미지 속에서 특정 객체를 식별하고, 그 객체와 관련된 설명을 이해할 수 있도록 함

bounding box의 좌표를 위치 정보로 변환한뒤 명사나 참조 표현의 뒤에 추가하여 사물과 설명을 연결시킴(hyperlink라고 표현)

# 2. Construction of Web-Scale Grounded Image-Text pairs(GRIT)

명사와 참조표현이 그에 대응하는 이미지의 특정 영역과 연결되어 있는 형태의 데이터셋

Step-1과 Step-2로 구성

## Step-1: Generating noun-chunk-bounding-box pairs

이미지에 대한 설명에서 명사들을 추출하고 사전학습된 detector를 이용해 이미지의 특정 영역과 연결시킴

spaCy를 이용하여 caption에서 모든 명사를 추출하고, 추상적인 명사들은 제거하는 작업을 거침

- 예를 들어 “a dog in a field of flowers" 라는 문장에서 "a dog","a field","flowers"라는 명사를 추출하되 "time","love" 와 같은 추상적인 명사를 제거

그렇게 남은 명사들과 이미지를 사전 학습된 grounding model에 넣어 bounding box를 얻어냄

서로 다른 사물들에 대한 bounding box가 겹치지 않기 위해 *Non-Maximum Suppression(NMS) 알고리즘이 사용되어 predicted confience score가 0.65가 넘는 것들만 취함.

![image](https://github.com/user-attachments/assets/2711a292-d1b0-4ef0-9a92-55a42944c065)

*NMS 알고리즘에 대한 참고 자료

https://deep-learning-study.tistory.com/403

## Step-2: Producing referring-expression-bounding-box pairs

조금 더 복잡하고 상세한 묘사를 위해 단순 명사를 참조 표현으로 확장

spaCy를 사용하여 문장의 의존 관계를 파악하여 명사가 referring expression으로 확장됨

이 때, 접속사로 연결된 명사는 위 과정을 거치지 않음

참조 표현 중 다른 표현에 포함된 표현은 제거

ex) ‘a dog’ 라는 명사가 “a dog in a field of flowers”라는 참조 표현으로 확장되는데, 이 때 'flower'에 관한 표현은 버림

(a dog가 위 문장에서 중요한 명사이기 때문)


# 3 KOSMOS-2: A Grounded Multimodal Large Language Model

KOSMOS-2는 KOSMOS-1 과 비교했을 때 시각적 정보와 텍스트를 연결하는 grounding과, 이미지 내의 특정 객체를 참조하는 referring 능력이 있음(모델의 구조와 trainging 과정은 KOSMOS-1과 동일)

input은 image, text span(noun phrase나 referring expression으로 구성), bounding boxes
output은 text

## 3.1 Grounded Input Representations

> Bounding Box

text span과 bounding box과 주어지면 bounding box의 연속적인 좌표를 불연속적인 위치 토큰으로 변환하는 작업을 거침

너비와 높이를 일정한 비율로 나누어 bin을 생성하고 각 bin에 대해 location token을 할당하여 그 토큰이 해당 bin의 좌표를 나타냄

각 bin의 중심 픽셀 좌표를 사용하여 이미지의 bounding box를 결정

> Text Span

text span과 그와 연관된 location token를 hyperlink의 형태로 표현

- Example

![image](https://github.com/user-attachments/assets/c6efeb35-3f27-47d9-8a54-852121525bc2)

<s>는 sequence의 시작을, <s/>는 sequence의 끝을 명시

<p>는 text span의 시작을, <p/>는 text span의 끝을 명시

<grounding>은 해당 이미지와 text span이 ground된다는 것을 명시

## 3.2 Grounded Multimodal Large Language Models

KOSMOS-2는 Transformer-based causal language model
이미지에 대해서 bounding box와 같은 visual answer와 ground text를 출력

## 3.3 Model Training

- Training Setup

KOSMOS-1과 상당히 유사한 하이퍼파라미터 사용

- Instruction Tuning

vision-language instruction dataset과 language-only instruction dataset를 같이 모델 학습에 사용

GRIT에 있는 expression을 사용해 grounded instruction data를 생

# 4 Evaluation

4가지 평가항목 

1. Multimodal grounding

- phrase grounding

- Referring expression cmoprehesnion

2. Multimodal referring

- Referring expression generation

3. Perception-language tasks

- Image captioning

- Viusal question answering

4. Language tasks

- Language understanding

- Language generation

1,2번 항목은 새롭게 추가된 평가항목, 3,4는 KOSMOS-1 평가항목과 동일

![image](https://github.com/user-attachments/assets/fb8dae46-77b8-40e8-93a7-ab002944e599)

## 4.1 Multimodal Grounding

> Phrase Grounding Task

single caption으로 bounding box 예측

> Referring expression comprehension task

text referring expression에 설명된 객체를 찾음.

### 4.1.1 Phrase Grounding

![image](https://github.com/user-attachments/assets/eed0b641-80fd-4734-8355-fa8cf6716e27)

- zero shot에서 좋은 성능을 보임

### 4.1.2 Referring Expression Comprehension

![image](https://github.com/user-attachments/assets/4124aaff-ede9-4605-ba6d-c2bfa6d165ef)

- 역시 zero shot에서 좋은 성능을 보였으나 비교적 짧은 참조 표현을 사용하는 RefCOCOdhk RefCOCO+ 에서는 조금 낮은 성능을 보임

## 4.2 Multimodal Referring

text description으로 이미지의 객체를 참조하는 기존의 multimodla LLM에 비교했을 때, bounding box를 사용하는 방법이 더 효과적이고 직관적 

### 4.2.1 Evaluation Setup

bounding box의 location token이 주어졌을 때 물체나 이미지의 특정 영역에 대한 text description을 생성하는 task를 수행

### 4.2.2 Results

![image](https://github.com/user-attachments/assets/ccdbaa68-8200-43fb-a97c-bb6a307c2af7)

zero shot에서 우수한 성능을 보임

## 4.3 Perception-Language Tasks

zero shot으로 Image Captioning과 Visual Question-Answering 수행

### 4.3.1 Evaluation Setup

> Image Captioning 

Flickr30k Karpathy split test set을 사용하여 CIDEr metric으로 평가

### 4.3.2 Results

![image](https://github.com/user-attachments/assets/9d27e3de-4dbd-4cbc-b4a6-27ee39cf3597)

KOSMOS-1과 비교했을 때 CIDEr은 조금 더 향상되었으나, VQA에서는 약간 성능이 떨어짐

## 4.4 Language Tasks

8가지 language task에 대해서 zero-shot 수행

![image](https://github.com/user-attachments/assets/5762ebf4-483c-4312-b68a-c104b1ba38ca)

기존의 KOSMOS-1과 비슷한 성능을 보임

## 5 Conclusion

KOSMOS-1에 쓰인 multimodal corpora를 GRIT으로 증강하여 MLLM인 KOSMOS-2를 pretain

이미지의 사물과 영역들을 이해하고 이를 text에 연결시켜 출력할 수 있음