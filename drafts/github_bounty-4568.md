# [Bounty $3000] Fix ttnn.linear fused-bias reads for DRAM width-sharded weights

Source: https://github.com/tenstorrent/tt-metal/issues/69167

<!-- Title: [Bounty $3000] Fix ttnn.linear fused-bias reads for DRAM width-sharded weights -->

## Background

With a `WIDTH_SHARDED` weight and a fused bias in the default DRAM interleaved placement (what `ttnn.from_torch(..., device=...)` produces), `ttnn.linear` silently adds the wrong bias tiles

BOZZA generata da WORKER (da completare)
