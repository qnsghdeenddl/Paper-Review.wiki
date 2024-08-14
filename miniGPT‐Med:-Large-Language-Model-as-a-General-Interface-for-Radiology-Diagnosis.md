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