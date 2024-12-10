# Abstract 

GWAS는 많은 유전체에서 나타나는 수십 만 가지의 유전적 변이를 시험하여 특정 질병과 통계적으로 관련이 있는 것을 찾아내는 학문

> Applications

*표현형 기저의 biology, 유전가능성 예측, 유전적 상관성 계산, 임상적 위험도 예측, risk factor와 health outcome의 잠재적 인과관계를 추론하는 등 다양한 분야에 활용됨

*표현형 vs 유전자형

DNA에 의해 결정되는 유전적 형질인 유전자형이 주어진 환경에서 실제로 각각의 개체에서 발현되는 형질이 표현형

GWAS는 유전자형과 표현형의 연관관계를 식별하는 것을 목표로 함

조상은 비슷하나 형질학적(?)으로 다른 유전적 변이의 대립유전자 빈도(allel frequency)의 차이를 시험

GWAS에서 주로 연구하는 genetic variant는 *single-nucleotide polymorphism(SNP)임

*DNA 염기 서열에서 특정 위치에서 하나의 염기(A,T,C,G)만 다르게 나타나는 변이

*genomic risk loci: 염색체에서 특정 질병과 관련된 유전적 변이가 일어나는 위치

*Polygenic risk score(PRS)를 이용한 genomic risk prediction을 통해 질병 위험를 파악할 수 있음

*특정 질병에 대해 개인의 유전적 취약성의 정도

*biomarker: 생체 내의 변화를 알아내는 지표로, 단백질, DNA, RNA, 대사물질 등을 이용해 측정

대부분의 형질은 수천 개의 유전적 변이의 영향을 받는데, 개별의 변이는 미미한 영향을 주고,  한 형질은 다른 형질들과 자주 연관되어 있으며, *linkage disequilibirium으로 인해 물리적으로 가까운 causal, non-causal variant와 상관관계가 있음

*물리적으로 가까운 위치에 있는 유전자 변이들이 함께 유전되는 경향

# Experimentation

## Conducting GWAS

### 1. Selecting study populations

GWAS는 보통 매우 큰 사이즈의 sample을 필요로 하고, 그러한 sample의 size는 CaTS나 GPC와 같은 software tool의 power calcuation을 통해 계산됨. 그리고 그 sample size, 기존 데이터 활용가능성 등에 따라 data resource와 study design의 선택이 이루어짐

*collider bias나 다른 형태의 resultant data에 편향이 생길 수 있으므로 recruitment strategy를 신중하게 짜야함

*A,B 변수가 독립적으로 C변수에 영향을 줄 때, C변수를 조건부로 사용할 경우 A,B간의 상관관계가 있게 나오는 현상

ex) 변수 A를 유전자, 변수 B를 생활 습관이라고 했을 때, A,B는 변수 C인 질병 발병 여부에 독립적으로 영향을 미칠 수 있음. 이 때, 변수 C를 조건부로 통계 분석을 진행할 경우 변수 A,B 간에 상관관계가 나타날 수 있음.

세부적인 측정을 하려고 하면 sample 수가 부족할 수 있는데, 이 때 'proxy' phenotype, 즉 측정, 수집이 비교적 쉬운 '대리' 표현형을 사용할 수 있음. 

ex) intelligence -> education attainment

### Genotyping

유전체형 분석은 microarray나 next-generation sequencing method로 수행됨

Microarray-based 기법은 비용이 저렴하여 가장 일반적으로 사용됨

WES, WGS와 같은 Next-generation sequencing(NGS)는 희귀한 변이를 다루는데 적합

WGS는 전체 유전체의 거의 모든 유전자형을 확인할 수 있는 기술로, 가장 포괄적인 데이터를 제공하기 때문에 비용적인 문제가 해결된다면 가장 널리 쓰이는 기술이 될 것

### Data processing

