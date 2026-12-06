<!-- embedder:init:start -->
# EMBEDDER PROJECT CONTEXT

<OVERVIEW>
Name = desk-bot
Target MCU = STM32F401RET6
Board = NUCLEO-F401RE (user-confirmed; revision unknown; `desk-bot/desk-bot.ioc` still says `board=custom`)
Toolchain = GNU Arm Embedded (`arm-none-eabi-gcc`), CMake, Ninja
Toolchain Path = `arm-none-ea
bi-gcc` not found on PATH during discovery; no \absolute path verified
Debug Interface = st-link
RTOS / SDK = FreeRTOS via CMSIS-RTOS v2; STM32Cube FW_F4 v1.28.3 / CubeMX 6.16.1
Project Summary = A FreeRTOS-based desk pet intended to hide when approached; sensor and servo behavior is described but not implemented in the current default-task firmware.
</OVERVIEW>

<COMMANDS>
build_command = cmake --preset Debug && cmake --build --preset Debug
clean_command = cmake --build --preset Debug --target clean
test_command = not configured
lint_command = not configured
format_command = not configured
flash_command = not configured
gdb_server_command = not configured
gdb_server_host = localhost
gdb_server_port = managed
target_connection = remote
serial_port = COM3
serial_baudrate = 115200
serial_monitor_command = managed
serial_monitor_interactive = false
serial_encoding = ascii
serial_startup_commands = []
</COMMANDS>

## Architecture
C and startup ARM assembly. `desk-bot/Core/Src/main.c` initializes HAL, uses the 16 MHz HSI clock, initializes GPIO and USART2, then starts the CMSIS-RTOS v2 scheduler. The only application thread is the generated `defaultTask`, which currently delays in a loop; `freertos.c` has no application logic. TIM10 supplies the HAL time base. CMake selects C11 and the `Debug` preset; the GNU Arm toolchain file targets Cortex-M4 with hard-float ABI and uses `STM32F401XX_FLASH.ld` (512 KiB Flash, 96 KiB RAM). Expected Debug ELF, if a build succeeds: `desk-bot/build/Debug/desk-bot.elf`.

## Hardware and Peripherals
- MCU: `STM32F401RET6`, LQFP64, confirmed by `desk-bot/desk-bot.ioc`; physical board confirmed by the user as NUCLEO-F401RE. Board revision is unknown; the IOC's `board=custom` conflicts with this physical-board confirmation.
- User-confirmed parts: HC-SR04 ultrasonic sensor and MG90S servo. Yellow DC motor and other Kuman kit parts are on hand, not confirmed wired or used by the firmware.
- User-confirmed power concept: external 5 V supply for the sensor/servo, shared ground with the STM32, and a resistor divider intended to reduce HC-SR04 ECHO to about 3.3 V. Exact MCU pins, resistor values, current limit, and power wiring are not recorded; verify them before energizing peripherals.
- Configured interface: USART2 TX/RX on PA2/PA3, 115200 baud, 8 data bits, no parity, 1 stop bit. The user identifies COM3 as the NUCLEO-F401RE onboard ST-Link virtual COM port; serial traffic has not been tested.
- No HC-SR04 trigger/echo or servo PWM pins are assigned in the IOC. Do not infer wiring from the README. No parsed schematic is available; run `/upload-schematics` if a schematic is needed.
- Project evidence: `README.md`, `desk-bot/desk-bot.ioc`, `desk-bot/Core/Src/main.c`, `desk-bot/cmake/gcc-arm-none-eabi.cmake`, and `desk-bot/STM32F401XX_FLASH.ld`. Reference documentation available in the workspace includes STM32F401 datasheet `ds9716`, reference manual `rm0368`, errata `es0222`, and NUCLEO-F401RE user manuals `um1075` / `um2237`.

