# FPGA UART Sensor Control System

Basys 3 FPGA 보드에서 **UART 명령으로 센서와 시간 기능을 제어하는 통합 시스템**을 Verilog HDL로 구현한 프로젝트입니다. PC 터미널에서 ASCII 명령을 전송하면 FPGA가 DHT11 온·습도 센서, HC-SR04 초음파 거리 센서, Watch, Stopwatch를 제어하고 측정값을 UART 텍스트와 4-digit 7-segment display(FND)로 출력합니다.

## 주요 기능

- 9600 bps UART TX/RX와 송·수신 FIFO
- 대·소문자를 모두 처리하는 ASCII 명령 decoder
- DHT11 온도·습도 측정 및 checksum 검증
- HC-SR04 trigger/echo 기반 거리 측정
- Watch와 Stopwatch의 시간 계수 및 버튼/UART 제어
- 센서값과 시간 데이터를 사람이 읽을 수 있는 ASCII 문장으로 변환
- Watch, Stopwatch, 거리, 온·습도 데이터를 FND에서 선택 표시
- 버튼 입력 debounce 및 시스템 통합 testbench

## 개발 환경

| 구분 | 내용 |
| --- | --- |
| Target board | Digilent Basys 3 |
| FPGA | Xilinx Artix-7 `XC7A35T-1CPG236C` |
| HDL | Verilog HDL |
| Tool | AMD/Xilinx Vivado |
| Input clock | 100 MHz |
| UART | 9600 bps, 8 data bits, no parity, 1 stop bit (8N1) |
| Sensors | DHT11, HC-SR04 |
| User interface | USB-UART, 4-digit FND, buttons, switches, LED |

## System architecture

```mermaid
flowchart LR
    PC[PC Serial Terminal] -->|UART RX| UART[UART RX/TX]
    UART --> RXF[RX FIFO]
    RXF --> DEC[ASCII Decoder]
    DEC --> CU[Top Control Unit]

    CU --> DHT[DHT11 Controller]
    CU --> SR[HC-SR04 Controller]
    CU --> TIME[Watch / Stopwatch]

    DHT --> DATA[Sensor & Time Data]
    SR --> DATA
    TIME --> DATA
    DATA --> FND[FND Controller]
    DATA --> SEND[ASCII Sender]
    SEND --> TXF[TX FIFO]
    TXF --> UART
    UART -->|UART TX| PC
```

수신 데이터는 RX FIFO에 저장된 뒤 ASCII Decoder에서 알파벳 index로 변환됩니다. Top Control Unit은 최대 9자의 명령을 ROM에 정의된 명령과 비교하여 센서 시작 신호, 시간 제어 신호, ASCII 전송 종류를 생성합니다. 측정 결과는 FND에 표시되는 동시에 TX FIFO를 통해 PC로 반환됩니다.

## UART commands

명령은 대·소문자를 구분하지 않습니다.

### Data request

| Command | 동작 | UART response 예시 |
| --- | --- | --- |
| `temp` | DHT11 측정 후 온도 전송 | `Temperature: 25'C` |
| `hum` | DHT11 측정 후 습도 전송 | `Humidity: 60%` |
| `dist` | HC-SR04 측정 후 거리 전송 | `Distance: 123cm` |
| `watch` | 현재 Watch 시간 전송 | `Time: 12:34:56.78` |
| `stopwatch` | 현재 Stopwatch 시간 전송 | `Stopwatch: 00:01:23.45` |
| `all` | 두 센서 측정 후 모든 데이터 순차 전송 | 위 5개 형식 순차 출력 |

### Watch / Stopwatch control

| Command | 대응 입력 | 동작 |
| --- | --- | --- |
| `run` | Right | Stopwatch 실행/정지 toggle |
| `pause` | Right | Stopwatch 실행/정지 toggle |
| `mode` | Down | Stopwatch 증가/감소 방향 전환 |
| `clear` | Left | Stopwatch 초기화 |
| `up` | Up | Watch에서 선택한 시간 증가 |
| `down` | Down | Watch에서 선택한 시간 감소 |
| `left` | Left | Watch 조정 단위 이동 |
| `right` | Right | Watch 조정 단위 이동 |

## Board controls

### Display selection

| `SW1:SW0` | FND 표시 |
| --- | --- |
| `00` | Watch |
| `01` | Stopwatch |
| `10` | HC-SR04 거리 |
| `11` | DHT11 온도·습도 |

### Additional switches

| Switch | 기능 |
| --- | --- |
| `SW2` | Watch/Stopwatch에서 `SS.mm`과 `HH:MM` 표시 선택 |
| `SW3` | Watch 시간 조정 모드 |
| `SW4` | Watch 초 조정 상태에서 초와 10 ms 초기화 |

### Buttons

| Button | Watch 조정 | Stopwatch |
| --- | --- | --- |
| Up | 선택한 단위 증가 | 사용 안 함 |
| Down | 선택한 단위 감소 | 증가/감소 방향 전환 |
| Left | 조정 단위 이동 | 초기화 |
| Right | 조정 단위 이동 | 실행/정지 |
| Center | 시스템 reset | 시스템 reset |

