<table width="100%">
 <tr width="100%">
    <td align="center"><img src="https://raw.githubusercontent.com/Xilinx/Image-Collateral/main/xilinx-logo.png" width="30%"/><h1>AMD Vitis™ HLS 입문 예제</h1>
    </td>
 </tr>
</table>

## C/C++ 합성 가능 예제

각 예제는 C/C++ 소스 코드, 테스트벤치, README, 그리고 Tcl/Python 스크립트 및/또는 설정 파일로 구성되어 있습니다.
예제는 디렉토리 이름으로 구분된 카테고리별로 정리되어 있습니다:
|카테고리|설명|주요 예제|
|-|-|-|
| DSP| Vitis HLS에서 DSP Intrinsic 라이브러리와 Vivado LogiCore FFT, LDPC 및 FIR 사용법을 보여줍니다.|[DSP_Intrinsic_Library](DSP/DSP_Intrinsic_Library)<br>[fft](DSP/fft)<br>[ldpc](DSP/ldpc)<br>[fir/decimator](DSP/fir/decimator)|
| Array| 메모리 배열을 분할(partition)하는 방법을 보여줍니다.|[array_partition_complete](Array/array_partition_complete)<br>[array_partition_block_cyclic](Array/array_partition_block_cyclic)<br>[array_partition_lib_simple](Array/array_partition_lib_simple)|
| Interface| 인터페이스 프로토콜을 위한 일반적인 예제입니다.|[using_axi_master](Interface/Memory/using_axi_master)<br> [using_axi_lite_with_user_defined_offset](Interface/Register/using_axi_lite_with_user_defined_offset)<br> [using_axi_stream_with_side_channel_data](Interface/Streaming/using_axi_stream_with_side_channel_data)<br> [unaligned_burst_rgb](Interface/Memory/manual_burst/unaligned_burst_rgb)|
| Modeling| 루프, 임의 정밀도 타입(arbitrary precision types) 및 벡터에 대한 필수 요소와 HLS Pragma의 조건부 제어 방법입니다.|[variable_bound_loops](Modeling/variable_bound_loops)<br> [using_arbitrary_precision_arith](Modeling/using_arbitrary_precision_arith)<br> [using_vectors](Modeling/using_vectors)<br> [using_array_stencil_1d](Modeling/using_array_stencil_1d)<br> [conditional_control_of_pragmas](Modeling/conditional_control_of_pragmas)|
| Pipelining| HLS의 가장 기본적인 개념 중 하나인 파이프라이닝을 설명합니다.|[hier_func](Pipelining/Functions/hier_func)<br> [pipelined_loop](Pipelining/Loops/pipelined_loop)|
| Task_Level_Parallelism| ```hls::task```를 사용한 데이터플로우(Dataflow) 및 프리러닝(free running) 스트림입니다. 테스트벤치에서 자동 재시작(Autorestart)을 지원합니다.|[using_stream_of_blocks](Task_level_Parallelism/Control_driven/Channels/using_stream_of_blocks)<br> [autorestart](Task_level_Parallelism/Control_driven/Channels/autorestart)<br> [unique_task_regions](Task_level_Parallelism/Data_driven/unique_task_regions)<br>[using_directio_hs_in_tasks](Task_level_Parallelism/Data_driven/using_directio_hs_in_tasks)|
| Misc| RTL 블랙박스(blackbox) 플로우와 같은 기타 예제입니다.|[rtl_as_blackbox](Misc/rtl_as_blackbox)|
| Migration| Vitis Unified IDE로의 스크립트 및 명령줄 마이그레이션 플로우를 다루는 예제입니다.|[tcl_scripts](Migration/tcl_scripts)<br> [python_scripts](Migration/python_scripts)<br> [vitis_unified_cli](Migration/vitis_unified_cli)|

## Vitis Unified IDE를 사용하여 예제 스크립트 실행

|스크립트 유형|명령어|비고|
|-|-|-|
|Tcl|```vitis-run --mode hls --tcl run_hls.tcl```|Vitis Unified IDE에서 열려면 Tcl 스크립트 실행 후 `run_hls.tcl`이 포함된 디렉토리를 워크스페이스(workspace)로 엽니다.|
|Python|```vitis -s run.py```|Vitis Unified IDE에서 열려면 Python 스크립트 실행 후 생성된 `w` 디렉토리를 워크스페이스(workspace)로 엽니다.|

기본적으로 Tcl 및 Python 스크립트 모두에서 C 시뮬레이션(C Simulation), C 합성(C Synthesis) 및 공동 시뮬레이션(Co-Simulation)이 실행됩니다. 구현(Implementation) 및 패키징(Packaging)을 실행하려면 각 스크립트를 수정하세요.

## 문서

[Vitis High-Level Synthesis 사용자 가이드 (UG1399)](https://docs.amd.com/r/en-US/ug1399-vitis-hls)

## 추가 리소스

[Vitis High-Level Synthesis - 유용한 리소스](https://adaptivesupport.amd.com/s/question/0D5KZ00000h7Q900AE/vitis-hls-useful-resources?language=en_US)

[FPGA를 위한 병렬 프로그래밍 (Parallel Programming for FPGAs)](https://github.com/Xilinx/pp4fpgas)

<p class="sphinxhide" align="center"><sub>Copyright © 2020–2026 Advanced Micro Devices, Inc</sub></p>

<p class="sphinxhide" align="center"><sup><a href="https://www.amd.com/en/corporate/copyright">이용 약관 (Terms and Conditions)</a></sup></p>