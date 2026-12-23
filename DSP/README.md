# Vitis HLS DSP Introductory Examples 분석 가이드

대상 경로: `C:\Users\user\Downloads\Vitis-HLS-Introductory-Examples-master\Vitis-HLS-Introductory-Examples-master\DSP`

## 1. 개요

`DSP` 디렉터리는 Vitis HLS에서 DSP 관련 IP/구현 패턴을 보여주는 예제 모음이다. 크게 아래 5개 축으로 구성된다.

- **FIR 필터 구현/인스턴스화**: LogiCORE FIR Compiler 사용 예제(decimator)와 DSP Intrinsic 기반 FIR 구현(systolic/transposed/complex)
- **FFT 인스턴스화**: Vivado LogiCORE FFT를 HLS에서 호출하는 예제(고정소수점/부동소수점, array/stream, SSR, Versal hardblock)
- **LDPC 디코더 인스턴스화**: Versal LDPC hardblock을 HLS AXI-Stream 인터페이스로 연결하는 예제
- **DSP Intrinsic Library 활용**: `hls_dsp_builtins.h`를 사용해 DSP58 매핑 FIR 구조를 직접 기술
- **RTL Blackbox + Double Pump**: RTL 블랙박스를 HLS에서 호출하고 2x 클럭 도메인을 사용하는 예제

> 참고: 상위 `README.md`는 DSP 카테고리를 `DSP_Intrinsic_Library`, `fft`, `ldpc`, `fir/decimator`로 요약한다.

## 2. 디렉터리 구조

```text
DSP/
├─ double_pump_using_blackbox/      # RTL blackbox + 2x clock(더블 펌프) MAC 예제
├─ DSP_Intrinsic_Library/           # DSP Intrinsic 기반 FIR 3종
│  ├─ systolic_fir/
│  ├─ systolic_fir_using_complex/
│  └─ transposed_fir/
├─ fft/                             # LogiCORE FFT 예제 모음
│  ├─ LogiCORE-fabric-fft/
│  │  ├─ interface_array/
│  │  ├─ interface_array_float_ssr2/
│  │  ├─ interface_stream/
│  │  ├─ interface_stream_float_ssr2/
│  │  └─ logicore_fft_float_ssr/
│  ├─ LogiCORE-versal-hardblock-fft/
│  │  ├─ versal_rf_fft_base/
│  │  └─ versal_rf_fft_forward_inverse/
│  └─ readme.md
├─ fir/
│  └─ decimator/                    # LogiCORE FIR Compiler 기반 decimation FIR
└─ ldpc/
   ├─ LogiCORE-versal-ldpc-hardblock/
   │  ├─ ldpc_5g/
   │  └─ ldpc_words/
   └─ readme.md
```

## 3. 공통 실행 방법 (대부분 예제)

예제별로 `run.py`(Python) 또는 `run_hls.tcl`(Tcl) 또는 `run_vitis_commandline.sh`(CLI)가 제공된다.

### A. Python 스크립트
```bash
vitis -s run.py
```
- 실행 후 생성된 워크스페이스(`work_*` 또는 예제 지정 이름)를 열어 GUI에서 확인 가능.
- 예: `vitis -w work_<testcase>`

### B. Tcl 스크립트
```bash
vitis-run --mode hls --tcl run_hls.tcl
```

### C. v++/명령행 래퍼 (일부 FIR Intrinsic 예제)
```bash
./run_vitis_commandline.sh help
./run_vitis_commandline.sh csim
./run_vitis_commandline.sh csim csynth cosim
```

일반적으로 스크립트는 C Simulation, C Synthesis, Co-Simulation까지 수행하도록 구성되어 있다(예제별로 implementation/export 포함 여부 다름).

## 4. 예제별 상세

### 4.1 `fir/decimator` (LogiCORE FIR Compiler, Decimator)

- **목적**: AMD/Xilinx LogiCORE FIR Compiler를 HLS에서 사용해 decimation FIR 구현.
- **핵심 파일**:
  - `fir_top.h`: FIR 파라미터(길이/폭/계수 수/채널/입출력 길이)와 `config_t` 정의
  - `fir_top.cpp`: top 함수
  - `fir_tb.cpp`: 테스트벤치
  - `run.py`, `run_hls.tcl`, `README`
