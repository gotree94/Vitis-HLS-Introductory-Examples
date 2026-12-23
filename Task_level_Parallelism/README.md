# Vitis HLS Task_level_Parallelism 예제 분석 가이드

대상 경로: `C:\Users\user\Downloads\Vitis-HLS-Introductory-Examples-master\Task_level_Parallelism`

## 1. 개요

`Task_level_Parallelism`은 Vitis HLS의 태스크 레벨 병렬 처리 패턴을 다루는 예제 모음이다. 크게 두 축으로 나뉜다.

- **Control_driven**: `#pragma HLS dataflow`(또는 dataflow region) 기반 제어 주도 태스크 병렬화. 채널(FIFO/PIPO/stream_of_blocks), bypass 패턴, direct I/O, HLS_TOP_AUTORESTART 예제 포함.
- **Data_driven**: `hls::task` 기반 데이터 주도 태스크 병렬화. 태스크 간 스트림/직접 I/O/AXI 연결, deadlock 디버깅, mixed(control+data) 모델 포함.

상위 `README.md` 분류 기준 핵심 예제: `using_stream_of_blocks`, `autorestart`, `unique_task_regions`, `using_directio_hs_in_tasks`.

## 2. 디렉터리 구조

```text
Task_level_Parallelism/
├─ Control_driven/
│  ├─ Channels/
│  │  ├─ autorestart/
│  │  ├─ merge_split/
│  │  │  ├─ merge_load_balance/
│  │  │  ├─ merge_round_robin/
│  │  │  ├─ split_load_balance/
│  │  │  └─ split_round_robin/
│  │  ├─ simple_fifos/
│  │  ├─ using_fifos/
│  │  └─ using_stream_of_blocks/
│  ├─ directio/
│  │  └─ ap_hs/
│  ├─ HLS_TOP_AUTORESTART/
│  │  ├─ infinite_autorestart_stream/
│  │  └─ using_maxi_buf/
│  └─ Patterns/
│     ├─ input_bypass/
│     ├─ middle_bypass/
│     ├─ output_bypass/
│     └─ using_stream_as_sync/
└─ Data_driven/
   ├─ handling_deadlock/
   ├─ HLS_TOP_TASK/
   ├─ mixed_control_and_data_driven/
   ├─ simple_data_driven/
   ├─ unique_task_regions/
   ├─ using_axilite_with_directio/
   ├─ using_directio_hs_in_tasks/
   ├─ using_directio_none_in_tasks/
   └─ using_maxi_in_tasks/
```

## 3. 공통 실행 방법

대부분 예제는 `run_hls.tcl`을 제공한다. 일부는 `run.py`, `config.cfg`/`hls_config.cfg`도 제공.

### Tcl
```bash
vitis-run --mode hls --tcl run_hls.tcl
```
- `run_hls.tcl` 내 `$hls_exec`/실행 단계(csim/csynth/cosim 등) 활성화 여부를 확인 후 실행.

### Python (제공되는 예제)
```bash
vitis -s run.py
```

## 4. Control_driven 예제

### 4.1 Channels (dataflow 채널 타입/동작)

| 예제 | 핵심 내용 |
|---|---|
| `simple_fifos` | dataflow 기본 채널을 FIFO로 선택하는 기본 예제 (`config_dataflow` 사용) |
| `using_fifos` | 기본 PIPO 대신 FIFO 채널 사용 |
| `using_stream_of_blocks` | `hls::stream_of_blocks`(SOB) 사용. 부분 순차 + 부분 랜덤 접근, 불규칙한 블록 생성/소비 패턴에 유리 |
| `autorestart` | dataflow auto-restart + 기본 PIPO 채널 예제 |
| `merge_split/merge_load_balance` | merge 채널의 load-balance 스케줄링 |
| `merge_split/merge_round_robin` | merge 채널 round-robin 스케줄링 |
| `merge_split/split_load_balance` | split 채널 load-balance 스케줄링 |
| `merge_split/split_round_robin` | split 채널 round-robin 스케줄링 |

