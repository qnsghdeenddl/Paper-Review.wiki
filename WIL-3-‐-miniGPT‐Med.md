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

## 2. Background
### Visual Data with Large Language Models

1. LLaVa

-다양한 multimodal instruction을 통해 LLM이 시각컨텐츠를 잘 이해하는 것을 목표로 디자인

2. Flamingo 

-최소한의 데이터로 새로운 작업에 적응하는 능력
(text+visual)
3. MinGPT-v2

-단일 모델 프레임워크 내에서 향상된 멀티모달 기능
- 시각적 토큰(?)을 LLM과 결합시키는 특수한 아키텍쳐를 통해 달성

### Integration of Vision Language Models for Enhanced Medical Diagnostics

> LLaVa-Med, Med-BERT

전자 건강 기록(EHR)을 구조화하여 활용 -> 질병 예측

> Med-Flamingo, MedVis, MedMCQA

few-shot learning, visual interpretation, domain-specific question-answering in medical AI

- LLaVA-Med and Med-Flaming

multimodal conversational AI and few-shot learning in medical contexts, utilizing large-scale datasets and showcasing proficiency in visual question answering.

> BioVil, BioBERT, BioGPT

domain-specific language model pretraining

> specialized models for radiology applications: MedKLIP, XrayGPT, BERTHop

- MedKLIP 

innovates by integrating medical knowledge into vision-language pre-training for improved disease classification. 

- XrayGPT 

integrated a medical visual encoder with a large language model to combine visual and textual analysis to generate precise summaries from radiological data

- BERTHop 

diagnostic performance with smaller datasets on chest X-rays.

## 3. Method

### 3.1 Model architecture

composed of three key components: a visual backbone(encoder), a linear projection layer, and an extensive language model

