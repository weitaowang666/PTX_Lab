# PTX Lab

**PTX Lab** is a simple virtual machine for executing PTX (Parallel Thread Execution) programs.

With this program, you can visualize how GPU hardware executes PTX instructions, understand the underlying execution mechanisms, and develop practical debugging skills for PTX code.

PTX Lab helps you study GPU architecture and build a deeper understanding of GPU execution. However, it is important to note that this simulator cannot behave exactly like a real NVIDIA GPU. Some PTX instructions and hardware features are not supported.

## Requirements

- Java 17 or higher.

## Running the Program

Run PTX Lab using Java 17 or a newer version.

## Test Examples

The following examples demonstrate how to use PTX Lab to execute and inspect PTX programs.

### 01. Scale Stride

**Test Configuration**

| Parameter | Value |
|---|---:|
| Grid Size | 2 Blocks |
| Block Size | 2 Threads |
| Input Address (`x`) | 0 |
| Output Address (`dst`) | 512 |
| Number of Elements (`n`) | 8 |
| Scale Factor (`factor`) | 3 |

**Input Memory**

All addresses are byte addresses.

| Byte Address | Data Type | Value |
|---:|---|---:|
| 0 | u32 | 1 |
| 4 | u32 | 2 |
| 8 | u32 | 3 |
| 12 | u32 | 4 |
| 16 | u32 | 5 |
| 20 | u32 | 6 |
| 24 | u32 | 7 |
| 28 | u32 | 8 |

**Expected Output**

Output starts at byte address `512`.

```text
3, 6, 9, 12, 15, 18, 21, 24
```

**PTX Code**

```ptx
.version 7.0
.target sm_70
.address_size 64

.visible .entry scale_stride(
    .param .u64 x,
    .param .u64 dst,
    .param .u32 n,
    .param .u32 factor
)
{
    .reg .u32 %r<7>;
    .reg .u64 %rd<6>;
    .reg .pred %p<1>;

    ld.param.u64 %rd0, [x];
    ld.param.u64 %rd2, [dst];
    ld.param.u32 %r1, [n];
    ld.param.u32 %r5, [factor];

    mov.u32 %r0, %ctaid.x;
    mov.u32 %r2, %ntid.x;
    mov.u32 %r3, %tid.x;
    mad.lo.u32 %r0, %r0, %r2, %r3;
    mov.u32 %r6, %nctaid.x;
    mul.lo.u32 %r6, %r6, %r2;

LOOP:
    setp.ge.u32 %p0, %r0, %r1;
    @%p0 bra DONE;

    mul.wide.u32 %rd3, %r0, 4;
    add.u64 %rd4, %rd0, %rd3;
    ld.global.u32 %r4, [%rd4];

    mul.lo.u32 %r4, %r4, %r5;

    add.u64 %rd5, %rd2, %rd3;
    st.global.u32 [%rd5], %r4;

    add.u32 %r0, %r0, %r6;
    bra LOOP;

DONE:
    ret;
}
```

**Execution Logic**

1. Calculate the global thread index using `ctaid.x`, `ntid.x`, and `tid.x`.
2. Calculate the stride using the number of blocks and threads per block.
3. Load an element from global memory.
4. Multiply the element by the scale factor.
5. Store the result in the output memory.
6. Advance the global thread index by the stride and repeat until all elements have been processed.


