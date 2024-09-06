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