**학습 포인트**
- FIFO vs PIPO vs stream_of_blocks 선택 기준.
- SOB는 "스트림처럼 순차 처리 + 블록 내부 랜덤 접근"이 섞인 경우에 적합.
- merge/split 채널의 분기/합류 스케줄링 전략 비교.

### 4.2 directio
- `directio/ap_hs`: Direct I/O 스트림(ap_hs) 사용 C++ 예제.
- 확인 포인트: 직접 I/O 인터페이스가 dataflow/태스크 경계에서 어떻게 연결되는지.

### 4.3 HLS_TOP_AUTORESTART (2026.2+)

| 예제 | 핵심 내용 |
|---|---|
| `infinite_autorestart_stream` | `HLS_TOP_AUTORESTART`를 무한 launch(`launch(-1, ...)`)로 사용. `is_done()/wait_for_done()` 사용 불가. 스트림 출력으로 결과를 계속 소비 |
| `using_maxi_buf` | `hls::m_axi_buf` + `HLS_TOP_AUTORESTART` 조합. 런타임 중 offset 업데이트(`write_offset/read_offset`) 관찰. (csim에서 관찰 의미가 큼, cosim은 느림) |

**주의**
- 두 예제 모두 README 기준 Vitis 2026.2+ 기능 의존.
- `using_maxi_buf`는 관찰(observation) 테스트 성격이며, cosim은 RTL 타이밍과 testbench wall-clock sleep이 직접 대응되지 않음.

### 4.4 Patterns (dataflow 성능/동기화 패턴)

| 예제 | 핵심 내용 |
|---|---|
| `input_bypass` | 입력 인자가 첫 태스크를 bypass할 때 dataflow 성능 저하 문제/해결 |
| `middle_bypass` | 중간 bypass로 feed-forward가 깨질 때 문제/해결 |
| `output_bypass` | 출력 bypass 패턴 문제/해결 |
| `using_stream_as_sync` | 외부 메모리를 공유하는 writer/reader 사이에 stream을 동기화 수단으로 사용(최소 1라인 기록 후 읽기 시작) |

**학습 포인트**
- dataflow는 feed-forward 채널 구조가 중요.
- 직접 채널이 없는 외부 메모리 공유 시, 별도 동기화(stream/token)가 필요.

## 5. Data_driven 예제 (`hls::task`)

| 예제 | 핵심 내용 |
|---|---|
| `simple_data_driven` | data-driven task-level parallelism 기본 예제 |
| `mixed_control_and_data_driven` | control-driven(dataflow) + data-driven(task) 혼합 |
| `handling_deadlock` | data-driven 모델 deadlock 디버깅 방법(스레드 상태/정지 지점 확인) |
| `unique_task_regions` | task region을 포함한 dataflow 함수를 여러 번 호출할 때 인스턴스 유니크화 필요(함수 템플릿 인스턴스) |
| `HLS_TOP_TASK` | `HLS_TOP_TASK` + `ap_hs` 입력 / `ap_ack` 출력, `launch(in,out,c)` 사용 (2026.2+) |
| `using_directio_hs_in_tasks` | `hls::task`에서 Direct I/O scalar(ap_hs 계열) 사용 |
| `using_directio_none_in_tasks` | `hls::task`에서 Direct I/O(ap_none 성격) 사용 예제(Adder) |
| `using_axilite_with_directio` | AXI Lite와 Direct I/O 스트림 조합 |
| `using_maxi_in_tasks` | `hls::task`에서 MAXI 사용 |

**학습 포인트**
- `hls::task`는 "함수 호출"이 아니라 채널에 정적으로 바인딩된 지속 인스턴스로 봐야 함.
- 같은 task region을 재사용/재호출할 때는 인스턴스 충돌을 피하도록 설계(예: 템플릿 인스턴스화).
- deadlock은 주로 스트림 read/write 정합 불일치에서 발생; Vitis HLS 디버거로 스레드 stall 지점 추적.

