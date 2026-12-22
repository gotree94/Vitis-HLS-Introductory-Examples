# Vitis HLS 튜토리얼: 배열 분할(Array Partitioning) - Block & Cyclic

이 튜토리얼에서는 AMD Vitis™ HLS의 `array_partition_block_cyclic` 예제를 사용하여 **행렬 곱셈(Matrix Multiplication)** 연산을 가속화하는 과정에서 **Block** 및 **Cyclic** 배열 분할(Array Partitioning) 기법이 어떻게 동작하고 왜 필요한지 단계별로 학습합니다.

---

## 1. 학습 목표 및 핵심 개념

FPGA 내부의 메모리(BRAM)는 기본적으로 **최대 2개의 포트(Dual-Port)**만 가지고 있어, 한 클럭 사이클에 최대 2개의 데이터만 동시에 읽거나 쓸 수 있습니다. 행렬 곱셈처럼 한 번에 여러 데이터에 접근해야 하는 연산에서는 이 메모리 대역폭이 성능의 **병목(Bottleneck)**이 됩니다.

**Array Partitioning(배열 분할)**은 하나의 큰 배열을 여러 개의 작은 메모리 뱅크(BRAM 또는 레지스터)로 쪼개어 **동시 접근 포트 수를 늘리는 최적화 기법**입니다.

*   **`cyclic` (순환 분할):** 배열의 요소를 지정된 `factor` 개수만큼의 메모리 뱅크에 번갈아 가며(Round-robin) 배치합니다.
    *   *예시 (factor = 16):* 인덱스 `0, 16, 32, ...`는 뱅크 0에, `1, 17, 33, ...`는 뱅크 1에 저장됩니다.
    *   *장점:* **행(Row) 방향**이나 일정 간격의 연속적인 데이터에 병렬로 접근할 때 유리합니다.
*   **`block` (블록 분할):** 배열을 지정된 `factor` 개수의 연속된 블록(덩어리)으로 나누어 각 뱅크에 저장합니다.
    *   *예시 (크기 256, factor = 16):* 인덱스 `0~15`는 뱅크 0에, `16~31`은 뱅크 1에 저장됩니다.
    *   *장점:* **열(Column) 방향**처럼 큰 보폭(Stride)으로 떨어진 데이터에 병렬로 접근할 때 유리합니다.

---

## 2. 예제 파일 구성

이 튜토리얼에 포함된 주요 파일은 다음과 같습니다.

| 파일명 | 설명 |
| :--- | :--- |
| `matmul_partition.h` | 행렬 최대 크기(`MAX_DIM = 16`) 정의 및 최상위 함수 선언 |
| `matmul_partition.cpp` | 행렬 곱셈 커널 코드 (`ARRAY_PARTITION` Pragma 적용) |
| `matmul_partition_test.cpp` | C 시뮬레이션 및 결과 검증을 위한 테스트벤치 |
| `hls_config.cfg` | Vitis HLS 프로젝트 설정 파일 (타겟 칩, 클럭, 파일 경로 등) |
| `run_hls.tcl` / `run.py` / `run_vitis_commandline.sh` | 다양한 방식으로 HLS를 실행하기 위한 자동화 스크립트 |

---

## 3. 소스 코드 상세 분석 (`matmul_partition.cpp`)

### 3.1 인터페이스 설정 (`m_axi`)
```cpp
#pragma HLS INTERFACE m_axi port = in1 depth = 256
#pragma HLS INTERFACE m_axi port = in2 depth = 256
#pragma HLS INTERFACE m_axi port = out_r depth = 256
```
외부 메모리(DDR 등)와 데이터를 주고받기 위해 AXI Master(`m_axi`) 인터페이스를 사용합니다. `depth = 256`은 16x16 행렬의 전체 요소 수($16 \times 16 = 256$)를 의미합니다.

### 3.2 핵심 최적화: `ARRAY_PARTITION`
```cpp
int A[MAX_DIM * MAX_DIM]; // 크기: 256 (1차원 배열)
int B[MAX_DIM * MAX_DIM]; // 크기: 256 (1차원 배열)
int C[MAX_DIM * MAX_DIM]; // 크기: 256 (1차원 배열)

// 행렬 A: 행(Row) 단위 병렬 접근을 위해 Cyclic 분할 적용
#pragma HLS ARRAY_PARTITION variable = A dim = 1 cyclic factor = 16

// 행렬 B: 열(Column) 단위 병렬 접근을 위해 Block 분할 적용
#pragma HLS ARRAY_PARTITION variable = B dim = 1 block factor = 16
```

**왜 A는 `cyclic`이고, B는 `block`일까요?**

아래의 핵심 연산 루프(`lreorder3`)를 보면 정답을 알 수 있습니다.
```cpp
lreorder2:
    for (int j = 0; j < dim; j++) {
        int result = 0;
    lreorder3:
        for (int k = 0; k < MAX_DIM; k++) {
            result += A[i * MAX_DIM + k] * B[k * MAX_DIM + j];
        }
        C[i * MAX_DIM + j] = result;
    }
```
Vitis HLS가 `lreorder2` 루프를 파이프라이닝하면, 안쪽의 `lreorder3` 루프(`k = 0 ~ 15`)는 **완전히 언롤(Unroll)**되어 16번의 곱셈이 **단 한 클럭 사이클에 병렬로 실행**되려고 합니다.