![image](https://github.com/user-attachments/assets/fa775cee-957e-4d29-b86d-9ad3af66fb10)

single medical image -------pre-trained vision encoder------> visual semantic features------> single visual token -----> map into LLM's space

> vision encoder

EVA as primary backbone of model

- EVA

high-performing vision encoder

effective when applied to radiological data due to its ability to handle complex image structures and variations

visual backbone remains frozen during the training (모든 가중치 고정), resolution 448×448

> LLM

LLaMA2-chat

> Vision Language Alignment

enhance efficiency by concatenating visual tokens from the vision encoder, 
beneficial for processing high-resolution medical images. 

인접한 4개의 시각 토큰이 하나의 임베딩으로 병합되고, 선형 투영층에 의해 언어 모델의 feature space로 맵핑됨

### 3.2 Prompt Template

다양한 vision-language task를 수행하다 보면 hallucination이나 confusion이 발생할 수 있음

-> 이러한 multi-task environment에서의 ambiguity를 해결하기위해 "task-specific token"을 추가함.

![image](https://github.com/user-attachments/assets/1239cd48-2779-4b5e-a890-32c268188df9)

### 3.3 Region grounding representation

![image](https://github.com/user-attachments/assets/79337deb-5cc4-4613-92a9-5eded21fefd5)

textual representation for bounding boxes

->  integrate spatial locations into the text fed into the language model

##4. Experiments

aimed to evaluate the efficacy of MiniGPT-Med with a focus on its ability to accurately analyze and describe complex medical imaging data for applications

### 4.1 Dataset Setup

> MIMIC(for the task of report generation)

preprocessed MIMIC dataset from XrayGPT ,which includes 114,539 de-identified chest X-ray images in JPG format

171,085 images and reports for training, while 43,454 images and reports for testing. 

> NLST(for the detection task)

- 7,625개의 주석 처리된 저선량 CT 스캔 이미지
- 폐암 결절 위치 표시를 위해 상세하게 주석처리 되어있음

> SLAKE(for training the grounding and VQA tasks)

579 radiology images delineating various body organs, coupled with 3,543 diverse sets of question-answer pairs used for training.

> RSNA(for evaluating pneumonia detection task) 

1,218 patients who had at least one or more pneumonia conditions

zero-shot evaluation on this dataset for the disease detection task.

- zero-shot evaluation

학습된 적이 없는 새로운 이미지나 텍스트 유형에 대한 질문에 답할 수 있는지 평가
-> 일반화 능력을 평가하는 역할

> RadVQA

315 radiology images evenly spread across the head, chest, and abdomen, each paired with multiple questions and results in 2,248 question-answer pairs.

11 categories of questions:
abnormality, attribute, modality(X-ray,CT,MRI 등 사진의 종류), organ system, color, counting, presence of objects or conditions, size, plane, and positional reasoning.

### 4.2 Training Details 

finetune the linear projection layer and use LoRA (Low-Rank Adaptation) to finetune the LLaMA-2  large language model.

cross-entropy loss function, using AdamW optimizer

124,276 medical images with 448x448 pixels

training duration 22 hours

### 4.3 Baseline models 

- 평가 요소

medical report generation

disease detection

medical visual question answering (VQA)

- 비교 대상

1. specialized models(*grounding task나 non-grounding task 둘 중 하나만 가능)

*grounding task란 언어적 표현(문장 등)이 영상이나 사진과 같은 다른 종류의 데이터의 내용을 잘 반영하고 있는지를 판단하는 과정

2. generalized models(grounding, non-grounding task를 포함한 다양한 task 수행)

> medical report generation

(spcialized)
- Med-Flamingo
- LLaVAMed
- XrayGPT
- CheXagent

(generalized)
- MiniGPT-v2
- Qwen_VL

> disease detection

(specialized)

- BioVil
- MedKLIP
- GLoRIA

(generalized)

- MiniGPT-v2
- Qwen_VL

> medical visual question answering (VQA)

(specialized)

- MedVINT
- OpenFlamingo
- Med-Flamingo

(generalized)

- MiniGPT-v2
- Qwen_VL


![image](https://github.com/user-attachments/assets/5df87d76-ffbc-4601-8a1f-f16a4bbb2112)

<task-specific instruction format>

### 4.4 Evaluation Metrics


1. BERT Similarity

이미지를 보고 모델이 생성해낸 descripton과 전문가가 작성한 설명의 유사도를 계산

2. CheXbert Similarity

전문 medical report의 기준을 재현하는 정확도를 평가

3. Intersection over Union(IOU)

비정상과 같은 특정한 feature localize하고 identify하는 것에 있어서 모델의 precision을 정량적으로 측정

### 4.5 Medical Report Generation

![image](https://github.com/user-attachments/assets/778ed41b-e68d-4716-8cde-db68ab4285ee)

generalist model들은 물론 specialist model들보다 월등한 성능을 보임.

### 4.6 Disease Detection

![image](https://github.com/user-attachments/assets/1d6ef280-7309-4477-a81a-38b3467c98cd)

generalist model들보다 월등히 뛰어나고, specialist model들에 견주어보아도 크게 뒤쳐지지 않음


### 4.7 Medical Visual Question Answering

![image](https://github.com/user-attachments/assets/5237dc4a-add9-49c4-aba5-3325e1798677)

MedVin을 제외한 모델들보다 뛰어난 성능을 보임

### 4.8 Radiology Expert Evaluation

두 명의 senior radiologist가 모델의 robustness, granularity, accuracy를 평가하기 위해 50개의 랜덤한 샘플을 사용

Q1: how closely does the generated report align with your expert judgment? 

Q2: How detailed is the medical content of the generated report? 

Q3: How accurate is the generated report in diagnosing pathologies?

![image](https://github.com/user-attachments/assets/43117e43-5f3a-4722-96a5-b34bca97c550)

모델이 만들어낸 medical report 중 76%를 high quality로 평가

전문적인 기준에 부합할 뿐만 아니라 높은 수준의 detail과 정확도를 보임

### 4.9 Qualitative Evaluation

![image](https://github.com/user-attachments/assets/5a800fd3-cb4d-4a8c-9623-f6e930a4fa3c)

이미지 데이터를 보고 자세한 medical report를 생성할 수 있음을 확인

![image](https://github.com/user-attachments/assets/bcf73c81-f7ae-4d96-983f-03e628ba22ee)

비정상적인 부분을 식별하여 box를 그릴 수 있음을 확인

![image](https://github.com/user-attachments/assets/9d2d5931-ebe4-413e-b847-68b28d032bbe)

생성된 단어와 object를 연결시킬 수 있는 grounding skill 보유

![image](https://github.com/user-attachments/assets/5d8e914d-7631-484e-bd83-fdc2166eba2e)

사용자가 언급한 특정한 부분을 정밀하게 골라내어 설명

![image](https://github.com/user-attachments/assets/56eab3b7-7fe5-4246-bdec-94b92c075a0a)

특정 부위에 대한 자세한 설명 가능

![image](https://github.com/user-attachments/assets/970cca08-2974-491f-a72b-4abcc925805d)

visual question-answering (VQA) functionality

### 5. Limitation

양질의 다양한 데이터셋의 부재로 인해 특정 종류의 질병에만 국한된다는 한계 존재

hallucination이라고 불리우는 현상으로 가끔 부정확한 medical report를 제공할 때가 있음

신체 내부에 설치된 의료기기와 abnormality를 잘 구별하지 못함

![image](https://github.com/user-attachments/assets/02c1f7eb-c674-4a83-943b-27b7d4903283)

### 6 Conclusions

MiniGPT-Med는 radiology diagnosis에 특화된 멀티모달 AI로, 다양한 vision-language task를 수행할 수 있음

해당 모델은 grounding, non-grounding task에 있어서 baseline model보다 뛰어난 성능을 보임

모델이 생성해낸 76%의 report가 방사선 학자로부터 high quality라는 평가를 받음

향후 더 다양한 데이터셋 학습과 해석능력의 개선으로 실제 헬스케어 산업에서 효과적이고 안전하게 사용할 수 있도록 할 계획