- **핵심 포인트** (`fir_top.h` 기준):
  - `#include "hls_fir.h"` 사용
  - `FIR_LENGTH=20`, `OUTPUT_LENGTH=10` (2:1 decimation 구조)
  - `ap_fixed` 기반 입출력/계수 타입
  - `fir_top(s_data_t in[INPUT_LENGTH], m_data_t out[OUTPUT_LENGTH], config_t* config)`
- **무엇을 배우나**: HLS에서 FIR IP 파라미터화, fixed-point 타입 지정, decimator 입출력 길이 관계.
- **실행**:
  ```bash
  cd DSP/fir/decimator
  vitis -s run.py
  # 또는
  vitis-run --mode hls --tcl run_hls.tcl
  ```

### 4.2 `DSP_Intrinsic_Library/*` (DSP58 Intrinsic 기반 FIR)

공통 특징:
- `#include <hls_dsp_builtins.h>` 및 `hls::dsp58` 네임스페이스 사용
- DSP58 프리미티브를 직접 제어하는 스타일의 FIR 예제
- 각 예제에 `README`, `run.py`, `run_hls.tcl`, `run_vitis_commandline.sh`, `hls_config-for-commandline-use.cfg` 포함

#### (1) `systolic_fir`
- **목적**: Systolic FIR 필터를 DSP Intrinsic으로 구현.
- **핵심 파일**: `systolic_fir.cpp/.h`, `systolic_fir_test.cpp`
- **인터페이스** (`systolic_fir.h`): `void systolic_fir(long a[TAPS], long b[N], long c, long hw[N]);` (`TAPS=4`, `N=10`)
- **학습 포인트**: systolic 구조를 HLS C++로 표현하고 DSP intrinsic에 매핑.

#### (2) `transposed_fir`
- **목적**: Transposed FIR 필터를 DSP Intrinsic으로 구현.
- **핵심 파일**: `transposed_fir.cpp/.h`, `transposed_fir_test.cpp`
- **학습 포인트**: 동일 FIR 기능을 transposed 구조로 구현했을 때의 코드/합성 차이 비교.

#### (3) `systolic_fir_using_complex`
- **목적**: `std::complex<>` 데이터 타입을 사용하는 Systolic FIR.
- **핵심 파일**: `systolic_fir.cpp/.h`, `systolic_fir_test.cpp`
- **학습 포인트**: 복소수 데이터 경로를 DSP intrinsic 기반 FIR에 적용하는 방법.

#### 실행 예시 (각 서브디렉터리에서)
```bash
vitis -s run.py
# 또는
vitis-run --mode hls --tcl run_hls.tcl
# 또는
./run_vitis_commandline.sh csim csynth cosim
```

### 4.3 `fft/` (LogiCORE FFT 인스턴스화)

`fft/readme.md` 기준 핵심 요약:
- Vivado LogiCORE FFT를 Vitis HLS에서 인스턴스화하는 예제 모음.
- v2025.2 코드 구조는 data mover 프로세스 없이 FFT 호출 단일 프로세스로 단순화.
- 인터페이스는 `array` 또는 `hls::stream<>` 지원.
- 테스트는 Vitis v2026.2 기준.

#### (1) Fabric-based FFT (`fft/LogiCORE-fabric-fft`)

| 예제 | 인터페이스 | FFT 길이 | 데이터 타입 | SSR |
|---|---|---:|---|---:|
| `interface_array` | array | 1024 | 16-bit fixed | 1 |
| `interface_stream` | stream | 1024 | 16-bit fixed | 1 |
| `interface_array_float_ssr2` | array | 1024 | 32-bit float | 2 |
| `interface_stream_float_ssr2` | stream | 1024 | 32-bit float | 2 |
| `logicore_fft_float_ssr` | array/stream | 1024 | 32-bit float | 2 |

- **공통 파일 패턴**: `fft_top.cpp/.h`, `fft_tb.cpp`, `run.py`, `run_hls.tcl`, `README`, `data/`(또는 `data-ssr*`)
- **성능/리소스 관찰점 (readme 기준)**:
  - SSR=1(정수 16-bit) top II ≈ 1025 cycles, SSR=2(float) ≈ 512~518 cycles (1024-point 기준)
  - float+SSR2는 자원 사용 증가(특히 DSP/BRAM/SRL), 대신 처리량 약 2배
  - array vs stream 인터페이스 간 자원 차이는 작음
  - 2ns(500MHz) 제약 기준, 예시 구현에서 타이밍 만족