## Debug and Bench Setup
- Local target, user-confirmed NUCLEO-F401RE onboard ST-Link, and COM3 virtual COM port. The hardware inventory detected COM3 but no debug probe. Refresh hardware status before any attach or programming attempt.
- Detection conflict: `JLinkExe` appeared in the flasher inventory, while J-Link software discovery reported unavailable; OpenOCD availability also differed between discovery checks. Neither observation establishes a working ST-Link or a usable flash/debug command. The `stm32f4x` OpenOCD target was listed, but the interface and executable path are unverified.
- The user reports that logic analyzers, oscilloscopes, J-Link/AURIX/TRACE32, and BLE tools are not connected. No other bench instrument or remote bridge is confirmed. The README's external supply is a user-described setup, not a remotely controlled instrument.
- Embedder integration catalog: **detected** — Serial (`COM3`, user says this is the board VCP). **Available, no device attached** — ITM, RTT, GDB, saved packet captures. **Unavailable/not detected** — AURIX debugger (TCF agent/DAS unavailable); J-Trace (J-Link software discovery conflict); Saleae (Embedder Python environment unavailable); DSLogic, Digilent WaveForms, PPK2, Joulescope, PicoScope (no device detected); SCPI oscilloscope (network discovery deferred); Siglent spectrum analyzer (host/analyzer not selected); Bluetooth LE (Python environment/Bleak unavailable); Virtualizer (no profile); TRACE32 (installation unavailable); XMOS (XTC tools unavailable).
- No reusable `.embedder/hardware` scripts are present. No exact peer, computer application, or bus connection is documented beyond the ST-Link VCP.

## Developer Workflows
Commands below are run from `desk-bot/` unless stated otherwise. No smoke checks were run during onboarding.

### Build
- status = unavailable
- prerequisites = CMake 3.22 or newer, Ninja, and GNU Arm Embedded tools (`arm-none-eabi-gcc`, assembler/linker, and `objcopy`) available on PATH.
- command = `cmake --preset Debug && cmake --build --preset Debug`
- expected_result = successful build and `build/Debug/desk-bot.elf` with the Debug symbols and target linker script.
- evidence = inferred from `desk-bot/CMakePresets.json` and the CMake/toolchain files; CMake, Ninja, and `arm-none-eabi-gcc` were not found on PATH during discovery; no build was attempted.
- troubleshooting = check `where cmake`, `where ninja`, and `where arm-none-eabi-gcc`; verify the compiler matches the toolchain file and that the selected preset generates the expected build directory. Do not install tools without user approval.
- safety = host-only; do not flash as a build side effect.

### Test
- status = not configured
- prerequisites = a project test target or test harness; none was found.
- command = not configured
- expected_result = test results for the selected firmware behavior once tests exist.
- evidence = no test files, CTest registration, or test command was found; no tests were run.
- troubleshooting = inspect CMake/CI for a newly added test target before proposing a test command.
- safety = host-only tests must not control connected hardware unless separately authorized.

### Flash/Deploy
- status = user-confirmed
- prerequisites = successful build artifact, NUCLEO-F401RE selected as the target, ST-Link detected and functional, and user confirmation of target power/wiring and permission to overwrite firmware.
- command = not configured; the user confirms the onboard ST-Link is used for flashing, but no exact command was found or tested.
- expected_result = the intended ELF/converted image programmed and verified on the NUCLEO-F401RE, followed by reset/boot observation.
- evidence = user-confirmed ST-Link serial/flash path; no build, flash, probe attachment, or target verification was performed. Tool/probe discovery was inconsistent.
- troubleshooting = refresh hardware status; confirm the ST-Link USB connection and target supply; determine the installed ST-Link flash utility and its exact command; verify the artifact and MCU before programming.
- safety = never program until the exact board/artifact are shown to the user and the user confirms overwriting flash, target power, and safe peripheral state. Keep the servo and DC motor unpowered during bring-up unless separately approved.

### Debug
- status = not configured
- prerequisites = detected ST-Link, working GDB server/debug client, a successful Debug ELF, and an identified safe target.
- command = not configured; conditional candidate only if ST-Link OpenOCD support is confirmed: `openocd -f interface/stlink.cfg -f target/stm32f4x.cfg`.
- expected_result = attach to the NUCLEO-F401RE, inspect target state using the built ELF, and detach/resume cleanly.
- evidence = the user selected “Not sure — guide me”; there is no launch config or confirmed server command, and no probe/debug session was tested.
- troubleshooting = identify the connected probe and installed server, verify the OpenOCD interface config and `stm32f4x` target, then test attach without programming before proposing flash.
- safety = do not halt, reset, or program the target without explicit approval; leave the target running or cleanly detached.

