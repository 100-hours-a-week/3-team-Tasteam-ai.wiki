Q. sentiment batch에서 score에 meta tensor를 반환
```
        "sentiment": "{\"code\":500,\"message\":\"배치 감성 분석 중 오류 발생: Tensor.item() cannot be called on meta tensors\",\"details\":\"배치 감성 분석 중 오류 발생: Tensor.item() cannot be called on meta tensors\",\"request_id\":\"f1bd130e-3da8-4207-8d68-70303b4cd0e9\"}"
```

A.

원인
• 0|21: Tensor. item) cannot be called on meta tensors
• HuggingFace 파이프라인에서 meta tensor(실제 값이 없는 placeholder)에 - item()
이 호출되면서 발생하는 현상입니다.
(al: device_map="auto"
등으로 lazy 로딩될 때, 또는 파이프라인 내부에서 score를 숫자로
바꾸는 과정에서 발생)
수정 사항 (src/sentiment_analysis.py)
1. _score_to_float(score) F7ł
• 파이프라인 출력의 score 가 tensor(또는 meta tensor)여도 안전하게 float 으로 변
환
• int / float 이면 그대로 변환, tensor면
- item() 시도 후 실패 시(meta tensor 등)
0.0 반환
• _classify_with_hf_only O|1 out[1] get("score", 0.0) CHL _score_t
o_float (ran_score) 사용하도록 변경
2. 파이프라인 생성 시 meta device 억제
• pipeline(.., model_kwargs=f"device_map": None}) ÷7|
• 모델을 한 디바이스에만 올리도록 해서, meta device로 남는 텐서가 생기지 않게 함

이제 감성 분석 API는 meta tensor 때문에 500이 나지 않고, 정상적으로 비율을 반환해야 합니 다.
다시 한 번 run_alL_restaurants_api. py로 전체 레스토랑 돌려보시고, 여전히 같은 에러 가 나오면 그때는 파이프라인 내부에서 . item() 이 호출되는 경우라 transformers 버전/옵션 을 더 조정해야 할 수 있습니다.
참고: 요약/비교가 전부 리뷰가 부족하여..."로 나오는 것은 벡터 DB에 해당 레스토랑 리뷰가 없거 나 매우 적을 때 나오는 정상 fallback일 수 있습니다. 벡터 업로드( tasteam_app_data.json
☆/vector/upLoad)가 제대로 된 뒤에 다시 실행해 보시면, 리뷰가 많은 레스토랑부터는 요 약/비교가 채워질 가능성이 큽니다.

---

원인

hf_result = await asyncio.to_thread(
    self._classify_with_hf_only, reviews
)

asyncio.to_thread는 별도의 쓰레드에서 실행되는데, 문제는:

_get_sentiment_pipeline()이 매번 호출될 때마다 새로운 모델을 로드하려고 시도
여러 쓰레드에서 동시에 모델을 로드하려고 하면 transformers 라이브러리 내부에서 meta tensor 상태 충돌 발생
특히 from_pretrained()가 쓰레드 안전하지 않은 방식으로 동작

해결책

import threading
from typing import Optional

class SentimentAnalyzer:
    def __init__(self):
        # ... 기존 초기화 코드 ...
        self._pipeline = None
        self._pipeline_lock = threading.Lock()  # 쓰레드 락 추가
    
    def _get_sentiment_pipeline(self):
        """쓰레드 안전한 파이프라인 싱글톤"""
        if self._pipeline is None:
            with self._pipeline_lock:  # 락으로 보호
                # Double-checked locking
                if self._pipeline is None:
                    from transformers import pipeline
                    import torch
                    
                    device = 0 if torch.cuda.is_available() else -1
                    
                    self._pipeline = pipeline(
                        'sentiment-analysis',
                        model=self.model_name,
                        device=device
                    )
        
        return self._pipeline
    
    def _classify_with_hf_only(self, reviews: List[str]) -> List[Dict]:
        """HuggingFace 모델만 사용하여 감성 분석"""
        if not reviews:
            return []
        
        # 파이프라인 한 번만 로드
        pipe = self._get_sentiment_pipeline()
        
        all_results = []
        batch_size = 32
        
        for i in range(0, len(reviews), batch_size):
            batch = reviews[i:i + batch_size]
            outputs = pipe(batch, top_k=None)
            all_results.extend(outputs)
        
        return all_results