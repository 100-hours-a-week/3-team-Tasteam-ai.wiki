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