This page documents the use of the build system.

### Configuration

The build can be completely customized by modifying the `build.config` file. You should not commit any changes you make to the repository unless they are universal.

On an individual basis, options can be overridden at run time by specifying them after calling your target. For example:
```
$ make isim testbench=float_to_int_sim
```

### Targets

Each section below describes each target the build system supports.

#### bitstream
This target generates a bitstream as defined in `build.config`. By default the name of this bitstream is `riscv32_fpga.bit`. This is the default target and can be called by running:
```
$ make
```
Or if you want to be specific:
```
$ make bitstream
```

#### flash
This target attempts to auto locate a programmable board and flashes the generated bitstream to the device.
```
$ make flash
```

#### loadcoe
This reprograms the Xilinx IP with a new set of COE files. This currently searches the `c` directory for a provided basename labeled 0 - 3, one for each of the instruction memory blocks. For instance, if you call make like so:
```
$ make loadcoe basename=foo
```
The build system will select the files `./c/foo0.coe`, `./c/foo1.coe`, `./c/foo2.coe`, and `./c/foo3.coe` to program their respective memory blocks.

You can generate these COE files by following the instructions at [Compiling a Test Program]().

#### sim
This target runs a non-interactive terminal simulation of a testbench file. By default, the simulation uses the module `tb_riscv_top` for it's testbench and runs for `500ns`. You can alter both of these by specifying them on the command line like so:
```
$ make sim testbench=float_to_int_sim sim_time=10us
```
Note that this is terminal only, you will have to write `$display()` statements into your testbench to get anything meaningful.

#### isim
This target runs an interactive GUI simulation of a testbench file. This works exactly like the `sim` target, but shows the waveforms for testbench and allows you to run as needed via the GUI.
```
$ make isim testbench=float_to_int_sim
```

#### rtl_schematic
This target runs synthesis and displays a schematic of the RTL results via the GUI. This is useful for diagnosing issues due to synthesis.
```
$ make rtl_schematic
```

#### tcl_console
This simply drops you into a Vivado TCL console for running various commands. Useful if you need to restore a snapshot and troubleshoot.
```
$ make tcl_console
```

#### serial
This opens a serial console using `screen`. By default, it uses device `/dev/ttyUSB1` at `115200` baud. To exit screen, type `ctrl-a` then `k` to close.
```
$ make serial
```

#### clean
This target removes the `build` directory so that a fresh build can be made. Note that this does not remove the `ip` directory so IP cores do not need to be regenerated.
```
$ make clean
```

#### cleanall
This target removes both the `build` and `ip` directories to get a completely fresh start.
```
$ make cleanall
```