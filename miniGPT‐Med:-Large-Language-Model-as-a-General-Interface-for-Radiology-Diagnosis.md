# miniGPT-Med: Large Language Model as a General Interface for Radiology Diagnosis

## 0. Abstract
This study introduces MiniGPT-Med, a vision-language model derived from large-scale language models and
tailored for medical applications. 

-> demonstrates remarkable versatility across
various imaging modalities, including X-rays,
CT scans, and MRIs

- medical report generation
- visual question answering (VQA)
- disease identification within medical imagery

image + textual clinical data = imporved diagnostic accuracy
## 1. Introduction
GPT-4나 Gemini와 같은 멀티모달 모델의 출현으로 인해 복잡한 데이터에 대해 이해하고 처리할 수 있는 능력이 크게 발전했지만, 의료 분야에서의 LLM의 역할은 부족

의료 분야에 특화된 모델이 많이 등장했지만, 특수한 task에 특화되어 versatility가 부족하다는 한계가 있음

Med-Flamingo나 XrayGPT 같은 경우 medical report generation이나 VQA에 초점이 맞추어져 있어 의료분야의 핵심인 visual grounding skill을 요하는 질병 탐지는 잘 해내지 못한다.

MiniGPT-Med는 grounding task와 non-grounding task 모두 다룰 수 있는 모델임

### Grounding task?
텍스트에서 언급된 특정 객체가 이미지에서 어떤 부분에 해당하는지 정확히 찾아내는 작업

- Object Detection: "고양이"라는 단어를 주면 이미지 속에서 고양이가 있는 부분을 찾아내는 작업

- Image Captioning: 주어진 이미지에 대해 그에 맞는 텍스트 설명을 생성하는 작업, 모델은 이미지의 시각적 요소들을 텍스트로 정확히 표현해야 함

의료 보고서 생성, 의료 시각 질문 응답, 질병 식별 등을 포함한 여러 task를 수행

LLaMA-2 언어 모델을 활용하여 대형 언어 모델(LLMs)의 아키텍처를 기반으로 구축

![image](https://github.com/user-attachments/assets/7e7f51f3-9448-4bcd-9fd0-460c51711857)

### MiniGPT-Med의 차별성
1. X-ray, CT scan, MRI를 아우르는 모델임. 질병 탐지, 의료 보고서 생성 등 다양한 task 수행