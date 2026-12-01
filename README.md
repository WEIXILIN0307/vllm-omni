# SD3 request vs. step decoded output

This is evidence for [vLLM-Omni #10864](https://github.com/vllm-project/vllm-omni/pull/10864) at commit 2ac4ebcd2d28b190ce03b814fa7c88e4489e0fb1.

The same two prompts were submitted together in each mode, with effective conditioning lengths 64 and 128 and two outputs per prompt. The test covered CFG off and on. Both modes scheduled the lengths separately. All eight pairs matched by request and image index, with a maximum absolute decoded RGB error of zero.

- [Contact sheet](comparison.png)
- [Original request-mode PNGs](request)
- [Original step-mode PNGs](step)
- [Configuration, per-pair errors, and pixel hashes](comparison.json)

These are generated outputs from a tiny randomly initialized SD3 test checkpoint. They verify scheduling, output ownership, and the VAE decode path in this configuration. They are not examples of image quality. The contact sheet only enlarges the original pixels for display.
