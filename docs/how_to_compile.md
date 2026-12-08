# Build and compile the firmware

This project uses CMake presets, Ninja, and the GNU Arm Embedded compiler. Build commands are host-side: they compile and link firmware but do **not** flash or otherwise change the board.

## First build (or after changing build settings)

In VS Code, open **Terminal → New Terminal**. If the terminal starts in the repository root (`desk-pet`), run:

```cmd
cd desk-bot
cmake --preset Debug
cmake --build --preset Debug
```

The first command configures the Debug build using `desk-bot/CMakePresets.json`. It selects Ninja and the project's ARM toolchain file. The second command compiles and links the firmware.

If the terminal is already in `desk-bot`, omit `cd desk-bot`.

## Everyday workflow for small code changes

1. Edit the source file and save it with **Ctrl+S**.
2. In a terminal whose current directory is `desk-bot`, run:

   ```cmd
   cmake --build --preset Debug
   ```

CMake and Ninja build only what is out of date, then relink the firmware. For example, changing one `.c` file normally recompiles that file and links again; changing a header can rebuild every source file that includes it. You do not need to clean or reconfigure after each small edit. If Ninja reports `no work to do`, it found no saved changes to rebuild.

## Find the build result

A successful build creates or updates:

```text
build\Debug\desk-bot.elf
```

The build output should end successfully with a link step for `desk-bot.elf`; it may also report Flash and RAM usage. The `.elf` is the compiled firmware image with debug information. Building does not program the board; flashing is a separate operation.

## Useful checks and recovery

Check that the tools are available in the VS Code terminal:

```cmd
cmake --version
ninja --version
where arm-none-eabi-gcc
```

If CMake or Ninja is not recognized after installation, close and reopen the terminal (or VS Code) so it refreshes its `PATH`. If `arm-none-eabi-gcc` is not found, the ARM toolchain must be made available to that terminal; do not remove or change the project's target compiler flags to work around it.

Common issues:

- **Preset not found:** change directory to `desk-bot`; that folder contains `CMakePresets.json`.
- **Could not load cache:** configure first with `cmake --preset Debug`, then run the build command.
- **Compile error:** fix the first reported compiler error, save the file, and rebuild. Later errors can be consequences of the first one.

To remove compiled outputs and force a full rebuild, run this from `desk-bot`:

```cmd
cmake --build --preset Debug --target clean
cmake --preset Debug
cmake --build --preset Debug
```

Cleaning is normally unnecessary for small source edits.

## CubeMX-generated code reminder

When editing generated files such as `Core/Src/main.c`, keep application changes inside the matching `USER CODE BEGIN` / `USER CODE END` regions so CubeMX regeneration can preserve them. Do not hand-edit the `.ioc` file or generated initialization code; make hardware configuration changes in CubeMX and regenerate the project.

## Flash the firmware to the board

Flashing writes the MCU's program flash and normally resets the target. It is separate from compiling. Confirm the target is the intended NUCLEO-F401RE / STM32F401RET6 before programming; this repository's `.ioc` still says `board=custom`, so do not choose a target based only on that field. Keep the servo and DC motor unpowered during bring-up, and confirm it is safe to overwrite the firmware currently on the board.

### 1. Build and check the artifact

From the `desk-bot` directory, build the latest saved source and check the expected ELF exists:

```cmd
cmake --build --preset Debug
dir build\Debug\desk-bot.elf
```

Do not flash if the build failed or the ELF is missing. The artifact path, relative to `desk-bot`, is `build\Debug\desk-bot.elf`.

### 2. Flash locally with OpenOCD and ST-LINK

This example requires OpenOCD and its ST-LINK / STM32F4 configuration files to be installed and available. Check with `where openocd`. From `desk-bot`, the command is:

```cmd
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg -c "program build/Debug/desk-bot.elf verify reset exit"
```

The command asks OpenOCD to program the ELF, verify the written image, reset the MCU, and exit. Look for successful programming and verification messages in the output. If OpenOCD is not found or cannot locate its config files, stop and set up the tool paths rather than substituting a different target or probe configuration by guesswork.

### 3. Check the application output

This firmware sends `Heartbeat` over USART2 at 115200 baud (8-N-1), approximately every 500 ms. The latest hardware inventory identifies **COM4** as the ST-LINK Virtual COM Port (COM3 is also present); verify COM4 still belongs to this board before opening the serial monitor. The build and flash can succeed even if serial capture fails, so treat programming/verification and observed UART output as separate results.

### Flash through Embedder

Embedder's flash workflow runs the project's `flash_command` from the repository root in `EMBEDDER.md`; it does not infer or install an arbitrary flash utility. That field is currently recorded as `not configured`. If OpenOCD and its ST-LINK / STM32F4 configs are available, this is the root-relative command to verify before recording it:

```text
flash_command = openocd -f interface/stlink.cfg -f target/stm32f4x.cfg -c "program desk-bot/build/Debug/desk-bot.elf verify reset exit"
```

The path is root-relative here; the direct terminal command in step 2 is run from `desk-bot` and uses a shorter path. Once the command is confirmed and recorded, ask Embedder to flash the successful artifact to the confirmed local NUCLEO-F401RE and capture the confirmed UART port at 115200 baud. Review the target and artifact and approve the flash when prompted. Never treat a successful build alone as permission to program the board.
