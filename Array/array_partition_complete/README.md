# Vitis HLS 튜토리얼: 배열 분할(Array Partitioning) - Complete

이 튜토리얼에서는 AMD Vitis™ HLS의 `array_partition_complete` 예제를 사용하여 **2차원 행렬 곱셈(Matrix Multiplication)** 연산에 **Complete(완전) 배열 분할** 기법을 적용하는 방법과 그 원리를 단계별로 학습합니다.

## 1. 학습 목표 및 핵심 개념

앞선 `block`/`cyclic` 예제에서는 1차원 배열을 `factor` 개수만큼 쪼개어 사용했습니다. 반면 **`complete` (완전 분할)**는 지정한 차원의 모든 요소를 **완전히 개별적인 메모리(주로 플립플롭/레지스터)로 쪼개는 기법**입니다.

* **`complete` (완전 분할):** 
  * 지정된 차원(`dim`)의 모든 원소에 **동시에** 접근할 수 있도록 만듭니다.
  * *1차원 배열 (`dim = 1`):* 배열의 모든 원소가 각각 독립된 레지스터가 됩니다.
  * *2차원 배열 (`dim = 2`):* 각 열(Column)이 개별적인 메모리 뱅크(또는 레지스터)로 분리되어, 특정 행(`row`)을 지정했을 때 그 행의 모든 열 데이터(`col = 0 ~ 15`)를 한 번에 읽거나 쓸 수 있습니다.
* **장점:** 메모리 포트 충돌(Port Conflict)을 완벽하게 제거하여 루프 언롤링(Unrolling)과 파이프라이닝(Pipelining) 성능을 극대화할 수 있습니다.
* **주의점:** 분할 크기가 너무 크면 BRAM 대신 막대한 양의 레지스터(FF)와 멀티플렉서(LUT)가 소모되므로, 작은 배열이나 특정 차원에만 선택적으로 적용해야 합니다.

## 2. 예제 파일 구성

이 튜토리얼에 포함된 주요 파일은 다음과 같습니다.

| 파일명 | 설명 |
| :--- | :--- |
| `matmul_partition.h` | 행렬 최대 크기(`MAX_SIZE = 16`) 정의 및 최상위 함수 선언 |
| `matmul_partition.cpp` | 2차원 배열 기반 행렬 곱셈 커널 (`complete` 분할 Pragma 적용) |
| `matmul_partition_test.cpp` | C 시뮬레이션 및 결과 검증을 위한 테스트벤치 |
| `hls_config.cfg` | Vitis HLS 프로젝트 설정 파일 (타겟 칩, 클럭, 파일 경로 등) |
| `run_hls.tcl` / `run.py` / `run_vitis_commandline.sh` | 다양한 방식으로 HLS를 실행하기 위한 자동화 스크립트 |

## 3. 소스 코드 상세 분석 (`matmul_partition.cpp`)

### 3.1 인터페이스 설정 (`m_axi`)

```cpp
#pragma HLS INTERFACE m_axi port = in1 depth = 256
#pragma HLS INTERFACE m_axi port = in2 depth = 256
#pragma HLS INTERFACE m_axi port = out_r depth = 256
```

외부 메모리와 데이터를 주고받기 위해 AXI Master(`m_axi`) 인터페이스를 사용합니다. `depth = 256`은 16x16 행렬의 전체 요소 수($16 \times 16 = 256$)를 의미합니다.

### 3.2 핵심 최적화: 2차원 및 1차원 `complete` 분할

```cpp
// 로컬 버퍼 선언 (2차원 및 1차원 배열)
int A[MAX_SIZE][MAX_SIZE];
int B[MAX_SIZE][MAX_SIZE];
int C[MAX_SIZE][MAX_SIZE];
int temp_sum[MAX_SIZE];

// B, C 배열의 2번째 차원(열)과 temp_sum의 1번째 차원을 완전 분할
#pragma HLS ARRAY_PARTITION variable = B dim = 2 complete
#pragma HLS ARRAY_PARTITION variable = C dim = 2 complete
#pragma HLS ARRAY_PARTITION variable = temp_sum dim = 1 complete
```

**왜 `B`, `C`, `temp_sum`에만 `complete` 분할을 적용하고 `A`는 분할하지 않았을까요?**

핵심 연산 루프(`arraypart3`)의 데이터 접근 패턴을 살펴보면 명확해집니다.

```cpp
    arraypart1:
        for (int row = 0; row < size; row++) {
        arraypart2:
            for (int col = 0; col < size; col++) {
            arraypart3:
                for (int j = 0; j < MAX_SIZE; j++) {
                    int result = (col == 0) ? 0 : temp_sum[j];
                    result += A[row][col] * B[col][j];
                    temp_sum[j] = result;
                    if (col == size - 1) C[row][j] = result;
                }
            }
        }
```

Vitis HLS가 `arraypart2` 루프를 파이프라이닝하면, 안쪽의 `arraypart3` 루프(`j = 0 ~ 15`)가 **완전히 언롤(Unroll)되어 16개의 연산이 한 클럭 사이클에 동시 실행**됩니다. 이때 각 배열의 접근 패턴은 다음과 같습니다.

