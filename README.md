# First Zynq Design

My first HW/SW co-design lab on the Zynq-7000: the ARM core drives an AXI GPIO block in the PL and blinks the 8 user LEDs on a ZedBoard every 500 ms.

Tools: Vivado and Vitis 2025.2. Board: ZedBoard (`xc7z020clg484-1`).

## What's in here

- `first_zynq_design/`: Vivado project. The block design is Zynq PS + AXI GPIO (8 bits) + interconnect + reset.
- `first_zynq_design/first_zynq_system_wrapper.xsa`: exported hardware, bitstream included.
- `LED_test/src/LED_test_tut_1C.c`: the bare-metal app that toggles the LEDs.

Generated folders (`.gen`, `.runs`, the Vitis platform, build output) are not committed. Vivado and Vitis rebuild them.

## Running it

1. Open `first_zynq_design/first_zynq_design.xpr` in Vivado. If you change the block design, run Generate Bitstream and export the hardware again (with bitstream).
2. In Vitis, create a platform from `first_zynq_system_wrapper.xsa`, then create an empty application and add `LED_test/src/LED_test_tut_1C.c`. Alternatively, open `LED_test` as a component and point it at your new platform.
3. Build, program the FPGA and run on the board. The LEDs should toggle twice a second.

## License

MIT