## UART response pipeline

```text
PC command
  → UART RX
  → RX FIFO (depth 4)
  → ASCII Decoder
  → Command Register / ROM
  → Sensor or Time Control
  → ASCII Sender
  → TX FIFO (depth 256)
  → UART TX
  → PC terminal
```

ASCII Sender는 binary 측정값을 10진수 digit으로 나누고, 각 digit과 고정 문자열을 ASCII code로 조합합니다. `all` 명령은 Temperature, Humidity, Distance, Time, Stopwatch 결과를 연속해서 전송합니다.

## Repository structure

```text
.
├─ README.md
├─ project2_uart_sensor.xpr
└─ project2_uart_sensor.srcs/
   ├─ constrs_1/                 # Basys 3 pin constraints
   ├─ sim_1/                     # Module-level testbenches
   └─ sources_1/imports/sources_1/
      ├─ TOP.v                   # Integrated top module and top control unit
      ├─ uart.v                  # UART TX/RX and baud tick generator
      ├─ uart_fifo.v             # UART with RX/TX FIFO
      ├─ fifo.v                  # Parameterized FIFO
      ├─ ascii_decoder.v         # ASCII-to-alphabet decoder
      ├─ ascii_sender.v          # Sensor/time data text formatter
      ├─ TOP_dht11.v             # DHT11 interface and checksum
      ├─ sr04_controller.v       # HC-SR04 distance controller
      ├─ top_stopwatch_watch.v   # Watch/Stopwatch subsystem
      ├─ fnd_controller.v        # FND data selection and scanning
      └─ button_debounce.v       # Button input filtering
```

## Pin connections

| Signal | Basys 3 pin | 용도 |
| --- | --- | --- |
| `clk` | `W5` | 100 MHz clock |
| `rx` | `B18` | USB-UART RX |
| `tx` | `A18` | USB-UART TX |
| `echo` | `J1` (JA1) | HC-SR04 Echo |
| `trig` | `L2` (JA2) | HC-SR04 Trigger |
| `dht11` | `J2` (JA3) | DHT11 single-wire data |
| `rst` | `U18` | Center button reset |

전체 버튼, 스위치, FND pin은 [`Basys-3-Master.xdc`](project2_uart_sensor.srcs/constrs_1/imports/Working/Basys-3-Master.xdc)에 정의되어 있습니다. 센서를 연결하기 전에 각 모듈의 전원 및 I/O 전압 규격이 Basys 3와 호환되는지 확인해야 합니다.

## Simulation

저장소에는 다음 testbench가 포함되어 있습니다.

- `tb_uart_fifo.v`: UART와 FIFO 송·수신 경로
- `tb_decoder.v`: ASCII decoder와 FIFO pop/valid 동작
- `tb_ascii_sender.v`: 센서·시간 데이터의 ASCII 문자열 변환
- `tb_control_unit.v`, `tb_cu.v`: 명령 수집, 비교, 제어 신호 생성
- `tb_dht11.v`: DHT11 시작 sequence와 40-bit 데이터 수신
- `tb_sr04.v`: HC-SR04 trigger/echo 거리 측정

### Vivado에서 실행

1. `project2_uart_sensor.xpr`를 엽니다.
2. Design Source의 top module이 `TOP`인지 확인합니다.
3. Simulation Sources에서 원하는 testbench를 **Set as Top**으로 지정합니다.
4. **Run Simulation → Run Behavioral Simulation**을 실행합니다.
5. FSM state, FIFO flag, UART data, sensor control signal과 결과값을 waveform에서 확인합니다.

## FPGA implementation

1. Basys 3와 센서를 constraint에 맞게 연결합니다.
2. Vivado에서 Synthesis와 Implementation을 실행합니다.
3. Bitstream을 생성하고 Hardware Manager로 FPGA를 program합니다.
4. PC serial terminal을 `9600 baud, 8N1`로 연결합니다.
5. UART command를 전송하고 terminal 응답과 FND 표시를 확인합니다.

## Verification notes

- DHT11 controller는 40-bit 데이터를 수신하고 checksum byte와 계산 결과를 비교해 `valid`를 출력합니다.
- HC-SR04 controller는 약 11 µs의 trigger를 만들고 echo high 구간을 58 µs 단위로 계수해 거리를 계산합니다.
- RX FIFO depth는 4, TX FIFO depth는 256입니다.
- 현재 testbench는 waveform 관찰 중심이므로 자동 pass/fail assertion은 추가 개선 항목입니다.

## Learning points

- UART와 FIFO를 결합한 streaming data path 설계
- ASCII 명령을 FSM과 ROM으로 decoding하는 방법
- 측정값을 사람이 읽을 수 있는 문자열로 변환하는 formatter 설계
- DHT11 single-wire protocol과 HC-SR04 pulse-width 측정 구현
- 여러 독립 기능을 하나의 Top Control Unit과 display로 통합하는 방법
