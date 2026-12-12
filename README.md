# PTX_Lab
This is an eassy virtual machine for the PTX running.By using this program,you can see how the hardware work and develop the debug ability to the PTX code.However,this program can help you study and cultivate a deep insight into the GPU work,it can`t play as same as the true machine(NVIDIA GPU) and some instructions are not supported here.

testing code belike::

// 01_scale_stride  |  PTX Lab  |  2 block(s) x 2 threads
// Parameters: x=0, dst=512, n=8, factor=3
// Input memory (byte addresses):
// 0: u32 1
// 4: u32 2
// 8: u32 3
// 12: u32 4
// 16: u32 5
// 20: u32 6
// 24: u32 7
// 28: u32 8
// Expected u32 at byte 512: 3, 6, 9, 12, 15, 18, 21, 24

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
