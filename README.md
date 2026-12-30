In confidential computing, protection that costs speed and effort gets left off. I find where that happens on GPU servers and send the fixes upstream, so it is fast enough and easy enough to be left on by default.

[URE.us](https://ure.us/) is my lab for the security of AI infrastructure.

### Results first

- **Standard Linux now boots as an AMD confidential VM on Google's Project Oak firmware.** [My fix](https://github.com/project-oak/oak/commit/579c9ac9c9c98433f03a7033770156a7a91a3394) is on main.
- **Encrypted copies between a confidential VM and its GPU at twice the speed: 3.5 to 7.1 GB/s.** Six CPU flags, [proposed upstream](https://github.com/kata-containers/kata-containers/issues/14736). My figures are in the SEV-SNP guide of Kata Containers; [the commit that added them](https://github.com/kata-containers/kata-containers/commit/79e9ed2be3bd99826920a473fd13df636dd0a7c8) credits me.
- **One identity check for a confidential VM and the GPU inside it.** [spire-nvidia-gpu-attestor](https://github.com/sch0tten/spire-nvidia-gpu-attestor), open source, experimental.
- **Trustee's policies can now check the firmware level an AMD guest was launched on.** [My change](https://github.com/confidential-containers/trustee/pull/1695) is merged.
- **Up to 10% more tokens per second from the same 300 W, in FlashInfer.** [Pull request](https://github.com/flashinfer-ai/flashinfer/pull/10523) open, not merged yet; bit-exact output and kernel speedup confirmed independently on other Blackwell GPUs.

### Tools

- [spire-nvidia-gpu-attestor](https://github.com/sch0tten/spire-nvidia-gpu-attestor): SPIRE node attestors for NVIDIA GPUs in AMD SEV-SNP and Intel TDX confidential VMs. Experimental.
- [ch-snp-measure](https://github.com/sch0tten/ch-snp-measure): offline SEV-SNP launch measurement for Cloud Hypervisor guests booted from an IGVM.
- [hauntty](https://github.com/sch0tten/hauntty): lets an AI agent ask a whole KVM fleet a question and act on exactly the machines the answer names, through the SSH already in place.

### More

[Work](https://ure.us/work/): method and numbers · [The lab](https://ure.us/lab/): the machines · [About](https://ure.us/stefano-schotten/): who I am and how I got here
