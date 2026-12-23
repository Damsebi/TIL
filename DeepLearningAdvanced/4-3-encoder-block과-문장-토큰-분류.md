# Encoder Block과 문장·토큰 분류

> 학습일: 2026-09-03

## 핵심 정리

- Encoder Block의 Self-Attention은 토큰 사이의 정보를 교환하고, FFN은 각 토큰의 Hidden State를 개별적으로 변환한다.
- FFN은 일반적으로 차원을 확장하고 활성화 함수를 적용한 뒤 원래 차원으로 축소한다. 같은 Block의 각 토큰에는 같은 FFN 파라미터를 사용한다.
- 여러 Encoder Block을 지나도 일반적으로 출력 Shape `(B, L, D)`는 유지된다.
- Hidden State는 실제 표현 벡터이고, Hidden Dimension은 그 벡터를 구성하는 성분의 개수다.
- 문장 분류는 Pooling 등으로 문장 벡터를 만들어 `(B, C)`를 출력하고, 토큰 분류는 토큰 축을 유지해 `(B, L, C)`를 출력한다.
- Padding Mask는 Attention에서 패딩을 참조하지 않도록 한다. Masked Mean Pooling은 문장 벡터를 만들 때 패딩을 평균에서 제외한다.

## 1. Self-Attention과 FFN의 역할

Encoder Block은 Self-Attention, FFN, Residual Connection, Normalization 등을 사용해 문맥 표현을 갱신한다. 이 중 Self-Attention과 FFN은 서로 다른 역할을 맡는다.

| 구성 요소 | 역할 |
| --- | --- |
| Self-Attention | 다른 토큰의 정보를 참조해 문맥 반영 |
| FFN | 각 토큰의 벡터를 개별적으로 변환 |

FFN은 일반적으로 다음 흐름을 사용한다.

```text
Hidden Dimension
    ↓ 선형 변환으로 확장
Intermediate Dimension
    ↓ 활성화 함수
    ↓ 선형 변환으로 축소
Hidden Dimension
```

같은 Block에서는 모든 토큰에 동일한 FFN 파라미터를 적용한다. 토큰마다 별도의 FFN을 만드는 것은 아니다.

중간 차원은 달라질 수 있지만 다시 D차원으로 돌아오므로, 여러 Encoder Block을 통과한 출력도 일반적으로 `(B, L, D)`를 유지한다. Shape이 같더라도 벡터에 담긴 값과 문맥 정보는 달라진다.

### 활성화 함수가 필요한 이유

이전 실습에서 선형적인 구조를 사용했을 때 Validation Loss가 컸던 경험을 떠올렸다. 이는 비선형 변환의 필요성과 연결해 이해한 경험이며, 이번 장에서 FFN 유무의 성능을 비교한 실험은 아니다.

선형 계층만 연속으로 쌓으면 하나의 선형 변환으로 표현할 수 있다. FFN에 활성화 함수를 사용하면 각 토큰의 정보를 더 복잡한 비선형 방식으로 변환할 수 있다.

다만 FFN을 제거했다고 Transformer 전체가 선형 모델이 되는 것은 아니다. Self-Attention에도 입력에 의존하는 Q·K의 내적과 Softmax 등 비선형 연산이 포함되어 있다.

## 2. Softmax는 단순히 합만 1로 만드는가?

처음에는 Softmax를 값의 합을 1로 맞추는 연산으로만 이해했다. 실제로는 각 점수에 지수함수를 적용한 뒤 정규화한다.

$$
\operatorname{softmax}(x)_i=\frac{e^{x_i}}{\sum_j e^{x_j}}
$$

출력값의 합은 1이 되며, 더 높은 입력 점수에 상대적으로 큰 비중을 준다. Attention에서는 이 값을 각 Value를 얼마나 반영할지 결정하는 가중치로 사용한다.

## 3. Hidden State와 Hidden Dimension

| 용어 | 의미 |
| --- | --- |
| Hidden State | 모델 내부에서 계산된 실제 표현 벡터 |
| Hidden Dimension | 하나의 표현 벡터를 구성하는 성분 수 |

예를 들어 토큰이 5개이고 Hidden Dimension이 3인 경우를 생각할 수 있다. 다음 숫자는 설명용으로 정한 값이다.

```python
hidden_states = [
    [1, 2, 3],
    [2, 3, 4],
    [3, 4, 5],
    [4, 5, 6],
    [5, 6, 7],
]

batch_hidden_states = [hidden_states]
```

- `hidden_states`: 토큰 5개에 대한 3차원 벡터들, 배열로 보면 `(5, 3)`
- `batch_hidden_states`: 배치 축을 추가한 구조, 배열로 보면 `(1, 5, 3)`

토큰 표현이 몇 개인지를 나타내는 L과, 각 표현의 성분 수를 나타내는 D는 다르다.

