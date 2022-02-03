| [Build](https://github.com/fraunhoferhhi/vvdec/wiki/Build) | [Usage](https://github.com/fraunhoferhhi/vvdec/wiki/How-to-use-VVdeC) |
| --- | --- |
| Compiling,<br />installing and<br />developing for VVdeC | Using VVdeC


# VVdeC: Fraunhofer Versatile Video Decoder

## Introduction

In July 2020 the Joint Video Experts Team (JVET), a collaborative project of the ITU-T Video Coding
Experts Group (VCEG) and ISO/IEC Moving Picture Experts Group (MPEG), has finalized a new video coding standard called Versatile Video Coding (VVC) <sup>[1](#ref1)</sup><sup>[2](#ref2)</sup>. VVC is the successor of the High Efficiency Video Coding (HEVC) standard <sup>[3](#ref3)</sup><sup>[4](#ref4)</sup> and has been published by ITU-T as H.266 and by ISO/IEC as MPEG-I Part 3 (ISO/IEC 23090-3). The new standard targets a 50% bit-rate reduction over HEVC at the same visual quality. In addition, VVC proves to be truly versatile by including tools for efficient coding of video content in emerging applications, e.g. high dynamic range (HDR), adaptive streaming, computer generated content as well as immersive applications like 360-degree video and augmented reality (AR).  

The Fraunhofer Versatile Video Decoder (VVdeC) development was initiated to provide a publicly available and fast VVC decoder implementation. The VVdeC software is based on VVC Test Model (VTM), with optimizations including software redesign to mitigate performance bottlenecks, extensive SIMD optimizations and extensive multi-threading support to exploit parallelization.  

VVdeC can decode raw bitstreams created by any VVC standard compliant encoder, e.g. the VTM-14.0 reference software encoder or the Fraunhofer Versatile Video Encoder (VVenC) <sup>[6](#ref6)</sup>. More information on the decoder can be found in <sup>[7](#ref7)</sup>. VVdeC is a standalone core decoding library. To enable VVC in applications, a framework integration is required. For more information on available integrations and use cases please refer to <sup>[8](#ref8)</sup>.

## Feature overview

**All features** of **VVC Main10** profile are supported by VVdeC.

### Supported architectures

<table>
  <tr>
    <th colspan="2" align="center" valign="center"><strong>Windows</strong></th>
    <th colspan="2" align="center" valign="center"><strong>Linux</strong></th>
    <th colspan="2" align="center" valign="center"><strong>MacOS X</strong></th>
    <th colspan="2" align="center" valign="center"><strong>Android</strong></th>
    <th colspan="2" align="center" valign="center"><strong>iOS</strong></th>
    <th colspan="2" align="center" valign="center"><strong>Browser (WASM)</strong></th>
  </tr>
  <tr>
    <td>Win32</td>
    <td>:heavy_check_mark:</td>
    <td>x86</td>
    <td>:heavy_check_mark:</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Edge</td>
    <td>:heavy_check_mark: <sup> 3</sup></td>
  </tr>
  <tr>
    <td>x64</td>
    <td>:heavy_check_mark:</td>
    <td>x86_64</td>
    <td>:heavy_check_mark:</td>
    <td>x64</td>
    <td>:heavy_check_mark:</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Firefox</td>
    <td>:heavy_check_mark: <sup> 3</sup></td>
  </tr>
  <tr>
    <td>armv7</td>
    <td>:black_square_button: <sup> 1 2</sup></td>
    <td>armv7</td>
    <td>:black_square_button: <sup> 1 2</sup></td>
    <td></td>
    <td></td>
    <td>armv7</td>
    <td>:black_square_button: <sup> 1 2</sup></td>
    <td>armv7</td>
    <td>:black_square_button: <sup> 1 2</sup></td>
    <td>Chrome</td>
    <td>:heavy_check_mark: <sup> 3</sup></td>
  </tr>
  <tr>
    <td>aarch64</td>
    <td>:black_square_button: <sup> 1 2</sup></td>
    <td>aarch64</td>
    <td>:heavy_check_mark: <sup>2</sup></td>
    <td>arm64</td>
    <td>:heavy_check_mark: <sup>2</sup></td>
    <td>aarch64</td>
    <td>:black_square_button:<sup> 1 2</sup></td>
    <td>arm64</td>
    <td>:black_square_button:<sup> 1 2</sup></td>
    <td>Safari</td>
    <td>:x: <sup> 3 4</sup></td>
  </tr>
</table>

:heavy_check_mark: tested and works :black_square_button: needs testing (might already work) :x: does not work

<sup>1 </sup>Needs testing (might already work, or require minor fixed)<br/>
<sup>2 </sup>Using [SIMD everywhere](https://github.com/simd-everywhere)<br/>
<sup>3 </sup>Through [Emscripten](https://emscripten.org/) compilation to [WebAssembly](https://webassembly.org/)<br/>
<sup>4 </sup>WebKit does not support required WebAssembly features<br/>

## Performance

In the following, the current performance of the first version of the VVdeC library is presented. Each point represents a decoding of a bitstream created with the [VTM-10.0](https://vcgit.hhi.fraunhofer.de/jvet/VVCSoftware_VTM) encoder using the JVET common test conditions, but for every second QP between 21 and 43. The wall-clock time used to calculate the frames per second was measured using the `time` utility.

[[img/VVdeC-0.1.0.0_FPSvsBitratevsThreads_v01.png|alt=VVdeC performance]]

## White paper and Publications

For general referencing of VVdeC feel free to cite:

* A. Wieckowski el al., “**Towards a Live Software Decoder Implementation for the Upcoming Versatile Video Coding (VVC) Codec**,” IEEE International Conference on Image Processing (ICIP 2020), Virtual Conference, 2020.

Other publications can be found in the [Publications](https://github.com/fraunhoferhhi/vvdec/wiki/Publications) section

For up-to date information please see our white paper: [VVdeC whitepaper](https://github.com/fraunhoferhhi/vvdec/wiki/data/vvdec-v1.2.0-v1.pdf)  
White papers of previous versions can be found in the [Changelog](https://github.com/fraunhoferhhi/vvdec/wiki/Changelog) section.

## Contributing

Feel free to contribute. To do so:
* Fork the current-most state of the master branch
* Apply the desired changes
* Put your name in AUTHORS.md
* Create a pull-request to the upstream repository

## References

* <a name="ref1">[1]</a> B. Bross, Y.-K. Wang, Yan Ye, S. Liu, J. Chen, G. J. Sullivan and J.-R. Ohm, “Overview of the Versatile Video Coding (VVC) Standard and its Applications,” IEEE Transactions on
Circuits and Systems for Video Technology, 2021, doi: 10.1109/TCSVT.2021.3101953.

* <a name="ref2">[2]</a> ITU-T and ISO/IEC JTC 1, Versatile Video Coding, Rec. ITU-T H.266 and ISO/IEC 23090-3 (VVC), July 2020.

* <a name="ref3">[3]</a> G. J. Sullivan, J.-R. Ohm, W.-J. Han, and T. Wiegand, “Overview of the High Efficiency Video Coding (HEVC) Standard,” IEEE Transactions on Circuits and Systems for Video Technology, vol. 22, no. 12, pp. 1649–1668, 2012.

* <a name="ref4">[4]</a> ITU-T and ISO/IEC JTC 1, High Efficiency Video Coding, Rec. ITU-T H.265 and ISO/IEC 23008-2 (HEVC), Apr. 2013 (and subsequent editions).

* <a name="ref5">[5]</a> VTM software repository, version VTM-10.0. Available online: https://vcgit.hhi.fraunhofer.de/jvet/VVCSoftware_VTM

* <a name="ref6">[6]</a> VVenC software repository. Available online: https://github.com/fraunhoferhhi/vvenc 

* <a name="ref7">[7]</a> A. Wieckowski el al., “Towards a Live Software Decoder Implementation for the
Upcoming Versatile Video Coding (VVC) Codec,” IEEE International Conference on Image Processing (ICIP 2020), Virtual Conference, 2020.

* <a name="ref8">[8]</a> A. Wieckowski et al., “A Complete End-To-End Open Source Toolchain for the Versatile Video Coding (VVC) Standard.” in Proceedings of 29th ACM International Conference on
Multimedia (MM’21), Virtual Event, China, 2020.

* <a name="ref9">[9]</a> J. Boyce, E. Alshina, F. Bossen, K. Kawamura, I. Moccagatta, and W. Wan, “Conformance testing for versatile video coding (Draft 6),” document JVET-U2008, Joint Video Experts
Team (JVET), Jan. 2021.

* <a name="ref10">[10]</a> F. Bossen, J. Boyce, X. Li, V. Seregin, and K. Suehring, “JVET common test conditions and software reference configurations for SDR video,” document JVET-N1010, Joint Video
Experts Team (JVET), Apr. 2019.

