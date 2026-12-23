# Transformer 전체 구조와 Encoder·Decoder의 역할

> 학습일: 2026-09-03

## 핵심 정리

- Transformer는 Self-Attention, FFN, Residual Connection, Normalization 등을 사용하는 모델 구조다. Self-Attention은 그 안에서 토큰 사이의 정보를 반영하는 구성 요소다.
- Tokenizer는 텍스트를 토큰 ID로 바꾸는 전처리 도구이며, 모델 내부의 Embedding은 ID를 벡터로 바꾼다.
- Encoder의 Self-Attention은 양방향 문맥을, 일반적인 생성용 Decoder의 Self-Attention은 현재와 이전 토큰을 참조한다.
- Encoder-only는 BERT, Decoder-only는 GPT·Qwen·Gemma, Encoder-Decoder는 BART·T5가 대표적이다.
- Encoder-Decoder의 Decoder는 Cross-Attention으로 Encoder Memory를 참조한다. 일반적인 Decoder-only에는 별도 Encoder와 Cross-Attention이 없다.
- Transformer의 출력인 Hidden State, 입력마다 계산하는 Attention Weight, 학습으로 갱신하는 모델 가중치는 서로 다르다.
- 언어 모델의 LM Head는 Hidden State를 Vocabulary 크기만큼의 Logits로 바꾸고, 이를 바탕으로 다음 토큰을 선택한다.

## 1. Transformer와 Self-Attention의 관계

Transformer와 Self-Attention은 같은 개념이 아니다. Transformer는 전체 모델 구조이고, Self-Attention은 토큰 사이의 관계를 계산해 문맥을 반영하는 핵심 구성 요소다.

| 구성 요소 | 역할 |
| --- | --- |
| Tokenizer | 텍스트를 토큰 ID로 변환하는 전처리 |
| Embedding | 토큰 ID를 벡터로 변환 |
| Self-Attention | 토큰 사이의 정보를 반영 |
| FFN | 개별 토큰의 표현을 변환 |
| Residual Connection·Normalization | Block 안에서 표현을 이어 전달하고 정규화 |
| LM Head | Hidden State를 Vocabulary에 대한 점수로 변환 |

언어 모델의 흐름을 개략적으로 보면 다음과 같다. 위치 정보를 반영하는 구체적인 방식은 모델마다 다르다.

```text
텍스트
    ↓ Tokenizer
토큰 ID
    ↓ Embedding과 위치 정보 처리
Transformer Block들
    ↓
Hidden State
    ↓ LM Head
Vocabulary에 대한 Logits
    ↓ 확률 변환과 토큰 선택
다음 토큰
```

## 2. Encoder와 Decoder가 참조하는 문맥

### 입력을 읽어 문맥 표현으로 만든다는 뜻

다음 두 문장에서 `배`가 같은 토큰 ID에 대응한다고 가정한다.

- 배를 먹었다.
- 배를 탔다.

초기 토큰 임베딩은 같을 수 있지만, Self-Attention을 거치면 주변 문맥을 반영해 서로 다른 Hidden State를 만들 수 있다. 같은 토큰이 한 문장에 여러 번 등장해도 위치와 주변 토큰에 따라 최종 표현은 달라질 수 있다.

| 구분 | Encoder | 생성용 Decoder |
| --- | --- | --- |
| Self-Attention | 양방향 | Causal |
| 참조 가능한 문맥 | 앞뒤 토큰 | 현재와 이전 토큰 |
| 대표 용도 | 분류, 검색, 문맥 이해 | 텍스트 생성 |

### 정답을 미리 보면 더 잘 학습하는 것 아닌가?

다음 토큰 예측이 목적일 때 미래 토큰을 미리 참조하면 정답 유출이 된다. 학습에서는 미래의 정답을 볼 수 있지만, 실제 생성 시에는 아직 그 토큰이 없기 때문이다.

따라서 Decoder는 Causal Mask로 참조 범위를 제한한다. 정답은 Loss를 계산하는 데 사용하되, 정답을 예측하는 위치가 그 미래 토큰을 Attention으로 미리 보게 하지는 않는다.

Encoder의 Masked Language Modeling은 예측할 토큰을 가리고 앞뒤 문맥으로 복원하는 별도의 학습 목적이다. 양방향 참조가 가능한 이유도 학습 목적과 입력 구성의 차이에서 이해해야 한다.

## 3. 세 가지 Transformer 구조와 모델 선택

| 구조 | 대표 모델 | 주요 용도 |
| --- | --- | --- |
| Encoder-only | BERT | 문장 분류, 토큰 분류, 임베딩 |
| Decoder-only | GPT, Qwen, Gemma | 텍스트 생성, 챗봇 |
| Encoder-Decoder | BART, T5 | 번역, 요약, 입력 기반 생성 |

GPT는 Decoder를 사용하지 않는 모델이 아니라 Decoder만 사용하는 모델이다. BART는 Encoder-only가 아니라 Encoder-Decoder 구조다.

Qwen·Gemma·DeepSeek의 대표적인 생성 모델도 Decoder-only 구조를 사용하지만, 구조가 비슷하다고 모두 GPT라는 모델 이름으로 부르는 것은 아니다.

### GPT는 왜 Encoder를 함께 사용하지 않는가?

Decoder-only는 하나의 Transformer 스택으로 입력 문맥을 처리하고 다음 토큰을 생성할 수 있다. 별도 Encoder와 Cross-Attention 없이 다양한 생성 작업을 같은 다음 토큰 예측 방식으로 다룰 수 있다.

### Decoder도 분류할 수 있는데 Encoder를 쓰는 이유는?

Decoder도 분류·요약·문맥 이해를 수행할 수 있다. 다만 모든 작업에 범용 생성 모델을 쓰는 것이 항상 효율적인 것은 아니다.