## 4. Mean Pooling과 분류 출력

### 여러 토큰을 문장 벡터 하나로 모으기

문장 분류에서는 문장 전체를 대표하는 벡터가 필요하다. Mean Pooling은 토큰들의 같은 차원끼리 평균을 내는 방식이다.

| 토큰 | Hidden State |
| --- | --- |
| 토큰 1 | `[1, 2, 3]` |
| 토큰 2 | `[2, 3, 4]` |
| 토큰 3 | `[3, 4, 5]` |
| 토큰 4 | `[4, 5, 6]` |
| 토큰 5 | `[5, 6, 7]` |
| 평균 | `[3, 4, 5]` |

```text
Mean Pooling 전: (1, 5, 3)
    ↓ 토큰 축의 평균
Mean Pooling 후: (1, 3)
```

각 토큰 벡터를 평균내 문장 벡터로 만들고, 분류 계층에 전달해 클래스별 점수를 구한다고 이해했다. 분류 계층은 Logits를 출력하며, 상호 배타적인 클래스의 확률이 필요하면 Softmax를 적용한다.

Mean Pooling 외에 `[CLS]` 토큰의 Hidden State를 문장 대표 벡터로 사용하는 방식도 있다.

### 문장 분류와 토큰 분류의 Shape

클래스 개수를 C라고 하면 출력은 다음과 같다.

| 작업 | Encoder 출력 | 분류 계층에 넣는 표현 | 분류 Logits |
| --- | --- | --- | --- |
| 문장 분류 | `(B, L, D)` | Pooling 등을 거친 `(B, D)` | `(B, C)` |
| 토큰 분류 | `(B, L, D)` | 각 토큰의 `(B, L, D)` | `(B, L, C)` |

문장 분류는 토큰들을 하나의 대표 표현으로 모으고, 토큰 분류는 각 위치의 예측이 필요하므로 L을 유지한다.

## 5. Padding Mask와 Masked Mean Pooling

### Attention에서 패딩 참조 막기

길이가 다른 입력을 배치로 묶으면 `[PAD]`가 추가될 수 있다. 다음은 길이를 4로 맞춘 별도의 배치 예시다.

```python
attention_mask = [
    [1, 1, 1, 0],
    [1, 1, 1, 1],
]
```

Hugging Face의 일반적인 Attention Mask에서 `1`은 유효 토큰, `0`은 패딩이다. 패딩 Key에 해당하는 Attention Score를 Softmax 전에 음의 무한대로 두면 가중치가 0이 되어 다른 토큰이 패딩 정보를 참조하지 않게 할 수 있다.

### Padding Mask가 있으면 평균에도 패딩이 빠지는가?

Attention에서 패딩 참조를 막는 것과 Pooling에서 패딩을 제외하는 것은 별개다. 다음 숫자는 두 평균의 차이를 설명하기 위한 예시다.

| 토큰 | Hidden State | 유효 여부 |
| --- | --- | --- |
| 나는 | `[1, 2, 3]` | 1 |
| 사과를 | `[2, 3, 4]` | 1 |
| 먹었다 | `[3, 4, 5]` | 1 |
| `[PAD]` | `[0, 0, 0]` | 0 |

- 패딩 포함 평균: `[1.5, 2.25, 3]`
- 패딩 제외 평균: `[2, 3, 4]`

패딩 벡터가 0이어도 분모에 패딩 개수까지 들어가면 평균이 달라진다. 실제 패딩 위치의 최종 Hidden State가 반드시 0인 것도 아니므로 Mask를 기준으로 제외해야 한다.

유효 토큰을 나타내는 값이 mᵢ, Hidden State가 hᵢ라면 Masked Mean Pooling은 다음과 같다.

$$
h_{\text{sentence}}=\frac{\sum_i m_i h_i}{\sum_i m_i}
$$

유효 토큰이 하나 이상 있다는 전제에서, 유효 벡터만 합산하고 유효 토큰 수로 나눈다.

## 오답 노트

| 혼동한 내용·점검할 질문 | 수정된 이해 |
| --- | --- |
| Softmax는 단순히 값의 합만 1로 만든다. | 지수함수를 적용한 뒤 정규화한다. 단순히 원래 값의 합으로 나누는 것과 다르다. |
| Hidden State의 개수와 Hidden Dimension은 같은가? | L은 토큰 표현의 개수, D는 각 벡터의 성분 수다. |
| Padding Mask를 적용하면 Mean Pooling에서도 자동으로 빠지는가? | Attention 참조 차단과 평균 계산은 별개다. Pooling에서도 Mask로 패딩을 제외한다. |
| 패딩 벡터가 0이면 평균에 포함해도 되는가? | 분모가 달라지므로 평균이 왜곡된다. 유효 토큰 수로 나눠야 한다. |
