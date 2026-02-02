가능해. 그리고 네가 준 숫자 조합( **스레드 32개 + CPU 500%** )은 사실 “거의 정답지”처럼 원인이 딱 떠오르는 패턴이 있어.

---

## 왜 “Qdrant on-disk 업로드”가 Python CPU 500%, 스레드 32개가 되나?

### 핵심

**on-disk는 ‘저장 위치’일 뿐이고**, 업로드 과정에서 보통 아래 작업들이 같이 일어나:

1. **임베딩 생성(가장 흔한 원인)**
2. **배치/병렬 업서트(클라이언트 단에서 동시 요청)**
3. **토크나이저/BLAS/OpenMP 같은 네이티브 라이브러리의 멀티스레딩**
4. (별개로) **Qdrant 서버 쪽에서도 인덱스(HNSW) 구축으로 CPU 사용**

그런데 너는 “파이썬 프로세스가 CPU 500%”라고 했지?
→ 보통 **1) 또는 2) + 3)** 조합이야.

---

## 1) 스레드 32개는 “기본 ThreadPoolExecutor” 숫자일 확률이 높음

파이썬에서 이런 코드 패턴 있지 않아?

* `asyncio.to_thread(...)`
* `loop.run_in_executor(None, ...)`
* `concurrent.futures.ThreadPoolExecutor()`를 명시 안 하고 기본값 사용
* 혹은 내부 라이브러리가 threadpool을 씀

이때 기본 스레드 수가 보통:

> `min(32, (os.cpu_count() or 1) + 4)`

이라서 **딱 32개가 자주 나온다.**

즉, 너의 파이프라인이 **“업로드를 비동기/병렬로 밀어넣는 구조”**면
클라이언트가 스레드를 32개까지 만들고, 그중 일부가 계속 CPU를 쓸 수 있어.

---

## 2) CPU 500%는 “파이썬이 CPU 5코어를 동시에 쓰는 중”이라는 뜻

500% = 5코어 풀가동.
파이썬은 GIL 때문에 “원래” CPU 병렬이 안 된다고들 하지만…

### GIL이 있어도 병렬이 되는 대표 케이스

* **토크나이저(HuggingFace tokenizers)**: Rust/네이티브로 GIL 해제 + 내부 병렬
* **NumPy/BLAS(MKL/OpenBLAS)**: 내부적으로 스레드 사용
* **PyTorch CPU 연산**: intra-op / inter-op thread 사용
* **압축/해시/JSON 등 네이티브 확장**: GIL 해제 가능

그래서 “파이썬 프로세스가 멀티코어를 쓰는 것처럼” 보일 수 있어.

---

## 3) “리뷰 17,373개”면 업로드 자체보다 **임베딩 생성**이 더 무겁기 쉬움

Qdrant에 올릴 때 보통 흐름이:

1. 리뷰 텍스트 전처리
2. **임베딩 모델로 벡터화**
3. 배치로 upsert

여기서 CPU를 가장 많이 태우는 건 대개 2)야.
특히:

* CPU 임베딩(또는 토크나이징이 병목)
* 배치가 크고 동시성이 크면 토크나이저가 스레드를 많이 씀

---

## 4) “on-disk”라도 인덱스 구축/세그먼트 처리 때문에 CPU를 쓴다

이건 **Qdrant 서버 프로세스** 쪽 CPU가 오르는 이유고,
네가 본 “파이썬 CPU 500%”랑은 별개일 수 있지만 같이 발생할 수 있어.

* 업서트가 들어오면 Qdrant는 세그먼트/인덱스 업데이트를 함
* 특히 HNSW 인덱싱(설정에 따라) CPU 사용이 큼

---

# 바로 확인할 수 있는 체크리스트

## A) 정말 임베딩 생성이 CPU를 먹는지?

업서트 직전/직후에 로그로 시간 찍어봐:

* “임베딩 생성 시간”
* “Qdrant upsert 시간”

임베딩이 대부분이면 원인 확정.

## B) 스레드 32개가 어디서 생겼는지?

* `ps -o nlwp <pid>` 로 스레드 수 확인
* `htop`에서 Threads 보기(스레드 이름이 보이면 더 좋음)
* 파이썬 코드에 `to_thread` / `run_in_executor` / threadpool 사용 흔적 찾기

---

# 해결/완화 방법 (바로 적용 가능한 것들)

## 1) “스레드 32”가 asyncio threadpool이라면: 스레드 수 제한

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

executor = ThreadPoolExecutor(max_workers=8)
loop = asyncio.get_event_loop()
loop.set_default_executor(executor)
```

또는 `to_thread`를 남발하지 말고, 동시 작업 수를 `Semaphore`로 제한.

## 2) 토크나이저 병렬이 과하면 끄기

환경변수:

```bash
export TOKENIZERS_PARALLELISM=false
```

## 3) MKL/OpenBLAS/OpenMP 스레드 제한

```bash
export OMP_NUM_THREADS=4
export MKL_NUM_THREADS=4
export OPENBLAS_NUM_THREADS=4
```

(이거 하나로 CPU 폭주가 깔끔히 잡히는 경우 많아.)

## 4) Qdrant 업서트 동시성/배치 크기 조절

* batch size를 너무 크게 잡으면 클라이언트/서버 둘 다 부하
* 동시 업서트 요청을 2~8 정도로 제한해도 총 처리시간이 오히려 좋아질 때가 많음(큐 폭주 방지)

---

# 네 상황에서 “가장 그럴듯한 1순위 원인”

**기본 ThreadPoolExecutor(최대 32) + 임베딩/토크나이저/BLAS 멀티스레딩** 조합.

* 스레드가 딱 32인 게 너무 강한 힌트야.

---

원하면, 네가 “업로드 코드(embedding 생성 + upsert 부분)”를 그대로 붙여줘.
그러면 **어느 라인이 스레드/CPU를 만드는지**랑 **동시성/배치 파라미터를 어디까지 줄이면 좋은지**를 딱 짚어서 수정안을 바로 써줄게.