- **logicore_fft_float_ssr 특이점**:
  - `generate_fft_data.py`, `plot_fft_data.py`, `data/`, `plots/` 포함
  - 입력/출력/스펙트럼 분석용 데이터 생성·시각화 흐름까지 포함된 확장 예제

#### (2) Versal Hardblock FFT (`fft/LogiCORE-versal-hardblock-fft`)

| 예제 | 구성 | FFT 길이 | 데이터 타입 | 특징 |
|---|---|---:|---|---|
| `versal_rf_fft_base` | 기본 hardblock | 2048 | complex float | Forward FFT, AXI-Stream |
| `versal_rf_fft_forward_inverse` | FWD/INV 지원 | 2048 | complex float | FFT 방향 설정 가능, AXI-Stream |

- `versal_rf_fft_base` 성능 예시(readme): Avg Latency 5261 cycles, Frame Interval 2050, Throughput 0.623 frames/interval, pipeline 최대 3프레임 동시 처리.
- `versal_rf_fft_forward_inverse`는 `data/input_n32.txt` 포함.

#### FFT 실행
```bash
cd DSP/fft/LogiCORE-fabric-fft/interface_array   # 예시
vitis --source run.py
# 또는
vitis-run --mode hls --tcl run_hls.tcl
```

### 4.4 `ldpc/LogiCORE-versal-ldpc-hardblock` (Versal LDPC Hardblock)

`ldpc/readme.md` 기준:
- Versal Premium Gen2 / Versal RF의 LDPC hardblock을 HLS에서 인스턴스화.
- AXI4-Stream 인터페이스(`ctrl`, `din`, `dout`, `status`) 사용.
- Vitis 2026.2 테스트, beta device enable 필요.

#### 예제 비교

| 예제 | 용도 | 특징 |
|---|---|---|
| `ldpc_5g` | 5G NR 통신 | 5G 표준 설정(`STD_5G`), geometry(control packet)로 코드 선택 |
| `ldpc_words` | 워드 단위 처리 | word-level 데이터 처리, 가변 프레임 크기 관점 예제 |

- **핵심 파일**: `ldpc_top.cpp/.h`, `ldpc_tb.cpp`, `hls_versal_ldpc_tb.h`, `run.py`, `run_hls.tcl`
- **핵심 설정 (`ldpc_5g/ldpc_top.h`)**:
  - `#include "hls_versal_ldpc.h"`, `hls::versal_ldpc` 사용
  - `struct config : params_t { static const unsigned Standard = STD_5G; };`
  - top: `ldpc_top(ctrl_s, din_s, dout_s, status_s)`
- **성능 예시 (readme)**:
  - 두 예제 모두 CSim/CoSim PASS
  - Avg Latency ~5200 cycles, Frame Interval 2050 cycles
  - 최대 3프레임 동시 처리(파이프라인 중첩)

#### 실행
```bash
cd DSP/ldpc/LogiCORE-versal-ldpc-hardblock/ldpc_5g
vitis -s run.py
# 또는
vitis-run --mode hls --tcl run_hls.tcl
```

### 4.5 `double_pump_using_blackbox` (RTL Blackbox + 2x Clock)

- **목적**: 2x 클럭에서 동작하는 int8 4-lane MAC RTL 블랙박스를 HLS에서 호출.
- **구조**:
  - `bb/dp_mac4.v`: RTL blackbox (base clock + 2x clock)
  - `bb/dp_mac4.cpp`: C 모델(C simulation용, RTL과 bit-exact)
  - `bb/dp_mac4.json`: blackbox 등록(포트, latency=5, 2x clock domain)
  - `src/dp_top.cpp/.h`: HLS top (`ap_memory` 입력, II=1 루프, tag 검사)
  - `tb/dp_tb.cpp`: 10회 랜덤/코너 케이스 테스트 + tag mismatch 검사
- **인터페이스/동작 포인트** (`dp_top.h`):
  - 입력: `x_mem[NW], w_mem[NW]` (`NW=256`, 각 word에 8개 int8 패킹)
  - 출력: lane별 누적 결과 4개 + mismatch count + first mismatch index
  - blackbox 함수: `extern ap_uint<136> dp_mac4(ap_uint<136> In);`
  - 태그(tag)를 함께 전달/반환해 정합성 확인
- **타이밍/하드웨어 노트 (README 기준)**:
  - base clock 4ns, 2x clock 2ns, latency 5 base-clock cycles
  - 2x 클럭은 MMCM에서 base의 정확히 2배로 생성, 핀 `ap_clk_mult1_div2` 연결
  - 멀티사이클 제약 필요(README의 경로별 제약 참조)