## 6. 대표 파일 패턴

예제마다 차이는 있지만 보통 아래 구성을 따른다.

- `test.cpp` / `*.cpp`: 합성 대상 커널/태스크 코드
- `test.h` / `*.h`: 타입/상수/인터페이스 선언
- `test_tb.cpp` / `*_tb.cpp`: C 테스트벤치
- `run_hls.tcl`: HLS 실행 스크립트
- `run.py`: Python 실행 스크립트(일부)
- `hls_config.cfg` / `config.cfg`: 설정 파일(일부)
- `README` / `README.md`: 예제 설명
- `description.json`: 메타데이터(일부)

## 7. 추천 학습 순서

1. **`Control_driven/Channels/simple_fifos` → `using_fifos`**: dataflow 채널 기본 감각.
2. **`Control_driven/Channels/using_stream_of_blocks`**: SOB가 필요한 상황 이해.
3. **`Control_driven/Channels/merge_split/*`**: merge/split 스케줄링 차이 비교.
4. **`Control_driven/Patterns/input_bypass,middle_bypass,output_bypass`**: dataflow 성능 함정(bypass) 파악.
5. **`Control_driven/Patterns/using_stream_as_sync`**: 외부 메모리 공유 시 동기화 패턴.
6. **`Data_driven/simple_data_driven`**: `hls::task` 기본.
7. **`Data_driven/mixed_control_and_data_driven`**: control/data-driven 혼합.
8. **`Data_driven/handling_deadlock`**: deadlock 디버깅 실습(중요).
9. **`Data_driven/unique_task_regions`**: task 인스턴스 유니크화 규칙.
10. **`Data_driven/using_directio_*`, `using_axilite_with_directio`, `using_maxi_in_tasks`**: 인터페이스 확장.
11. **`Control_driven/HLS_TOP_AUTORESTART/*`, `Data_driven/HLS_TOP_TASK`**: 2026.2+ 최신 실행 모델 기능 확인.

## 8. 실행 전 체크 포인트

- **Vitis 버전**: `HLS_TOP_TASK`/`HLS_TOP_AUTORESTART`/`m_axi_buf` 예제는 2026.2+ 요구(README 명시).
- **실행 디렉터리**: 각 예제 루트에서 스크립트 실행(상대경로 의존 파일 많음).
- **Tcl 스크립트 단계 확인**: `run_hls.tcl` 안의 csim/csynth/cosim 활성화 여부를 먼저 확인.
- **deadlock 디버깅**: `handling_deadlock`은 의도적으로 멈추는 사례이므로 GUI 디버거 절차(README) 따라 thread 상태를 확인.
- **코시뮬 해석 주의**: `using_maxi_buf`는 csim에서 런타임 동작 관찰 목적, cosim은 자극 재생 특성으로 wall-clock sleep 의미가 없음.

## 9. 빠른 실습 루틴

1. `README`로 의도/제약(버전, cosim 주의) 확인
2. 헤더에서 인터페이스/채널/태스크 선언 확인
3. `*.cpp`에서 dataflow 또는 `hls::task` 연결 구조 확인
4. testbench에서 입력-출력 검증 방식 확인
5. `vitis-run --mode hls --tcl run_hls.tcl` (또는 `vitis -s run.py`) 실행
6. csim/csynth/cosim 리포트와 파형(필요 시)으로 병목/정지 원인 확인

## 10. 이 폴더에서 특히 얻을 수 있는 것

- dataflow 채널 선택(FIFO/PIPO/SOB/merge/split)의 실전 기준
- dataflow 성능을 망치는 bypass 패턴과 수정 방법
- `hls::task` 기반 데이터 주도 설계의 멘탈 모델(지속 인스턴스/채널 바인딩)
- deadlock 원인 추적 방법
- Direct I/O / AXI-Lite / MAXI를 task/dataflow와 연결하는 패턴
- 최신 HLS_TOP_TASK / HLS_TOP_AUTORESTART 실행 모델 맛보기