가족 관계 정보, 성별, 표현형에 관환 정보 등의 input data 입력 후 신뢰할 만한 결과를 위해 품질 관리를 거침

지나치게 희귀한 변이나, 하디-바인베르크 평형을 만족하지 않는 변이를 제거하고 유전자형 데이터가 부족한 변이 등을 제거.

표현형이 genetic data에 match가 잘 되는지 확인

이렇게 정제된 데이터는 PLINK 등의 software tool로 분석을 진행

GWAS array data의 sample과 변이에 대한 quality control이 진행되면 *"phasing"이라는 과정을 거치고 sequenced haplotype reference panel로 *impute됨. 

*유전자형 데이터를 분석하여 변이가 모계 유래인지 부계 유래인지 추정하는 과정

*흔히 생각하는 missing value에 대한 보간이 아닌, 실험에서 직접 분석되지 않은 유전자형을 통계적으로 추정하는 과정. 이 때 예측 과정에서 이미 시퀀싱된 대규모 데이터베이스인 reference panel을 활용하여 GWAW 데이터에서 빠진 변이를 추정하는데 활용

> Ancestry and relatedness

population stratification(인구 고착화)로 인한 위음성이나 위양성, 혹은 편향된 test statistics를 피하기 위해 다양한 background를 가진 집단에서 dataset이 생성되어야 함

ancestry를 고려하지 않으면 *Mendelian randomization study의 결과도 편향될 수 있음.
*유전자 변이를 도구 변수로 사용해서 특정 위험요인(LDL 콜레스테롤 수치)과 종속변수(결과,심혈관 질환) 간의 인과관계를 추정하는 연구, 유전자 변이는 confounding variable인 환경적 요인과 독립이어야 함

예를 들어 젓가락 사용 능력이 유전적 요인에 의해 결정되는지에 대한 연구를 한다고 했을 때, 동아시아 인구에서 HLA 유전자 변이와 같은 특정 유전자 변이가 더 흔하다고 하더라도, 이는 젓가락 사용과는 무관하고, 동아시아의 문화가 젓가락 사용에 영향을 주는 것임. 이와 같은 환경적 요인에 대한 이해가 동반되어야 함.

Ancestry는 유전적 변이와 질병이나 형질 간의 연관성을 분석할 때 confounder로 작용할 수 있기 때문에 PCA를 통해 유사한 유전자형을 가진 사람들끼리 클러스터링을 한 뒤 
모델에 공변량으로 포함시켜 Ancestry가 분석 결과에 영향을 미치는 것을 방지함.

### Testing for associations

보통 GWAS에서는 association에 대한 test를 진행할 때 linear 혹은 logistic regression model을 사용함

age, sex와 같은 인구통계학적 요인이 혼란 변수로 영향을 주는 것을 방지하기 위해 covariate으로 사용 

Linear, logstic mixed model을 사용해서 individual 간의 genetic relatedness를 설명하기도 함

logistic regression에서는 logit link function을 통해 binary한 종속 변수를 log odds로 변환하여 선형 회귀모델을 적합시킴

### Accounting for false discovery

위양성을 피하기 위해서 multiple test를 진행할 때 *bonferroni correction을 통해 엄격하게 threshold를 설정한다(a/m)
*단일 테스트의 위양성률이 5%라고 했을 때 100번의 test에서 위양성이 나올 확률은 1-(0.95)^100 = 99.4이다(!) 따라서 테스트 횟수만큼 alpha를 조정해야 위양성률을 낮출 수 있음

effective popluation size가 커지면 더 많은 유전적인 변이가 포함되고(effective population size는 유전적 변이가 실제로 얼마나 다양하게 분포되어 있는지를 나타내는 척도), 이는 변이가 종속 변수와 상관 관계를 보일 가능성을 높임. 즉 false positive의 위험이 증가함.

혹은 낮은 minor allele frequency(MAF) 변이는 일반적인 변이와 linkage disequilibrium이 적어 더 많은 테스트가 요구되고, 이 또한 false positive의 위험을 증가시킴

