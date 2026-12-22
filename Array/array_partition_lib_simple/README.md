# Vitis HLS 튜토리얼: 배열 분할 라이브러리 (`hls::gather`)

이 튜토리얼에서는 AMD Vitis™ HLS의 `array_partition_lib_simple` 예제를 사용하여, 컴파일 타임에 알 수 없는 **런타임(Runtime) 가변 인덱스**로 배열에 접근할 때 **`hls::gather`** 라이브러리를 활용하여 **II=1 (매 클럭 사이클마다 병렬 접근)** 성능을 달성하는 방법을 학습합니다.

## 1. 학습 목표 및 핵심 개념

### 왜 `#pragma HLS ARRAY_PARTITION`만으로는 부족할까요?

이전 튜토리얼들에서는 배열의 접근 패턴(행 또는 열)이 컴파일 타임에 고정되어 있었습니다. 따라서 Vitis HLS 컴파일러가 4개 또는 16개의 동시 접근이 서로 다른 메모리 뱅크(Bank)를 향한다는 것을 **정적으로(Statically) 증명**할 수 있었습니다.

하지만 이 예제처럼 보폭(Stride) `s`가 **런타임 입력 값**으로 들어오는 경우:
$$A[i], \quad A[i + s], \quad A[i + 2s], \quad A[i + 3s]$$

* 컴파일러는 `s`가 어떤 값일지(예: `s = 4`이면 모두 같은 뱅크에 충돌!) 미리 알 수 없습니다.
* 따라서 `#pragma HLS ARRAY_PARTITION`만 사용하면 안전을 위해 **순차 접근(II > 1)**으로 폴백(Fallback)하여 성능이 떨어집니다.

### 해결책: `hls::gather<T, K>`
`hls_array_partition.h`에서 제공하는 **`hls::gather<T, K>`** 함수는 "뱅크 충돌이 없다"는 증명 책임을 **컴파일러에서 개발자(호출자)에게 넘기는 기법**입니다.
* 개발자가 **서로소(Coprime) 조건** 등을 만족하는 인덱스를 넘겨준다고 보장하면, HLS는 인덱스 패턴에 관계없이 무조건 **II=1 병렬 접근 하드웨어**를 생성합니다.

## 2. 예제 파일 구성

| 파일명 | 설명 |
| :--- | :--- |
| `array_partition_lib_simple.h` | `hls_array_partition.h`, `hls_vector.h` 포함 및 `ARRAY_SIZE = 40`, `K = 4` 정의 |
| `array_partition_lib_simple.cpp` | `hls::gather`를 이용해 4개의 원소를 동시에 읽어 합산하는 커널 코드 |
| `array_partition_lib_simple_test.cpp` | `K=4`와 서로소(홀수)인 다양한 `s` 값으로 결과를 검증하는 테스트벤치 |
| `hls_config-for-commandline-use.cfg` | 명령줄 실행용 HLS 설정 파일 (`xcvc1902`, `2ns` 클럭) |
| `run_hls.tcl` / `run.py` / `run_vitis_commandline.sh` | 다양한 방식으로 HLS를 실행하기 위한 자동화 스크립트 |

## 3. 소스 코드 상세 분석

### 3.1 헤더 파일 (`array_partition_lib_simple.h`)
```cpp
#include "hls_array_partition.h"
#include "hls_vector.h"

#define ARRAY_SIZE 40
#define K 4
```
* `hls_array_partition.h`: `hls::gather` 함수를 사용하기 위해 필요합니다.
* `hls_vector.h`: `gather`의 반환값인 벡터 타입(`hls::vector`)과 `reduce_add()` 메서드를 사용하기 위해 포함합니다.

### 3.2 핵심 커널 코드 (`array_partition_lib_simple.cpp`)
```cpp
float array_partition_lib_simple(float A[ARRAY_SIZE], size_t i, size_t s) {
#pragma HLS ARRAY_PARTITION variable=A cyclic factor=K
    auto v = hls::gather<float, K>(A, {i + s*0, i + s*1, i + s*2, i + s*3});
    return v.reduce_add();
}
```
1. **`#pragma HLS ARRAY_PARTITION variable=A cyclic factor=K`**
   * 배열 `A`를 `K = 4`개의 메모리 뱅크로 순환 분할(Cyclic Partitioning)합니다.
