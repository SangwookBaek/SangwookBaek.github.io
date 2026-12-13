---
title: "RMM을 켠 뒤 GPU 메모리는 어떻게 변했을까?"
date: 2026-10-23 00:00:00 +0900
author: oogie
categories: [infra, gpu]
tags: [cuda,pytorch,cupy,rmm,numba,gpu,memory,gc]
use_math: false
---

[이전 글](/posts/gpu-memory-reserved-allocated-caching-allocator/)에서 추론 워커가 유휴 상태에도 16 GB쯤 캐시를 붙들고 있던 문제와, PyTorch·CuPy가 각자 메모리 풀을 따로 쓰는 문제를 풀려고 RMM(RAPIDS Memory Manager)을 검토했다. 작은 실험에서는 PyTorch가 지운 512 MiB를 CuPy가 추가 할당 없이 그대로 받아 썼고, 동기화 시점에 `release_threshold`를 넘는 메모리가 드라이버로 돌아가는 것도 확인했다.

그 결과를 보고 실제 추론 워커에도 RMM을 켰다. 그런데 사용량과 실행 시간을 모니터링해 보니 예상과 다른 문제가 두 가지 터졌다. 한 모델은 오히려 메모리 사용량이 크게 늘었고, 다른 모델 하나는 유난히 느려졌다.

## 왜 메모리 사용량이 늘었을까?

일단 같은 H100 MIG 슬롯에서 같은 워커 이미지, 모델, 입력으로 다시 돌렸다. RMM을 끄면 VRAM 피크는 22.91 GiB(331초), 켜면 31.18 GiB(338초)였다.

풀에 빈 공간이 많이 남은 건지 보려고 PyTorch 카운터를 찍어 보니, RMM을 붙이면 `getDeviceStats`가 예외를 냈다.