키, 조현병과 같은 polygenic한 질환의 경우 개개별의 유전적 변이의 영향은 적으나 복합적으로 표현형에 큰 영향을 줌. 이런 경우 *winner's curse가 흔히 발생하는데, 임계값 근처의 추정치는 초기의 GWAS에서 과대추정되는 경향이 있음.

* 초기 발견된 유전적 변이(혹은 효과)가 실제보다 과대평가되는 경향으로, 추가적인 검증 연구에서 효과 크기가 줄어드는 상황. 즉 통계적으로 유의미한 결과로 보이는 것들 중 일부가 실제로는 우연히(노이즈에 의해) 발생했을 가능성이 있다는 것

이를 검증하기 위해 discovery cohort와 replication cohort에서의 효과 크기를 비교할 수 있는데, 이 때 replication cohort는 discovery cohort와 독립적이어야 하고, 두 코호트의 결과를 비교할 때, 같은 형태의 효과통계량(회귀계수, 오즈비 등)을 사용하고 오차항도 포함을 해야함(특히 다른 소프트웨어를 사용할 때)

### Genome-wide association meta-analysis

Meta-analysis는 *summary statistics로 수행됨
*GWAS의 outcome. 모든 SNP과 effect size가 명시되어 있고, 기본적으로 SNP ID,SNP location,genomic build, allele, strand, effect size, standard error, P-value, test statistic, minor allele frequency, sample size에 대한 정보가 적혀있음.

Meta-analysis는 error variance가 모든 코호트에서 일정하다고 가정하는 fixed effect model을 사용하거나, 결과 간의 이질성을 검증하기 위해 random effect model을 사용

여러 코호트에서의 결과를 통합하여 샘플 크기에 따라 weigh를 부여하거나 *inverse variance method를 사용하여 effect size나 effect의 유의성에 대한 더 엄밀한 추정을 할 수 있음. 
*각 결과의 불확실성을 고려해 더 신뢰할 수 있는 결과에 더 높은 가중치를 부여하는 방법

시퀀싱 데이터로 희귀 변이를 효과적으로 식별할 수 있으나, 표본 크기의 부족(underpowered)으로 개별 표현형에 대한 효과를 검증하기 어렵다. 따라서, *rare variant burden testing을 통해 집합적으로(aggregate) 측정됨
*유전자 하나 당 존재하는 희귀 대립유전자의 개수를 기반으로 특정 형질과의 유전적 연관성을 평가하는 통계 기법

## Population used in GWAS

### Population used in GWAS

GWAS에 쓰이는 genetic, phenotypic obs.는 보통 집단에서 random하게 추출된 표본들임. 표현형은 키, 혈압, 콜레스테롤과 같은 연속형 데이터이거나, 질병 유무 등의 이진형 데이터임. GWAS design은 보통 case-control(표현형이 나타나는 집단-대조군)로 구성되는데, 실제 해당 case의 frequency랑은 다르게 대조군과의 비율을 어느 정도 맞추어 실험이 진행됨

질병 상태를 모르는 코호트에서 대조군을 사용할 때, 대조군에 질병을 가지고 있는 사람이 있을 수 있지만, 그 질병의 유병률(frequency)이 매우 낮다면 대조군에 환자가 포함이 되어도 결과에 미치는 영향이 거의 없다.

만약 유병률이 충분히 낮다면 대조군을 모집단에서 무작위로 선택하지 않고, sex나 ancestry와 같은 demographic factor를 기준으로 환자군과 매칭할 수 있다.

일반적으로 표본이 모집단에서 무작위로 추출되었다는 걸 가정하지만, *participation bias나 case-control 간의 socio-demographic factor의 불일치가 있을 경우에는 가정이 성립하지 않을 수 있음
*실험 참여자와 비참여자 간의 차이

### Family-based GWAS