1.  **행렬 `A`의 접근 패턴 (`A[i * 16 + k]`):**
    *   `i = 0`일 때 `k`가 `0~15`로 변하면 인덱스 `0, 1, 2, ..., 15`에 동시에 접근합니다.
    *   **Cyclic(factor=16)**으로 분할하면 인덱스 `0`은 뱅크 0, `1`은 뱅크 1, ..., `15`는 뱅크 15에 각각 흩어져 있어 **충돌 없이 16개 데이터를 한 번에** 읽을 수 있습니다.
2.  **행렬 `B`의 접근 패턴 (`B[k * 16 + j]`):**
    *   `j = 0`일 때 `k`가 `0~15`로 변하면 인덱스 `0, 16, 32, ..., 240`에 동시에 접근합니다.
    *   **Block(factor=16)**으로 분할하면 인덱스 `0~15`는 뱅크 0, `16~31`은 뱅크 1, ..., `240~255`는 뱅크 15에 저장되어 있으므로, 역시 **충돌 없이 16개 데이터를 한 번에** 읽을 수 있습니다.

> **참고:** 만약 A와 B의 분할 방식을 반대로 적용하거나 적용하지 않으면, 같은 메모리 뱅크에 동시에 접근하는 **메모리 포트 충돌(Port Conflict)**이 발생하여 성능(II, Initiation Interval)이 크게 저하됩니다.

### 3.3 버스트 읽기/쓰기 (`readA`, `readB`, `writeC`)
```cpp
readA:
    for (int itr = 0, i = 0, j = 0; itr < dim * dim; itr++, j++) {
#pragma HLS LOOP_TRIPCOUNT min = c_dim* c_dim max = c_dim * c_dim
        if (j == dim) {
            j = 0;
            i++;
        }
        A[i * MAX_DIM + j] = in1[itr];
    }
```
외부 메모리(`in1`)에서 로컬 배열(`A`)로 데이터를 한 번에 연속적으로 읽어오는(Burst Read) 루프입니다. `LOOP_TRIPCOUNT` Pragma는 합성 리포트에서 지연 시간(Latency)을 정확히 추정할 수 있도록 반복 횟수를 알려주는 역할을 합니다.

---

## 4. 실습 따라하기 (3가지 실행 방법)

환경에 맞게 아래 3가지 방법 중 하나를 선택하여 C 시뮬레이션(C Simulation), C 합성(C Synthesis), 공동 시뮬레이션(Co-Simulation)을 실행할 수 있습니다.

### 방법 1: Python 스크립트 사용 (Vitis Unified IDE 권장)
터미널에서 아래 명령어를 실행합니다.
```bash
vitis -s run.py
```
*   실행이 완료되면 `work_array_partition_block_cyclic` 폴더가 생성됩니다.
*   Vitis Unified IDE를 열고 해당 폴더를 워크스페이스(Workspace)로 지정하면 합성 리포트와 파형(Waveform)을 GUI로 확인할 수 있습니다.

### 방법 2: Tcl 스크립트 사용
터미널에서 아래 명령어를 실행합니다.
```bash
vitis-run --mode hls --tcl run_hls.tcl
```
*   `run_hls.tcl` 내의 `set hls_exec 2` 설정에 따라 **C 시뮬레이션 → C 합성 → Co-Simulation** 순서로 진행됩니다.
*   IP 패키징(`export_design`)까지 실행하려면 `hls_exec` 값을 `3`으로 변경하세요.

### 방법 3: 명령줄 쉘 스크립트 사용 (`v++` 및 `vitis-run`)
1.  **C 시뮬레이션만 실행:**
    ```bash
    ./run_vitis_commandline.sh 1
    ```
2.  **C 합성 및 Co-Simulation 실행:**
    ```bash
    ./run_vitis_commandline.sh 2
    ```

---

## 5. 결과 확인 및 응용 과제

### 5.1 테스트 통과 확인
C 시뮬레이션 및 Co-Simulation 실행 로그의 마지막 부분에서 다음과 같은 메시지가 출력되면 정상적으로 동작한 것입니다.
```text
TEST PASSED
```

### 5.2 [심화 실습] 성능 비교해 보기
교육 효과를 높이기 위해 `matmul_partition.cpp` 코드를 수정하며 합성 리포트(Latency 및 II)의 변화를 직접 비교해 보세요.

1.  **분할 제거 실험:**
    *   `#pragma HLS ARRAY_PARTITION` 두 줄을 주석(`//`) 처리하고 다시 합성해 보세요.
    *   `lreorder2` 루프의 **II(Initiation Interval)** 값이 `1`에서 얼마나 늘어나는지, 전체 Latency가 몇 배나 느려지는지 확인해 보세요.
2.  **분할 방식 바꿔보기:**
    *   `A`를 `block`으로, `B`를 `cyclic`으로 서로 바꾸어 합성해 보고, 메모리 뱅크 충돌 경고가 어떻게 발생하는지 리포트를 확인해 보세요.
3.  **`factor` 값 조절하기:**
    *   `factor = 16` 대신 `factor = 4` 또는 `factor = 8`로 줄여보며, **리소스 사용량(BRAM/FF/LUT)**과 **연산 속도(Latency)** 사이의 트레이드오프(Trade-off)를 관찰해 보세요.