대신 RMM의 할당 통계(`current_bytes`, 아직 해제 요청이 안 온 미해제 할당량)와 배치별 텐서의 약한 참조(`weakref`)를 같이 찍어 봤다. 텐서를 직접 리스트에 담으면 내 코드가 붙잡게 되니 수명을 늘리지 않는 `weakref`로 살아 있는 개수만 셌다. [RMM 할당 통계](https://docs.nvidia.com/rmm/latest/user_guide/guide/#memory-statistics-and-profiling)

```text
batch=1   alive=1   rmm_current=8.94 GiB
batch=2   alive=2   rmm_current=11.14 GiB  (+2.19 GiB)
batch=3   alive=2   rmm_current=11.14 GiB
```

두 번째 배치에서 늘어난 2.19 GiB는 한 배치의 시계열 텐서 크기와 정확히 같았다. 계산 루프를 보면 PyTorch 텐서를 Numba 커널에 넘기려고 뷰를 만들지만, 매 배치 끝에서 둘 다 `del`로 지우고 있었다. [Numba의 배열 수명 설명](https://numba.readthedocs.io/en/0.61.2/cuda/cuda_array_interface.html#consuming-arrays)

```python
view = cuda.as_cuda_array(tensor)
kernel[blocks, threads](view, ...)
cuda.synchronize()
del view, tensor
```

그런데도 `alive`가 2로 남길래, 살아 있는 이전 텐서를 `gc.get_referrers()`로 거꾸로 따라가 봤다.

```text
Tensor (batch 1)
  <- MemoryPointer (_owner)
  <- DeviceNDArray (view)
  <- tuple (args)
  <- frame (_compile_for_args)
```

Numba 뷰의 `gpu_data._owner`가 1번 텐서를 가리키고 있었고, 그 뷰가 **첫 배치에서 커널을 JIT 컴파일한 Python 프레임(`_compile_for_args`)의 인자**에 남아 있었다. 세 번째 배치에 살아 있던 둘은 2번과 3번이 아니라 **1번과 3번**이었다.

<figure id="first-batch-refs" markdown="1">

![같은 계산 루프의 두 시점. 루프 변수는 2번 텐서에서 3번 텐서로 바뀐다. 첫 JIT 컴파일 프레임의 인자는 두 시점 모두 같은 1번 텐서를 가리킨다.](/assets/img/posts/rmm-memory-pool/gc-array-slots.svg)

<figcaption>번호는 텐서를 만든 배치다. 두 시점 사이에서 <code>del view, tensor</code>가 실행됐다.</figcaption>
</figure>

나머지 6.6 GiB는 같은 계산 함수를 두 번째로 호출했을 때 겹쳤다. 컴파일 프레임에서 자기를 호출한 쪽(`f_back`)을 따라가 보니, 이미 끝난 첫 호출의 지역 변수에 2.19 GiB짜리 작업 배열 세 개가 남아 있었다. 두 번째 호출이 자기 작업 배열을 만들면서 두 벌이 동시에 살아난 것이다.

두 번째 호출의 첫 배치에서 `gc.collect()`를 불러 보니, 1번 텐서와 작업 배열 세 개 몫인 **8.81 GiB**가 그대로 빠졌다.

```text
batch=35  alive=2   rmm_current=17.75 GiB  (2nd call)
  gc.collect()
          alive=1   rmm_current=8.94 GiB   (-8.81 GiB)
```

여기서 한 가지가 걸렸다. 텐서를 붙잡고 있던 건 Numba인데 왜 RMM을 켰을 때만 오래 남았을까?

RMM을 끄고 Python 자동 GC도 꺼봤더니 똑같이 31 GiB 넘게 뛰었다. 반대로 PyTorch 기본 할당자를 그대로 둔 채 테스트해 보니 `import rmm`만 추가하면 문제가 없었는데, `import cupy` 뒤에 `import rmm`을 넣자 할당자는 그대로인데도 1번 텐서가 남았다.

Python 3.10은 객체 할당과 해제 횟수의 차이를 보고 자동 GC를 돌린다고 한다. 실제로 GC가 돌 때마다 기록해 보니 첫 컴파일 도중 수집 시점이 조건마다 달랐다.

지금 내 추측은 워커 초기화 과정이 GC 타이밍을 바꿔 Numba 프레임의 순환 참조가 오래 남았다는 것이다. 정확히 어디서 순환이 닫히는지는 아직 확인하지 못했다. [Python 3.10의 GC 동작](https://docs.python.org/3.10/library/gc.html#gc.set_threshold)

배치마다 `gc.collect()`를 넣고 끝까지 돌려 보니 피크가 **31.18 GiB에서 22.37 GiB**로 내려왔다. 대신 실행 시간은 338초에서 352초로 늘었다.

## 다른 모델은 왜 느려졌을까?

앞의 모델이 GC 타이밍 문제였다면, GCP(L4·A100)에서 추론 결과를 비교하다 발견한 다른 모델의 속도 저하는 성격이 달랐다.

같은 입력을 돌리는 데 A100에서 RMM을 켠 쪽은 541초(`forward` 472초), 끈 쪽은 171초(`forward` 110초)가 걸렸다. L4에서도 769초와 336초였다. 서로 다른 VM이라 환경 차이가 섞여 있긴 했지만, 감안해도 차이가 너무 컸다.

코드를 보니 이 모델은 셀을 2,048개씩 나눠 243번 반복 계산한다. 청크 하나에 attention key·value만 10 GiB 넘게 쓰는데, 매 청크가 끝날 때마다 `.cpu().numpy()`로 결과를 CPU에 가져오고 있었다. CPU가 값을 받으려면 앞선 GPU 계산이 끝날 때까지 동기화해야 한다.

CUDA 문서에 따르면 풀에 미사용 메모리가 `release_threshold`보다 많을 때 동기화가 일어나면 CUDA가 초과분을 시스템에 돌려주려고 한다. [CUDA의 메모리 풀 반납 기준](https://docs.nvidia.com/cuda/archive/12.6.3/cuda-c-programming-guide/index.html#physical-page-caching-behavior) 당시 워커의 반납 기준은 4 GiB였다.

그러면 매 청크 끝의 동기화마다 4 GiB 초과분을 돌려줬다가 다음 청크에서 다시 받아오는 걸까? VM 차이를 없애고 같은 H100 MIG 슬롯에서 반납 기준만 4 GiB에서 40 GiB로 올려 `forward` 구간을 비교했다.

| H100 설정 | forward | VRAM 피크 |
| --- | ---: | ---: |
| PyTorch 기본 할당자 | 114.0초 | 19.31 GiB |
| RMM, 반납 기준 4 GiB | 146.3초 | 21.95 GiB |
| RMM, 반납 기준 40 GiB | 119.9초 | 21.95 GiB |

반납 기준을 올리자 늘어난 32초 중 약 26초가 줄었다. VRAM 피크는 둘 다 21.95 GiB로 똑같아서, 청크 사이에 메모리를 돌려줬다 다시 받아오는 비용이 시간을 먹었다는 추측과 맞았다. 다만 기준을 40 GiB까지 올려도 PyTorch 기본 할당자보다 여전히 느리고 메모리도 더 썼다.

## 다시 돌아와서, RMM을 계속 쓸까?

RMM을 켜고 겪은 두 문제는 결국 따로 떼어 봐야 했다. 첫 번째 모델의 VRAM 급증은 RMM 풀 자체가 아니라 Numba 첫 컴파일 프레임과 초기화로 인한 GC 타이밍 변화가 겹친 쪽으로 보이고, 두 번째 모델의 속도 저하는 청크 동기화마다 `release_threshold`가 반납·재확보를 일으킨 영향이 컸다.

작은 512 MiB 실험에선 기대대로 재사용이 됐지만, 정작 실제 모델 두 개에서는 H100에서도 메모리나 속도 이득을 보지 못했고 `memory_allocated()` 같은 PyTorch 메모리 통계까지 잃게 됐다.

무엇보다 RMM을 검토하던 전제가 달라졌다. 원래는 연구자들과 같은 GPU 서버를 나눠 쓰다 보니, 워커가 유휴 상태에 붙들고 있는 캐시 블록이 연구자 작업의 OOM 원인이 되곤 했다. 어차피 RMM으로 풀을 합쳐도 다른 프로세스인 연구자와 직접 나눠 쓰는 건 아니고, 기준을 넘는 메모리가 동기화 때 드라이버로 돌아가길 기대하는 구조였다.

그런데 결국 서버를 제품용으로만 쓰게 되면서 옆 프로세스의 OOM을 걱정할 이유가 사라졌다. 워커 안에서도 태스크가 끝날 때 기본 할당자의 캐시를 비워 줄 수 있으니 굳이 같은 풀에 담지 않아도 OOM이 나지 않을 것 같았고, RMM은 오히려 안 쓰게 됐다.
