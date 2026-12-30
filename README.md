# Computer Architecture Assignment 4: Pipelined MIPS

A 5-stage pipelined MIPS CPU with early branch resolution and data forwarding.

## Problems

### Problem 1: Early Branch Resolution

```text
2008000A  # addi $t0, $zero, 10
20090005  # addi $t1, $zero, 5
1509FFFD  # bne  $t0, $t1, -3
200A0099  # addi $t2, $zero, 0x99 (canary)
```

Because `10 != 5`, the branch returns to address `0x00`. The instruction at
`0x0C` is flushed, so `$t2` must never become `0x00000099`.

### Problem 2: Data Forwarding

```text
20080001  # addi $t0, $zero, 1
20090002  # addi $t1, $zero, 2
01095020  # add  $t2, $t0, $t1
012A5822  # sub  $t3, $t1, $t2
```

The dependent `add` and `sub` instructions receive recent results through the
MEM/WB forwarding paths. Expected register values are:

| Register | Address | Expected value |
|---|---:|---:|
| `$t0` | 8 | `0x00000001` |
| `$t1` | 9 | `0x00000002` |
| `$t2` | 10 | `0x00000003` |
| `$t3` | 11 | `0xFFFFFFFF` |

## Run

Requirements: Icarus Verilog and GNU Make.

```sh
make
```

The self-checking testbench prints `ALL TESTS PASSED` when both problems pass.
It also creates `assignment_04.vcd` for waveform inspection.

```sh
make wave
```

See [ASSIGNMENT.md](ASSIGNMENT.md) for the instruction encoding and a Korean
explanation of the pipeline behavior.

## 공부 메모: 포워딩 조건

- **`RegWrite`:** 레지스터에 쓰지 않는 명령어(`sw`, `beq`)는 포워딩할 필요가 없다.
- **`write_reg_M != 0`:** `$zero`는 항상 0이라 값을 써도 바뀌지 않는다.
- **`write_reg_M == rs_E`:** MEM 단계에서 쓸 레지스터와 EX 단계에서 읽는 레지스터가 같을 때 포워딩한다. `rt_E`도 같은 방식으로 확인한다.
- **MEM이 WB보다 먼저:** 두 단계가 같은 레지스터에 쓰면 더 최근 명령어인 MEM의 값을 쓴다.
