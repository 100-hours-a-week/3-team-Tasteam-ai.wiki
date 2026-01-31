# 트러블슈팅

## comparison_display LLM 변동성

### 현상

`comparison_display` 해석 문장이 10번 중 약 9번은 일관되게 나오나, 1번 정도 예외적으로 다른 표현이 나올 수 있음.

### 예시

**일반 (대부분)**:
- 서비스 만족도는 평균보다 약 3% 높아요. 서비스에 대한 고객 만족도가 평균보다 약간 높은 편입니다.
- 가격 만족도는 평균보다 약 175% 높아요. 고객들은 가격에 대한 만족도가 평균보다 높은 편이며, 많은 리뷰가 이를 뒷받침하고 있습니다.

**가끔 나타나는 변형**:
- 서비스 만족도는 평균보다 약 3% 높아요. 서비스에 대한 고객 만족도가 평균보다 약간 높은 편이며, **리뷰 수가 적지 않아 신뢰할 수 있는 결과입니다.**
- 가격 만족도는 평균보다 약 175% 높아요. 가격에 대한 고객 만족도가 평균보다 높은 **비율이 상당히** 높으며, 많은 리뷰가 이를 뒷받침하고 있습니다.

### 원인

| 원인 | 설명 |
|------|------|
| Temperature 0.3 | `llm_utils.generate_comparison_interpretation_async`에서 `temperature=0.3` 사용. 0이 아니면 확률적 샘플링으로 동일 입력에도 출력이 가끔 달라짐. |
| n_reviews 프롬프트 포함 | user_content에 `리뷰 수(표본 수): {n_reviews}`를 넣어 LLM이 이 값을 활용해 "리뷰 수가 적지 않아 신뢰할 수 있는 결과입니다" 등 추가 해석을 할 수 있음. |
| 금지 표현 목록 미포함 | "최고", "압도적", "완벽"만 금지. "상당히", "신뢰할 수 있는" 등은 금지 목록에 없어 사용될 수 있음. |
| 출력 검증 없음 | LLM 출력에 대한 사후 검증/교정 로직이 없어 변형 문장이 그대로 반환됨. |

### 현재 코드 (`src/llm_utils.py`)

```python
async def generate_comparison_interpretation_async(
    self,
    category: str,
    lift_pct: float,
    tone: str,
    n_reviews: int,
) -> Optional[str]:
    system_content = (
        "당신은 음식점 비교 해석 문장을 만드는 도우미입니다. "
        "반드시 다음을 지킵니다: (1) 주어진 숫자를 그대로 사용하고, 숫자 계산이나 새 숫자 생성 금지. "
        "(2) '최고', '압도적', '완벽' 등 과장 표현 금지. "
        "(3) 표본 톤에 맞춰 자연스럽게 한 문장만 출력. "
        "(4) lift는 '만족도가 평균보다 높은 비율'입니다. 가격 lift가 높다 = 가성비/가격에 대한 고객 만족도가 평균보다 높음. "
        "'가격 상승', '가격 인상', '가격이 올랐다' 등과 혼동 금지. "
        "반드시 JSON 형식으로만 답하세요: {\"interpretation\": \"한 문장\"}"
    )
    user_content = (
        f"카테고리: {category}. lift 퍼센트: {round(lift_pct)}% (만족도가 평균보다 이만큼 높음). "
        f"표본 톤: {tone}. 리뷰 수(표본 수): {n_reviews}. "  # ← n_reviews 포함 (원인 2)
        "위 톤을 반영해 해석 문장 한 문장만 만들어 주세요. 해석 문장 안에 숫자를 넣지 마세요."
    )
    # ...
    raw = await self._generate_response_async(
        messages,
        temperature=0.3,  # ← 원인 1
        max_new_tokens=80,
    )
```

### 해결 방안

1. **temperature 낮추기** (700행 근처):
```python
raw = await self._generate_response_async(
    messages,
    temperature=0.0,  # 또는 0.1
    max_new_tokens=80,
)
```

2. **n_reviews 제거** (user_content):
```python
user_content = (
    f"카테고리: {category}. lift 퍼센트: {round(lift_pct)}% (만족도가 평균보다 이만큼 높음). "
    f"표본 톤: {tone}. "
    "위 톤을 반영해 해석 문장 한 문장만 만들어 주세요. 해석 문장 안에 숫자를 넣지 마세요."
)
```

3. **금지 표현 확대** (system_content):
```python
"(2) '최고', '압도적', '완벽', '상당히', '신뢰할 수 있는' 등 과장·추가 해석 표현 금지. "
"(2-1) '리뷰 수가', '표본 수가' 등 리뷰/표본 수에 대한 직접 언급 금지. "
```

4. **출력 필터** (interp 반환 전):
```python
# 반환 직전에 검증
FORBIDDEN_PHRASES = ("리뷰 수가", "표본 수가", "신뢰할 수 있는", "상당히 높")
if interp and any(p in interp for p in FORBIDDEN_PHRASES):
    return None  # 폴백으로 format_comparison_display 사용
return interp.strip() if isinstance(interp, str) else None
```