1. **행렬 `A[row][col]`:**
   * `arraypart3` 내부에서 `j`가 변하더라도 `row`와 `col`은 고정되어 있습니다.
   * 즉, 한 사이클에 **단 1개의 값만 읽어서 16개의 곱셈기에 공유(Broadcast)**하므로 배열 분할이 전혀 필요 없습니다.
2. **행렬 `B[col][j]` (`dim = 2 complete`):**
   * `j`가 `0 ~ 15`로 변하며 16개의 열(Column)에 동시에 접근합니다.
   * `dim = 2`를 `complete`로 분할했기 때문에 `B[col][0]`, `B[col][1]`, ..., `B[col][15]`가 모두 서로 다른 메모리 뱅크에 존재하여 충돌 없이 한 번에 읽을 수 있습니다.
3. **임시 합 배열 `temp_sum[j]` (`dim = 1 complete`):**
   * 이전 `col` 단계에서 계산된 부분 합 16개를 동시에 읽고 업데이트해야 합니다.
   * 1차원 배열 전체를 `complete`로 분할하여 16개의 개별 레지스터로 만듦으로써 동시 읽기/쓰기가 가능합니다.
4. **결과 행렬 `C[row][j]` (`dim = 2 complete`):**
   * 마지막 단계(`col == size - 1`)에서 16개의 최종 결과값을 동시에 저장해야 하므로 `dim = 2`를 `complete`로 분할했습니다.

### 3.3 버스트 읽기/쓰기 (`read_A`, `read_B`, `writeC`)

```cpp
read_A:
    for (int itr = 0, i = 0, j = 0; itr < size * size; itr++, j++) {
#pragma HLS LOOP_TRIPCOUNT min = c_dim* c_dim max = c_dim * c_dim
        if (j == size) {
            j = 0;
            i++;
        }
        A[i][j] = in1[itr];
    }
```

외부 메모리의 1차원 데이터(`in1`, `in2`)를 2차원 로컬 배열(`A`, `B`)로 버스트(Burst) 읽기 하여 저장하고, 연산이 끝나면 `writeC` 루프를 통해 다시 외부 메모리(`out_r`)로 씁니다.

## 4. 실습 따라하기 (3가지 실행 방법)

환경에 맞게 아래 3가지 방법 중 하나를 선택하여 C 시뮬레이션(C Simulation), C 합성(C Synthesis), 공동 시뮬레이션(Co-Simulation)을 실행해 보세요.

### 방법 1: Python 스크립트 사용 (Vitis Unified IDE 권장)

```bash
vitis -s run.py
```

* 실행이 완료되면 `work_array_partition_complete` 워크스페이스 폴더가 생성됩니다.
* *참고:* 이 예제의 `run.py`는 `flow_target = 'vitis'`, `clock = '4'` (250MHz), `package.output.format = 'xo'`로 설정되어 있습니다.

### 방법 2: Tcl 스크립트 사용

```bash
vitis-run --mode hls --tcl run_hls.tcl
```

* `run_hls.tcl` 내의 `set hls_exec 2` 설정에 따라 **C 시뮬레이션 → C 합성 → Co-Simulation** 순서로 진행됩니다.
* 타겟은 `flow_target vivado`, 클럭은 `10ns` (100MHz)로 설정되어 있습니다.

### 방법 3: 명령줄 쉘 스크립트 사용 (`v++` 및 `vitis-run`)

1. **C 시뮬레이션만 실행:**
   ```bash
   ./run_vitis_commandline.sh 1
   ```
2. **C 합성 및 Co-Simulation 실행:**
   ```bash
   ./run_vitis_commandline.sh 2
   ```

## 5. 결과 확인 및 응용 과제

### 5.1 테스트 통과 확인

C 시뮬레이션 및 Co-Simulation 실행 로그에서 다음 메시지가 출력되면 정상적으로 검증된 것입니다.

```text
TEST PASSED
```

### 5.2 [심화 실습] `dim` 옵션 및 `block`/`cyclic`과의 비교

1. **잘못된 차원 분할 실험:**
   * `B`의 Pragma에서 `dim = 2`를 `dim = 1`로 변경하고 다시 합성해 보세요.
   * 행(Row)이 아니라 열(Column)에 동시 접근해야 하는 상황에서 `dim = 1`을 분할했을 때 발생하는 성능 저하(II 증가)를 리포트에서 확인해 보세요.
2. **BRAM vs FF(레지스터) 리소스 비교:**
   * `array_partition_complete`의 합성 리포트와 이전 `array_partition_block_cyclic` 예제의 리포트를 나란히 열어 `BRAM_18K`, `DSP`, `FF`, `LUT` 사용량과 전체 `Latency`를 비교해 보세요.
3. **1차원 vs 2차원 코딩 스타일 비교:**
   * 알고리즘을 구현할 때 `A[i * MAX_DIM + k]` 같은 1차원 인덱싱(`block`/`cyclic`)과 `B[col][j]` 같은 2차원 인덱싱(`complete`) 중 어떤 방식이 코드 가독성과 하드웨어 매핑에 더 유리한지 정리해 보세요.