2. **`hls::gather<float, K>(A, { ... })`**
   * `A`에서 4개의 인덱스(`i + s*0`, `i + s*1`, `i + s*2`, `i + s*3`)에 있는 `float` 데이터를 **단 한 클럭 사이클(II=1)에 동시에 읽어** `hls::vector<float, 4>` 타입의 변수 `v`에 담아 반환합니다.
3. **`v.reduce_add()`**
   * 벡터 `v`에 담긴 4개의 값을 트리(Tree) 구조의 덧셈기로 빠르게 합산하여 반환합니다.

### 3.3 테스트벤치의 서로소(Coprime) 조건 (`array_partition_lib_simple_test.cpp`)
```cpp
    // Stride must be coprime with K=4 (i.e. odd) to guarantee conflict-free
    // banks for hls::gather's cyclic partitioning.
    struct { size_t i; size_t s; } tests[] = {
        {0, 1},   // consecutive: A[0]+A[1]+A[2]+A[3]
        {4, 1},   // consecutive: A[4]+A[5]+A[6]+A[7]
        {2, 3},   // stride 3:    A[2]+A[5]+A[8]+A[11]
        {0, 5},   // stride 5:    A[0]+A[5]+A[10]+A[15]
        {1, 9},   // stride 9:    A[1]+A[10]+A[19]+A[28]
    };
```
* 배열이 `cyclic factor=4`로 분할되었으므로, 각 원소의 뱅크 번호는 `(인덱스) % 4`로 결정됩니다.
* 보폭 `s`가 `4`와 **서로소(즉, 홀수: 1, 3, 5, 9 등)**이면 4개의 인덱스는 항상 서로 다른 4개의 뱅크(`0, 1, 2, 3`)에 하나씩 매핑됩니다.
  * *예시 (`i = 2, s = 3`):* 인덱스 `2, 5, 8, 11` → 뱅크 `2, 1, 0, 3` (충돌 없음!)
* **주의:** 만약 `s = 2`나 `s = 4`처럼 짝수를 넣으면 같은 뱅크에 동시 접근하게 되어 잘못된 결과가 나오거나 하드웨어 충돌이 발생합니다.

## 4. 실습 따라하기 (3가지 실행 방법)

### 방법 1: Python 스크립트 사용 (Vitis Unified IDE 권장)
```bash
vitis -s run.py
```
* 실행 후 생성된 `./workspace/` 디렉토리를 Vitis Unified IDE에서 워크스페이스로 열면 합성 리포트를 확인할 수 있습니다.

### 방법 2: Tcl 스크립트 사용
```bash
vitis-run --mode hls --tcl run_hls.tcl
```
* `run_hls.tcl`의 `hls_exec = 2` 설정에 따라 **C 시뮬레이션 → C 합성 → Co-Simulation** 순서로 진행됩니다.

### 방법 3: 명령줄 쉘 스크립트 사용 (`v++` 및 `vitis-run`)
이 예제의 쉘 스크립트는 단계별 키워드를 인자로 받습니다.
```bash
# 도움말 확인
./run_vitis_commandline.sh help

# C 시뮬레이션만 실행
./run_vitis_commandline.sh csim

# C 시뮬레이션, 합성, Co-Simulation 순차 실행
./run_vitis_commandline.sh csim csynth cosim
```

## 5. 결과 확인 및 응용 과제

### 5.1 테스트 통과 확인
실행 로그에서 아래 메시지가 출력되면 정상적으로 검증된 것입니다.
```text
(i) Test passed!
```

### 5.2 [심화 실습] `hls::gather`의 효과 확인하기
1. **일반 코드와 비교하기:**
   * `hls::gather` 대신 `return A[i] + A[i+s] + A[i+2*s] + A[i+3*s];`로 코드를 수정하여 다시 합성해 보세요.
   * `II`가 `1`에서 어떻게 변하는지, 메모리 포트 충돌 경고가 어떻게 출력되는지 확인해 보세요.
2. **짝수 보폭(Stride) 테스트해 보기:**
   * 테스트벤치의 `tests[]` 배열에 `{0, 2}`를 추가해 C 시뮬레이션과 Co-Simulation을 실행했을 때 어떤 현상이 발생하는지 관찰해 보세요.