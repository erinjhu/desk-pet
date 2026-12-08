Here is a conflict-free pin and timer plan for the **NUCLEO-F401RE** covering every stack of Desk Bot from Project #1 through the full MVP (plus room to expand).

### Complete Desk Bot Pinout & Resource Map

| Stack | Component / Function | STM32 Pin | Nucleo Header | CubeMX Mode / Peripheral | Notes |
| --- | --- | --- | --- | --- | --- |
| **System** | HAL Timebase | *(Internal)* | *(None)* | `TIM10` (or `TIM11`) | Keeps `SysTick` exclusive to FreeRTOS |
| **System** | ST-Link SWD Debug | `PA13`, `PA14` | *(Onboard)* | `SYS` $\rightarrow$ `Serial Wire` | Never assign these to peripherals |
| **Project #1** | Onboard User LED (`LD2`) | `PA5` | `D13` | `GPIO_Output` | Built-in green LED; avoid SPI1 on `PA5` |
| **Project #1** | UART TX (PC Serial Logs) | `PA2` | *(ST-Link)* | `USART2` (`Asynchronous`) | Connected to onboard ST-Link VCP |
| **Project #1** | UART RX (PC Serial Logs) | `PA3` | *(ST-Link)* | `USART2` (`Asynchronous`) | Connected to onboard ST-Link VCP |
| **Project #2** | MG90S Servo PWM (`Orange`) | `PA6` | `D12` | `TIM3_CH1` (`PWM Generation CH1`) | Dedicated 50 Hz (20 ms period) timer |
| **Project #3** | HC-SR04 `TRIG` | `PA0` | `A0` | `GPIO_Output` | 3.3V output triggers HC-SR04 reliably |
| **Project #3** | HC-SR04 `ECHO` (via divider) | `PA1` | `A1` | `GPIO_Input` (or `EXTI1`) | **Must** pass through 5V$\rightarrow$3.3V divider |
| **Project #3** | Microsecond Delay Timer | *(Internal)* | *(None)* | `TIM2` (1 MHz / 1 µs tick) | Measures `ECHO` pulse width & 10 µs `TRIG` |
| **Optional** | User Button (`B1`) | `PC13` | *(Blue button)* | `GPIO_Input` (or `EXTI13`) | Onboard blue button for manual test trigger |
| **Expansion** | Future I2C Display / Sensor | `PB8`, `PB9` | `D15`, `D14` | `I2C1_SCL`, `I2C1_SDA` | Kept free if you later add an OLED face |


### Why These Pins Avoid Conflicts

* **Separate timers for separate jobs:**
* `SysTick`: FreeRTOS kernel scheduler tick.
* `TIM10` (or `TIM11`): HAL 1 ms timebase.
* `TIM3` (`CH1` on `PA6` / `D12`): Dedicated 50 Hz PWM for the MG90S servo so changing PWM duty cycle never interferes with sensor timing.
* `TIM2`: Dedicated 1 MHz (1 µs resolution) free-running counter for HC-SR04 `TRIG` and `ECHO` pulse timing.


**No Nucleo board collisions:**
* `PA2`/`PA3` are dedicated to the ST-Link USB serial port (not routed to Arduino headers by default).
* `PA5` (`D13`), `PA6` (`D12`), `PA0` (`A0`), and `PA1` (`A1`) are all independent Arduino-header pins with zero overlap with SWD (`PA13`/`PA14`) or `USART2`.