학습 중에는 이를 “Decoder는 소 잡는 칼, Encoder는 닭 잡는 칼”이라는 비유로 이해했다. 이 비유는 작업에 맞는 도구 선택을 떠올리는 데 도움을 주지만, 두 구조의 차이를 단순히 크기나 성능의 차이로 해석하면 안 된다. 핵심은 작업 목적과 문맥 처리 방식이다.

### 사내 문서 챗봇에는 어떻게 조합할 수 있는가?

BART와 T5는 GPT에 반드시 연결해야 하는 부품이 아니라 독립적으로 사용할 수 있는 모델이다. 사내 문서 챗봇도 목적에 따라 다음처럼 구성할 수 있다.

- 하나의 생성형 LLM으로 분류·요약·답변 생성까지 처리한다.
- 분류 모델과 요약 모델을 별도로 두고 생성형 LLM과 연동한다.

이는 가능한 구성에 관한 설명이며, 이번 학습에서 특정 구성을 구현하거나 성능을 비교한 결과는 아니다.

## 4. Encoder Memory와 Cross-Attention

Encoder-Decoder에서 Encoder가 만든 문맥 표현을 Encoder Memory라고 부른다. Decoder는 Cross-Attention으로 이 표현을 참조한다.

번역을 예로 들면 원문 전체는 이미 주어진 입력이므로 Decoder가 참조할 수 있다. 하지만 아직 생성하지 않은 번역문의 미래 토큰은 참조할 수 없다.

- 원문의 뒤쪽 위치: 이미 주어진 입력의 일부
- 출력문의 미래 위치: 아직 생성하지 않은 예측 대상

두 “미래 위치”는 다른 개념이다. Decoder-only는 별도 Encoder Memory 없이 입력 문맥과 생성 토큰을 Causal Self-Attention으로 처리한다.

## 5. Q·K·V와 입력마다 계산되는 값

| 표현 | 역할 |
| --- | --- |
| Query(Q) | 현재 토큰이 어떤 정보를 찾는지 표현 |
| Key(K) | 참조 대상 토큰이 어떤 정보로 비교될지 표현 |
| Value(V) | 참조 비율에 따라 실제로 전달할 정보 |

처음에는 Query가 “다른 토큰이 자신을 얼마나 참조할지”, Key가 “자신이 다른 토큰을 얼마나 참조할지” 나타낸다고 생각했다. 실제 계산은 현재 토큰의 Query와 참조 대상 토큰들의 Key를 비교하는 방식이다.

$$
\operatorname{Attention}(Q,K,V)
=\operatorname{softmax}\left(\frac{QK^{\mathsf T}}{\sqrt{d_k}}\right)V
$$

예를 들어 `나는 사과를 먹었다`에서 `먹었다`의 표현을 계산한다면, `먹었다`의 Query로 참조 가능한 토큰들의 Key와 관련도를 계산하고 Value를 가중합한다.

이는 생성 시 마지막 입력 위치의 Hidden State로 다음 토큰을 예측하는 절차와 구분해야 한다. Self-Attention은 각 Query 위치의 표현을 계산하는 연산이다.

| 구분 | 의미 | 언제 달라지는가? |
| --- | --- | --- |
| 모델 가중치 | 학습 가능한 파라미터 | 학습 시 Loss·역전파·Optimizer를 통해 갱신 |
| Attention Weight | 토큰을 참고하는 비율 | 입력에 따라 순전파에서 계산 |
| Hidden State | 모델 내부의 토큰 표현 | 각 입력과 층의 계산에 따라 생성 |

Self-Attention이 입력마다 새로운 Hidden State를 만든다는 것과 모델 파라미터를 학습으로 갱신한다는 것은 같은 의미가 아니다.

## 6. Hidden State에서 다음 토큰으로

Transformer를 통과한 출력은 모델 가중치가 아니라 Hidden State다. LM Head는 이를 Vocabulary에 대한 Logits로 변환한다.

Vocabulary 크기를 V라고 하면 일반적인 언어 모델에서 Shape은 다음과 같다.

```text
Hidden State: [B, L, D]
    ↓ LM Head
Logits:       [B, L, V]
```

설명을 위해 Vocabulary가 50,000개라고 가정하면 각 위치에서 50,000개의 점수를 계산한다. 이를 토큰마다 Python 반복문으로 계산해야 하는 것은 아니며, 행렬곱으로 여러 위치를 병렬 처리할 수 있다.

생성에서는 마지막 입력 위치의 Logits를 이용해 다음 토큰을 선택할 수 있다. Logits를 확률로 바꾸는 Softmax와, 그 확률을 바탕으로 실제 토큰을 고르는 방식도 구분한다.

## 오답 노트

| 혼동한 내용·점검할 질문 | 수정된 이해 |
| --- | --- |
| Transformer와 Self-Attention은 같은 개념인가? | Transformer는 전체 구조, Self-Attention은 내부 구성 요소다. |
| GPT는 Decoder를 쓰지 않는가? BART는 Encoder-only인가? | GPT는 Decoder-only, BART는 Encoder-Decoder다. |
| Query는 남이 나를 참고하는 정도, Key는 내가 남을 참고하는 정도다. | 현재 위치의 Query와 참조 대상의 Key를 비교해 Weight를 계산한다. |
| Attention이 표현을 바꾸는 것과 모델 가중치가 갱신되는 것이 같다. | 순전파에서 Weight·Hidden State를 계산하고, 학습에서는 역전파와 Optimizer로 파라미터를 갱신한다. |
| Transformer의 출력은 모델 가중치다. | 출력은 Hidden State이며, LM Head가 이를 토큰별 Logits로 바꾼다. |
