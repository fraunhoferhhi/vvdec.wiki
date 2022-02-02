| [Build](https://github.com/fraunhoferhhi/vvdec/wiki/Build) | [Usage](https://github.com/fraunhoferhhi/vvdec/wiki/How-to-use-VVdeC) |
| --- | --- |
| Compiling,<br />installing and<br />developing for VVdeC | Using VVdeC


# VVdeC: Fraunhofer Versatile Video Decoder

## Whitepaper

For more up-to date information please see our white-paper.

* VVdeC v1.2.x and v1.3.x: [VVdeC whitepaper](https://github.com/fraunhoferhhi/vvdec/wiki/data/vvdec-v1.2.0-v1.pdf)

Previous versions:

* VVdeC v1.0.0: [VVdeC whitepaper](https://github.com/fraunhoferhhi/vvdec/wiki/data/vvdec-v1.0.0-v1.pdf)
* VVdeC v0.2.0.0: [VVdeC whitepaper](https://github.com/fraunhoferhhi/vvdec/wiki/data/vvdec-v0.2-r1.pdf)

## Introduction

The Fraunhofer Versatile Video Decoder (VVdeC) is a fast VVC x86 software decoder implementation. The decoder supports most standard features available in the Main10 profile, with support for some high-level features still pending.

## How to use

Please see the [dedicated page](https://github.com/fraunhoferhhi/vvdec/wiki/How-to-use-VVdeC) on how to use both the standalone application as well as the libraries.

See references for further use-cases and explanations.

## Feature overview (version 1.2.0)

In the following, the features implemented in the decoder and planned to be implemented are summarized.

|Profile|Category|Feature|Status|Roadmap|
|-------|--------|-------|------|-------|
|Main10|Low-level|Core tools|Supported|needs testing|
|Main10|Low-level|RPR|Supported|needs testing|
|Main10|HLS|Multiple slices|Supported|needs testing|
|Main10|HLS|Multiple tiles|Supported|needs testing|
|Main10|HLS|Sub-pictures|Supported|needs testing|
|Main10|HLS|Mixed NAL unit types|Supported|needs testing|
|Main10|HLS|GDR|Supported|needs testing|
|Multi-Layer|-|-|Not supported|not planned|

## Usage

To use the decoder, please download and build the repository as explained in the [README file](https://github.com/fraunhoferhhi/vvdec/blob/master/README.md "README.md"). This will build a library and an application. The application can be used to decompress raw VVC bitstreams into raw YUV files. Please see the help (`vvdecapp --help`) for more information. For now, there is no player or external multimedia framework integration. Those are planned for the future.

## Known issues

### Single-threaded execution

Problem: when starting the decoder with `--threads 1`, I notice that at times more than one core is utilized.

Solution: because of the semantics of the `threads` parameter, a thread pool of size 1 is allocated. Use `--threads=0` not to allocate a thread-pool and execute the decoding in the main thread (possible since version v0.1.2.0).

## Performance

In the following, the current performance of the first version of the VVdeC library is presented. Each point represents a decoding of a bitstream created with the [VTM-10.0](https://vcgit.hhi.fraunhofer.de/jvet/VVCSoftware_VTM) encoder using the JVET common test conditions, but for every second QP between 21 and 43. The wall-clock time used to calculate the frames per second was measured using the `time` utility.

[[img/VVdeC-0.1.0.0_FPSvsBitratevsThreads_v01.png|alt=VVdeC performance]]

## Publications

* A. Wieckowski, C. Lehmann, B. Bross, D. Marpe, T. Biatek, M. Raulet, and J. Le Feuvre, “A Complete End-To-End Open Source Toolchain for the Versatile Video Coding (VVC) Standard,“ 29th ACM International Conference on Multimedia (MM’21), 2021. doi: 10.1145/3474085.3478320.
* A. Wieckowski el al., “Towards a Live Software Decoder Implementation for the Upcoming Versatile Video Coding (VVC) Codec,” IEEE International Conference on Image Processing (ICIP 2020), Virtual Conference, 2020.
* A. Wieckowski et al., “Update on open, optimized VVC implementations VVenC and VVdeC”, document JVET-W0184, Joint Video Experts Team (JVET), Jul. 2021.
* A. Wieckowski et al., “Update on open, optimized VVC implementations VVenC and VVdeC”, document JVET-U0135, Joint Video Experts Team (JVET), Jan. 2021.
* A. Wieckowski et al., “Open optimized VVC encoder (VVenC) and decoder (VVdeC) implementations”, document JVET-T0099, Joint Video Experts Team (JVET), Okt. 2020.