- **검증 상태 (README 기준, Vitis 2026.2)**: CSim 0 errors, C synthesis 성공, C/RTL co-sim PASS.

#### 실행
```bash
cd DSP/double_pump_using_blackbox
vitis -s run.py
```

## 5. 추천 학습 순서

1. **`fir/decimator`**  
   - LogiCORE FIR 사용법과 fixed-point/파라미터 구조를 가장 직접적으로 익힐 수 있음.
2. **`DSP_Intrinsic_Library/systolic_fir` → `transposed_fir` → `systolic_fir_using_complex`**  
   - FIR 구조(systolic/transposed)와 복소수 데이터 확장을 단계적으로 비교.
3. **`fft/LogiCORE-fabric-fft/interface_array` / `interface_stream`**  
   - FFT 기본 인스턴스화와 array vs stream 인터페이스 차이 확인.
4. **`fft/LogiCORE-fabric-fft/*_float_ssr2` 및 `logicore_fft_float_ssr`**  
   - SSR(슈퍼샘플레이트)과 float 데이터, 성능/자원 트레이드오프 학습.
5. **`fft/LogiCORE-versal-hardblock-fft/*`**  
   - Versal hardblock FFT 및 forward/inverse 구성 확인.
6. **`ldpc/LogiCORE-versal-ldpc-hardblock/ldpc_5g` → `ldpc_words`**  
   - AXI-Stream 기반 통신용 hardblock IP 연동 패턴 학습.
7. **`double_pump_using_blackbox`**  
   - RTL blackbox, 멀티클럭(2x), C-model/RTL co-sim 정합성까지 포함된 고급 주제.

## 6. 예제 실행 전 체크 포인트

- **Vitis 버전 확인**: FFT/LDPC readme는 v2026.2 기준 테스트 명시. blackbox 예제도 2026.2 기준.
- **디바이스/파트 의존성**: 일부 예제(특히 Versal hardblock FFT/LDPC)는 대상 디바이스/베타 디바이스 설정(`enable_beta_device *`)에 의존.
- **스크립트별 생성 워크스페이스 이름 확인**: `run.py` 내부 설정에 따라 `work_*` 디렉터리명이 다름.
- **데이터 파일 경로**: FFT/LDPC 일부 예제는 `data/` 또는 입력 txt/dat 파일을 사용하므로 실행 디렉터리를 예제 루트로 맞출 것.
- **리포트 확인 위치**: Co-sim latency/throughput는 GUI 리포트 또는 생성된 `*.rpt`에서 확인(FFT readme에 `lat.rpt` grep 예시 제공).

## 7. 빠른 실습 루틴 (권장)

각 예제에서 아래 순서로 확인하면 이해가 빠르다.

1. `README`/`readme.md` 읽기 (목적, 제약, 성능 포인트 파악)
2. `*_top.h`로 인터페이스/파라미터 확인
3. `*_top.cpp`로 HLS 구조(파이프라인/스트림/핵심 호출) 확인
4. `*_tb.cpp`로 검증 방식과 데이터 포맷 확인
5. `run.py` 또는 `run_hls.tcl`로 `csim -> csynth -> cosim` 실행
6. 합성/코시뮬 리포트에서 latency, II, 자원, 타이밍 확인

## 8. 이 디렉터리에서 특히 배울 수 있는 포인트

- **HLS에서 Xilinx/AMD DSP IP를 "호출"하는 방식** (FIR/FFT/LDPC)
- **array vs stream 인터페이스 선택이 구조/검증에 주는 영향**
- **SSR(슈퍼샘플레이트)로 처리량을 높일 때의 자원 트레이드오프**
- **DSP Intrinsic으로 FIR 마이크로아키텍처를 직접 기술하는 방법**
- **RTL blackbox + C model 병행으로 CSim/CoSim 정합성 유지하는 방법**
- **멀티클럭(2x) 설계 시 HLS/RTL 제약(latency, clocking, multicycle path) 고려사항**

## 9. 참고 파일(우선 읽기)

- 상위 개요: `../README.md`
- FFT 개요/성능: `fft/readme.md`
- LDPC 개요/성능: `ldpc/readme.md`
- double pump 상세: `double_pump_using_blackbox/README.md`
- FIR decimator: `fir/decimator/README`
- DSP Intrinsic FIR: `DSP_Intrinsic_Library/*/README`