### Logs/Telemetry
- status = not configured
- prerequisites = COM3 connected to the board VCP and a serial monitor at 115200 baud, 8N1.
- command = managed serial monitor on `COM3` at `115200` baud.
- expected_result = application log or telemetry bytes from USART2; current `defaultTask` emits no log output.
- evidence = COM3 ownership and USART2 settings are user-confirmed/configured, but no serial session or firmware log output was tested.
- troubleshooting = confirm COM3 still belongs to this board, verify the ST-Link VCP driver/cable and USART2 PA2/PA3 routing, then check that firmware actually transmits.
- safety = passive serial observation only; do not send commands or reset the target unless separately approved.

### Hardware Validation
- status = not configured
- prerequisites = confirmed peripheral wiring, current-limited external supply, safe servo/motor state, and any required instrument or fixture.
- command = not configured
- expected_result = observed sensor distances, servo response, and safe task behavior after those features are implemented.
- evidence = HC-SR04/MG90S and the power concept are user-confirmed, but the current firmware has no sensor/servo tasks or pin assignments; no instruments or hardware scripts are configured.
- troubleshooting = first confirm exact pins, divider values, supply current limit, common ground, and motor driver; add a test plan before applying power to moving hardware.
- safety = keep the servo and yellow DC motor mechanically/electrically safe; never drive them directly from an MCU pin. Verify voltage levels and power limits before connecting the 5 V ECHO or actuator supply.

## Compliance and Quality
Required standard = not specified. Analyzer policy = not specified; the user requested that standards remain unknown and that confirmation be obtained before any compliance scan. No compliance scan was run. `clangd` is enabled in the project LSP catalog but has no compile database; `cppcheck`, `clang-tidy`, QAC, Parasoft, and Coverity are not configured/available in the current discovery. Treat `Drivers/CMSIS`, `Drivers/STM32F4xx_HAL_Driver`, and `Middlewares/Third_Party/FreeRTOS` as vendor code; treat CubeMX-generated initialization as generated. No deviation records, required reports, or coverage expectations were found. Do not claim compliance from configuration or analysis alone.

## Rules and Conventions
- Follow `README.md` and this guide; no `AGENTS.md`, `CONTRIBUTING.md`, CI workflow, formatter, lint config, or test policy was found.
- Do not hand-edit `desk-bot/desk-bot.ioc`; make CubeMX configuration changes through CubeMX and regenerate.
- Do not directly modify generated HAL/initialization code. For application changes in generated files, preserve the matching `USER CODE BEGIN` / `USER CODE END` region boundaries. Add no product-code changes as part of onboarding.
- Keep vendor code under `Drivers/` and `Middlewares/Third_Party/` distinct from first-party application logic. CMake config selects C11 and `-Wall`; use the configured toolchain/linker settings rather than inventing target flags.
- Keep power, pin, and voltage assumptions explicit; do not energize or flash hardware without the confirmations listed above.

## Customizations and Integrations
- `.embedder/lsp.json` is present; no analyzer settings were changed. clangd reports that a compile database is recommended and none is selected.
- No `.embedder/mcp.json`, `.embedder/models.json`, project-local skills, hardware scripts, or saved project memories were found. The built-in Embedder serial/debug/instrument catalog is summarized above.
- No project-specific analyzer, compliance, or hardware integration has been enabled by this onboarding.

## Agent Safety Boundaries
- This onboarding only records the project setup. Do not build, install dependencies, change MCP/LSP configuration, run analyzers, attach to hardware, or flash unless the user explicitly approves that action.
- Before flashing, confirm a successful build, exact NUCLEO-F401RE target and artifact, probe, power/wiring, safe state of the servo/motor, and permission to overwrite existing flash. Use the managed flash workflow.
- Do not assume that COM3, a detected flasher, or an OpenOCD target entry proves a working probe/debug path; refresh hardware status before live operations.
- Never expose credentials or values from encrypted bootstrap/context files. Do not modify generated/vendor code or the `.ioc` by hand.

## Open Setup Items
- Resolve `board=custom` in the IOC versus the user-confirmed NUCLEO-F401RE, and record board revision and exact sensor/servo pins from the actual wiring or schematic.
- Confirm ECHO divider resistor values, external supply current limit, and any actuator driver before powering sensor/servo/motor hardware.
- Install or locate CMake, Ninja, and GNU Arm Embedded tools; then run the approved Debug build. Tests, lint, and formatting are not configured.
- Confirm ST-Link/OpenOCD availability and choose an exact flash/debug command. The debug/deploy action remains unverified; no probe attach or flash smoke check was approved.
- Confirm any required coding standard, analyzer policy, generated/vendor exclusions, and reporting expectations before analysis.
<!-- embedder:init:end -->
