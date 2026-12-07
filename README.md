# Xujt with Smstateen on Ibex

I built this for my Embedded Systems exam. I added a small RISC-V instruction to Ibex that jumps to one of four addresses stored in custom registers. [lowRISC Ibex](https://github.com/lowRISC/ibex)

## What I added

- **`UJT`** picks a target from `ujt0`–`ujt3` and jumps there using Ibex's existing jump logic.
- **`C.UJT`** is a 16-bit version of the same instruction.
- **A small part of Smstateen** lets Machine mode decide whether User mode can use those registers. With `mstateen0.C` cleared, a jump in User mode raises an illegal-instruction trap and the selected address is ignored.

I wrote four bare-metal tests in C and RISC-V assembly. All four passed in the Ibex Simple System simulator, including the case where User mode tries to jump without permission.

I walked through the SystemVerilog changes and the tests in my [exam slides (PDF)](docs/xujt_smstateen.pdf).

## Try it

I kept my changes as three patches that you can apply in order to Ibex at `8ed87e07`. [Patches](patches/) · [Ibex revision](https://github.com/lowRISC/ibex/commit/8ed87e07e3331561bce93af1568d9b376948e701)

<details>
<summary>Build and run the tests</summary>

Start from this repository's root in Bash with Git configured.

```bash
patch_dir="$PWD/patches"
git clone https://github.com/lowRISC/ibex.git ../ibex-xujt-source
cd ../ibex-xujt-source
git switch -c xujt 8ed87e07e3331561bce93af1568d9b376948e701
git am "$patch_dir"/*.patch
```

On Linux or WSL, you'll need Verilator, Make, a host C++ compiler, `libelf` development headers and a RISC-V GCC toolchain that targets RV32. [Ibex setup guide](https://github.com/lowRISC/ibex/blob/8ed87e07e3331561bce93af1568d9b376948e701/examples/simple_system/README.md)

In the patched Ibex directory, set up the Python environment.

```bash
python3 -m venv ../ibex-xujt-venv
source ../ibex-xujt-venv/bin/activate
python3 -m pip install 'fusesoc==2.4.3' pyyaml packaging
```

| Test | Expected behavior |
| --- | --- |
| `xujt_test` | A 32-bit `UJT` jumps to the address in `ujt1`. |
| `xujt_m_mode_test` | A compressed jump succeeds in M-mode with `mstateen0.C = 0`. |
| `xujt_u_allowed_test` | A compressed jump succeeds in U-mode with `mstateen0.C = 1`. |
| `xujt_u_denied_test` | A compressed jump traps in U-mode with `mstateen0.C = 0`. The test checks `mcause`, the faulting PC in `mepc`, and the 16-bit instruction in `mtval`. |

I tested the `small` configuration with Verilator 5.020 and RISC-V GCC 13.2.0. If your cross-compiler has a different name, set `CC` before running the commands below.

```bash
(
  set -e
  ibex_opts=$(python3 util/ibex_config.py small fusesoc_opts)
  read -r -a option_args <<< "$ibex_opts"
  fusesoc --cores-root=. run --target=sim --setup --build \
    lowrisc:ibex:ibex_simple_system "${option_args[@]}"

  simulator=./build/lowrisc_ibex_ibex_simple_system_0/sim-verilator/Vibex_simple_system
  for test in xujt_test xujt_m_mode_test xujt_u_allowed_test xujt_u_denied_test; do
    test_dir="examples/sw/simple_system/$test"
    make -C "$test_dir" CC="${CC:-riscv64-unknown-elf-gcc}" \
      ARCH=rv32imc_zicsr_zifencei "$test.elf"
    "$simulator" --meminit="ram,$test_dir/$test.elf"
    grep '^PASS:' ibex_simple_system.log
  done
)
```

</details>

## Credits and license

Course project by Michele Monaco. Ibex is developed by lowRISC and its contributors and is licensed under Apache-2.0. The copies of Ibex's [LICENSE](LICENSE) and [NOTICE](NOTICE) accompany the Ibex-derived code in the patch series.

The Ibex core diagram on slide 3 comes from the upstream documentation. [Source diagram](https://github.com/lowRISC/ibex/blob/8ed87e07e3331561bce93af1568d9b376948e701/doc/03_reference/images/blockdiagram.svg)
