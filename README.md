# PSOC™ Edge Training - Security Introduction

This training provides an introduction to fundamental security concepts, including
cryptography basics, IoT security, and security threats. It then explores the
security features available in PSOC™ Edge, providing practical experience using
Edge Protect Tools, provisioning the device, and enabling secured boot.

## Device family
- [PSOC™ Edge](https://www.infineon.com/products/microcontroller/32-bit-psoc-arm-cortex/32-bit-psoc-edge-arm)

## How to use this training?
1. Download the training [content](#content).
2. Watch the video or review the presentation at your own pace.
3. Follow the step-by-step instructions in the training manual during the hands-on sections.
4. Use the provided source files, if needed, to verify the solution.

## Training level
- E2: Intermediate

## Prerequisites
### Recommended trainings
- This training does not cover basic concepts of ModusToolbox™ and PSOC™ Edge.
  - For an introduction to PSOC™ MCUs, including getting started guides to ModusToolbox™, go to the [PSOC™ Developer Journey](https://www.infineon.com/psocdeveloper).
  - For PSOC™ Edge trainings, from beginner tutorials to advanced trainings, please visit the [PSOC™ Edge training collection at Infineon Academy](https://infineon-academy.csod.com/ui/lms-learner-playlist/PlaylistDetails?playlistId=8f04565f-88f4-4ca7-83b3-22e501656fbd).

### Tools (see [training manual](#content) for versions and installation instructions)
- [ModusToolbox™](https://softwaretools.infineon.com/tools/com.ifx.tb.tool.modustoolboxsetup)
- [Visual Studio Code](https://code.visualstudio.com/) with the **Infineon ModusToolbox™ for VS Code** extension
- Edge Protect Security Suite
- ModusToolbox™ Programming Tools
- BSP matching your kit: KIT_PSE84_EVAL_EPC2 or KIT_PSE84_AI
- Serial terminal emulator

## Hardware
- [KIT_PSE84_EVAL](https://www.infineon.com/evaluation-board/KIT-PSE84-EVAL)
- [KIT_PSE84_AI](https://www.infineon.com/evaluation-board/kit-pse84-ai)

## Duration
- 90 min, including video and hands-on labs

## Agenda
1. Cryptography basics
2. Introduction to IoT security
3. PSOC™ Edge security architecture
    - Basic boot flow
    - Secure enclave
    - Extended boot
    - Secured boot
    - Device lifecycle
    - Transfer of ownership
    - Policy file
4. Introduction to Edge Protect Tools
5. Labs demonstrating transfer of ownership, enabling secured boot, and signing an application image

## Expected outcome
- Understand fundamental concepts of security.
- Get familiar with the PSOC™ Edge security architecture and features.
- Understand how to transfer ownership of PSOC™ Edge and how to modify the policy file for development.

## Content
- [Training video at Infineon Academy](https://infineon-academy.csod.com/samldefault.aspx?ouid=1&returnURL=%252fDeepLink%252fProcessRedirect.aspx%253fmodule%253dlodetails%2526lo%253d28f341de-0dfd-4066-ba33-30c9aa1e355b)
- [Presentation](./Presentation/Introduction_to_PSOC(TM)_Edge_Security.pdf)
- [Training manual source](./Manual/PSE84_Security_Introduction_Training_Manual.md)
- [Training manual web page](https://infineon.github.io/mtb-training-psoc-edge-security-intro/PSE84_Security_Introduction_Training_Manual.html)
- [Solution to labs](https://github.com/Infineon/mtb-training-psoc-edge-security-intro/tree/main/Lab_Source/)

## More PSOC™ Edge training
- [PSOC™ Edge E8x2/E8x3/E8x5/E8x6 training](https://github.com/Infineon/psoc-training-edge-e8x6) — Landing page with the full learning path and all PSOC™ Edge trainings, including security, graphics, voice and audio, and machine learning.
- [PSOC™ Edge training collection at Infineon Academy](https://infineon-academy.csod.com/samldefault.aspx?ouid=1&returnURL=%252fDeepLink%252fProcessRedirect.aspx%253fmodule%253dphnxdriver%2526routename%253dAdmin%252fPlayerPageRedirectHandler%2526Route%253d%25252flms-learner-playlist%25252fPlaylistDetails%2526Parameters%253dplaylistId%25253d8f04565f-88f4-4ca7-83b3-22e501656fbd) — Collection of videos for PSOC™ Edge trainings.

## References and resources

- [PSOC™ Edge MCUs](https://www.infineon.com/products/microcontroller/32-bit-psoc-arm-cortex/32-bit-psoc-edge-arm)
- [Infineon Edge Protect](https://www.infineon.com/promo/edge-protect)
- [Introduction to PSOC™ MCUs and ModusToolbox™](https://www.infineon.com/psocdeveloper)


## History

| Date | Version | Description |
| ---- | ------- | ----------- |
| 02/03/2026 | \*\* | First public release |
| 03/17/2026 | \*A | Minor fixes to lab manual and presentation. See corresponding history. |
| 06/22/2026 | \*B | Updated to support PSOC™ Edge AI Kit |
| 07/18/2026 | \*C | Added information to determine the silicon revision before using the Edge Protect Tools commands. |
| 11/06/2026 | \*D | Converted the manual to Markdown and published the MkDocs site. Updated tool versions and instructions to use VS Code. |
