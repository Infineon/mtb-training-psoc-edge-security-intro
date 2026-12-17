# PSOC&trade; Edge E84 training manual for security introduction

## About this document

This training manual introduces PSOC&trade; Edge E84 security through hands-on application, device provisioning, and secure boot.

## Scope and purpose

In this training, the user will create a basic secure application, transfer device ownership, enable secure boot, and verify a signed application. An optional challenge changes the application boot address.

## Intended audience

This manual is intended for design engineers, technicians, and developers of electronic systems.

### Table of contents

* [About this document](#about-this-document)
* [Scope and purpose](#scope-and-purpose)
* [Intended audience](#intended-audience)
* [Introduction](#introduction)
* [Required development tools](#required-development-tools)
* [Prerequisites](#prerequisites)
* [Code example: Basic secure application](#code-example-basic-secure-application)
* [Appendix A: Creating a PSOC&trade; Edge application in ModusToolbox™](#appendix-a)
* [Appendix B: KIT_PSE84_EVAL details](#appendix-b)
* [Appendix C: KIT_PSE84_AI details](#appendix-c)
* [Revision history](#revision-history)
* [Disclaimer](#disclaimer)

## Introduction

This manual provides step-by-step instructions to create, configure, build, and run application code examples on the PSOC&trade; Edge E84 devices.

## Required development tools

### Hardware

* Either the [PSOC&trade; Edge E84 Evaluation Kit](https://www.infineon.com/evaluation-board/KIT-PSE84-EVAL) (KIT_PSE84_EVAL_EPC2) or the [PSOC&trade; Edge AI Evaluation Kit](https://www.infineon.com/evaluation-board/kit-pse84-ai) (KIT_PSE84_AI)
	* For KIT_PSE84_EVAL_EPC2, set BOOT switch SW6 to ON/HIGH and set J20 and J21 to Tristate/Not connected (NC). See [Appendix B](#appendix-b) for the board locations
* A USB cable for the kit's KitProg3 program/debug connector

### Software

* ModusToolbox™ software v3.9 or later, installed using the [ModusToolbox™ Setup tool](https://softwaretools.infineon.com/tools/com.ifx.tb.tool.modustoolboxsetup)
* [Visual Studio Code](https://code.visualstudio.com/) with the **Infineon ModusToolbox™ for VS Code** extension v1.10.0 or later, installed from the VS Code Marketplace
* Edge Protect Security Suite v2.2.0 or later, installed using the [ModusToolbox™ Setup tool](https://softwaretools.infineon.com/tools/com.ifx.tb.tool.modustoolboxsetup)
* ModusToolbox™ Programming Tools v1.9.0 or later, installed using the [ModusToolbox™ Setup tool](https://softwaretools.infineon.com/tools/com.ifx.tb.tool.modustoolboxsetup)
* The BSP matching the kit: KIT_PSE84_EVAL_EPC2 v1.4.0 or later, or KIT_PSE84_AI v1.4.0 or later
* A serial terminal emulator such as Tera Term or PuTTY

> **Notes:**
> 	Command-line project creation instructions are also provided in [Appendix A](#appendix-a).
> 	Different tool and kit versions may require minor workflow changes.

## Prerequisites

Follow the steps outlined below:

1. Install the software and obtain the hardware listed in the [Required development tools](#required-development-tools) section

2. This document does not cover basic concepts of ModusToolbox&trade; and PSOC&trade; Edge. For an introduction to PSOC&trade;, including a getting started guide to ModusToolbox, go to: <https://www.infineon.com/product-information/psocdeveloper>

3. For PSOC&trade; Edge trainings, including beginner tutorials to advanced trainings, go to: [PSOC&trade; Edge E84 Training Collection](https://infineon-academy.csod.com/ui/lms-learner-playlist/PlaylistDetails?playlistId=8f04565f-88f4-4ca7-83b3-22e501656fbd)

## Code example: Basic secure application

### Objective

This code example guides you through signing a basic application (proj\_cm33\_s) and activating secure boot in the extended boot. When secure boot is enabled, extended boot validates the application before loading it.

This example can also use the Edge Protect bootloader code example. When the secure boot is enabled in extended boot, the edge protect bootloader is validated by the extended boot, after which the Edge Protect bootloader verifies and launches it. All projects (proj\_cm33\_s, proj\_cm33\_ns, and proj\_cm55) need to be signed for the Edge Protect bootloader to validate the image successfully.

### Description

The code example demonstrates the chain of trust and secured boot flow with “secured boot” enabled or disabled in the extended boot.

#### Chain of trust (CoT) with extended boot

The CoT with the Extended boot is described in [Figure 1](#chain-of-trust).

<div id = "chain-of-trust" class="figure-images">
<img src="assets/images/chain_of_trust_cot_with_extended_boot.png" alt="Chain of trust (CoT) with Extended Boot" style="width:550px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

#### Chain of trust (CoT) with extended boot and edge protect bootloader

The CoT with the extended boot and edge protect bootloader is described in [Figure 2](#chain-of-trust-and-edge-protect).

<div id = "chain-of-trust-and-edge-protect" class="figure-images">
<img src="assets/images/chain_of_trust_with_edge_protect_bootloader.png" alt="Chain of trust with edge protect bootloader" style="width:570px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

### Hardware diagram

| Kit                    | UART pins                              | LED pin |
| ---------------------- | -------------------------------------- | ------- |
| KIT\_PSE84\_EVAL\_EPC2 | P6\_7 (UART\_TX)  <br>P6\_5 (UART\_RX) | P16\_7  |
| KIT\_PSE84\_AI         | P6\_7 (UART\_TX)  <br>P6\_5 (UART\_RX) | P10\_7  |

<div class="figure-images">
<img src="assets/images/hardware_diagram_of_kit_pse84_eval_epc2.png" alt="Hardware diagram of KIT_PSE84_EVAL_EPC2" style="width:680px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

<div class="figure-images">
<img src="assets/images/hardware_diagram_of_kit_pse84_ai.png" alt="Hardware diagram of KIT_PSE84_AI" style="width:680px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

### Project creation

1. Follow [Appendix A](#appendix-a) to create and open an application in Visual Studio Code. Select the BSP for the user's kit and the **PSOC™ Edge Basic Secure App** inside the **Security** section

<div class="figure-images">
<img src="assets/images/Lab1_createApp.png" alt="Select the PSOC Edge Basic Secure App in Project Creator" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

2. Connect the kit's KitProg3 program/debug USB connector to the PC

3. In the ModusToolbox™ Assistant **Application** tab, select the top-level application and click **Program** to build and program it

    > **Note:** Select the top-level application, not an individual CPU project, so that all application projects are built and programmed together.

<div class="figure-images">
<img src="assets/images/Lab1_ProgramApp.png" alt="Program the application in the ModusToolbox Assistant" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

### Output

After successfully programming the device, connect a serial terminal to the kit's KitProg3 COM port and configure it for 115200 baud, 8 data bits, no parity, and 1 stop bit. Then, press the kit reset button. The terminal output shows the message, and the kit LED blinks at approximately 1 Hz. 

<div class="figure-images">
<img src="assets/images/Lab1_Output.png" alt="Terminal output" style="width:596px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

### Ownership transfer

#### Configure Edge Protect tools

Edge Protect tools are packaged with **Edge Protect Security Suite**. To run the executable in your system, ensure that the executable path is added to your environment “PATH”.

1. Open the **Environment Variables** on your system

2. Select the **Path** variable and click **Edit**. Modify the user variable rather than the system variable

    <div class="figure-images">
    <img src="assets/images/Lab1_SystemVars.png" alt="Windows Environment Variables" style="width:480px; max-width:100%; height:auto; display:block; margin:0 auto;" />
    </div>

3. Add the path pointing to the Edge Protect Tools executable. The default path on Windows is *`C:\Users\<user>\Infineon\Tools\ModusToolbox-Edge-Protect-Security-Suite-<version>\tools\edgeprotecttools\bin`*

4. Click **OK** to save the variable

5. Open a command prompt and run the following command to confirm that the version matches the version recommended in [Required development tools](#required-development-tools)

    ```bash
    edgeprotecttools version
    ```

6. If the version does not match, check whether other versions are available in the system path

    ```bash
    where edgeprotecttools
    ```

    > **Note:** If the path is modified, close and reopen the command prompt to apply the new path.

#### Determine silicon revision

Before running Edge Protect tools commands, determine whether the device has B0 or B1 silicon revision. Edge Protect tools v2.0.0 and later support B1 and default to that revision for commands with the `--target` / `-t` option. B0 devices require the additional `--rev B0` argument for those commands.

1. Query the device information. For EPC2 devices, including **KIT_PSE84_EVAL_EPC2** and **KIT_PSE84_AI**, run:

    **B0 silicon**

    ```bash
    edgeprotecttools -t pse8xs2 --rev B0 device-info
    ```

    **B1 silicon (default)**

    ```bash
    edgeprotecttools -t pse8xs2 device-info
    ```

    Locate the silicon revision field in the output and check whether it reports **Rev. B0** or **Rev. B1**.

    <div class="figure-images">
    <img src="assets/images/device-info-silicon-revision.png" alt="Device information output showing silicon revision" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />
    </div>

2. Choose the command syntax for the reported revision. Apply this rule to every subsequent Edge Protect tools command that uses `--target` / `-t`

| Silicon revision | Action required                                                                 |
| ---------------- | ------------------------------------------------------------------------------- |
| B0               | Include `--rev B0` (case-insensitive) with commands that use `--target` / `-t`  |
| B1               | No revision argument is required                                                |

 For example, initialize the tools using the appropriate command:

| Silicon revision | Command |
| --- | --- |
| B0 | `edgeprotecttools -t pse8xs2 --rev B0 init` |
| B1 | `edgeprotecttools -t pse8xs2 init` |

#### Transfer of ownership

1. In a command prompt, navigate to the application folder, replacing the example path with the folder created in Project Creator:

    ```bash
    cd C:/workspace/Security_Intro/Basic_secure_app
    ```

2. Initialize Edge Protect Tools:

    **B0 silicon**

    ```bash
    edgeprotecttools -t pse8xs2 --rev B0 init
    ```

    **B1 silicon (default)**

    ```bash
    edgeprotecttools -t pse8xs2 init
    ```

3. Configure the OpenOCD path for Edge Protect Tools, replacing `<openocd_path>` with the installed OpenOCD directory. For a default installation of ModusToolbox™ Programming Tools, the OpenOCD directory is *`C:/Infineon/Tools/ModusToolboxProgtools-<version>/openocd`*. Adjust the path for the installed version and location

    ```bash
    edgeprotecttools set-ocd --name openocd --path <openocd_path>
    ```

    > **Note:** In Windows OS, the backward slashes (\) must be changed to forward slash (/) or enclose the openocd path in quotes (“ ”) to ensure the command is executed correctly.

4. Generate one key pair (private and public keys) using edgeprotecttools by executing the following command: 

    ```bash
    edgeprotecttools create-key --key-type ECDSA-P256 --output keys/oem_private_key_0.pem keys/oem_public_key_0.pem
    ```

##### Create certificate signing request (CSR)

1. The following command generates a CSR that can be submitted to Infineon to obtain an Infineon-signed OEM certificate (OEM\_CERT). For development, the life cycle stage is set to **Development**

    **B0 silicon**

    ```bash
    edgeprotecttools -t pse8xs2 --rev B0 oem-csr --certificate-name "oem-cert" --oem "Dummy OEM" --project "Dummy Project" --project-number "1234" --public-key-0 keys/oem_public_key_0.pem --cert-type development --output packets/apps/prov_oem/oem_csr.bin --sign-key-0 keys/oem_private_key_0.pem
    ```

    **B1 silicon (default)**

    ```bash
    edgeprotecttools -t pse8xs2 oem-csr --certificate-name "oem-cert" --oem "Dummy OEM" --project "Dummy Project" --project-number "1234" --public-key-0 keys/oem_public_key_0.pem --cert-type development --output packets/apps/prov_oem/oem_csr.bin --sign-key-0 keys/oem_private_key_0.pem
    ```

##### Get the CSR signed from Infineon

1. Sign up for an Infineon Online Software Tools and Services (OSTS) account. Any developer may create an OSTS account by registering at [osts.infineon.com](https://osts.infineon.com/)

2. After registering, sign in to the OSTS account and click **Edge Protect Signing Service**

<div class="figure-images">
<img src="assets/images/open_edge_protect_signing_services.png" alt="Open Edge Protect Signing Services" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

3. Click the Upload **New Certificate Request** button

<div class="figure-images">
<img src="assets/images/create_a_new_certificate_request.png" alt="Create a new certificate request" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

4. Enter the certificate details:

5. Enter `oem` in the **Name** field, without spaces or special characters

6. Select **PSOC™ Edge E8x2/E8x3/E8x5/E8x6** as **MCU Revision**

7. Enter the description for the certificate in the **Description** field

8. Click **Drop file here or click upload** and select *`<application-directory>/packets/apps/prov_oem/oem_csr.bin`*

9. Click **Submit**

<div class="figure-images">
<img src="assets/images/enter_the_certificate_details.png" alt="Enter the certificate details" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

10. Download the signed certificate from the list of certificates under **Manage Certificate.** Creating the certificate takes a few minutes

<div class="figure-images">
<img src="assets/images/download_the_certificate.png" alt="Download the certificate" style="width:600px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

11. The certificate is downloaded in *`*_cert.bin`* format. For example, if the certificate name is “oem”, the downloaded file is *`oem_cert.bin`*. Copy the downloaded certificate to the application inside the following directory *`<application-directory>/packets/apps/prov_oem`*

##### Provision the device with user certificate and keys

1. Connect the kit to the PC if it is not already connected

2. In a command prompt, navigate to *`<application-directory>`* and execute the following command:

    **B0 silicon**

    ```bash
    edgeprotecttools -t pse8xs2 --rev B0 provision-device -p policy/policy_oem_provisioning.json --key keys/oem_private_key_0.pem --ifx-oem-cert packets/apps/prov_oem/oem_cert.bin
    ```

    **B1 silicon (default)**

    ```bash
    edgeprotecttools -t pse8xs2 provision-device -p policy/policy_oem_provisioning.json --key keys/oem_private_key_0.pem --ifx-oem-cert packets/apps/prov_oem/oem_cert.bin
    ```

    > **Note:** The `--ifx-oem-cert` parameter is required to change keys and the certificate or replace the Extended Boot image. It can be omitted when changing only the OEM policy configuration.

3. Verify in the logs that provisioning completed successfully

<div class="figure-images">
<img src="assets/images/successful_provisioning_passed_outcome.png" alt="Successful provisioning passed outcome" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>
 
> **Note:** If the PROVISIONING PASSED banner is absent and “ERROR: Unable to read current LCS value” appears, run the command again.

### Enable Secure boot in Extended boot

1. Edit *`<application-directory>/policy/policy_oem_provisioning.json`*, set the `secure_boot` parameter's `value` to `true`, and save the file

<div class="figure-images">
<img src="assets/images/enabling_secure_boot_in_policy.png" alt="Enabling secure boot in policy" style="width:479px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

2. In the command prompt, navigate to *`<application-directory>`* and execute the following command to provision the device with the updated policy:

    **B0 silicon**

    ```bash
    edgeprotecttools -t pse8xs2 --rev B0 provision-device -p policy/policy_oem_provisioning.json --key keys/oem_private_key_0.pem
    ```

    **B1 silicon (default)**

    ```bash
    edgeprotecttools -t pse8xs2 provision-device -p policy/policy_oem_provisioning.json --key keys/oem_private_key_0.pem
    ```

3. Reset the kit and observe that the application does not execute

    > **Note:** At this stage, the secure boot is enabled in extended boot. The application does not boot after reset because it is not signed. Follow the steps below to enable post-build signing of the CM33 S image in the code example. After programming the signed CM33 secure image, extended boot can verify its signature and boot the application.

### Enable signing of the first user application (CM33 secure project)

1. In the ModusToolbox™ Basic Secure App code example, double-click on the *`common.mk`* file under the top-level directory to open it for editing

<div class="figure-images">
<img src="assets/images/open_common_mk_in_the_application.png" alt="Open common.mk in the application" style="width:539px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

2. Set `COMBINE_SIGN_JSON` to *`configs/secure_boot_with_extended_boot.json`* and save *`common.mk`*. The signing configuration references the private key generated earlier

<div class="figure-images">
<img src="assets/images/edit_the_json_file_path_in_common_mk_file.png" alt="Edit the JSON file path in common.mk file" style="width:600px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

3. In the **ModusToolbox™ Assistant** application tab, select the top-level application and click **Program** to rebuild and program it

4. Check the terminal output to verify that the application has booted successfully

### Conclusion

In this exercise, the following are completed:

* Generated keys and a certificate
* Transferred device ownership
* Enabled ‘secure boot’ in Extended Boot
* Launched a verified application

> **Note:** (Try it yourself) Use wrong keys to sign the application and test whether the application boots.

### Challenges

Change the start address of the secure project (proj\_cm33\_s) to start from `0x70200000`.

**Suggestions**

* Modify the start address in the extended boot policy file
* Use Memory configurator to customize the memory map
* Verify that the signing configuration uses the updated secure application address

### Solution

1. Open the policy file and update the `oem_alt_app_address` in the extended boot policy to `0x70200000`

<div class="figure-images">
<img src="assets/images/change_oem_alt_app_address_in_policy_file.png" alt="Change oem_alt_app_address in policy file" style="width:680px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

2. Provision the device with the updated policy file:

    **B0 silicon**

    ```bash
    edgeprotecttools -t pse8xs2 --rev B0 provision-device -p policy/policy_oem_provisioning.json --key keys/oem_private_key_0.pem
    ```

    **B1 silicon (default)**

    ```bash
    edgeprotecttools -t pse8xs2 provision-device -p policy/policy_oem_provisioning.json --key keys/oem_private_key_0.pem
    ```

3. Reset the kit and observe that the application does not execute. After provisioning, the extended boot will look for a valid user application at the address `0x70200000`

4. Open **Device Configurator** by clicking **Configure Device** in the **ModusToolbox™ Assistant** Application tab, or run `make device-configurator` from the application directory

<div class="figure-images">
<img src="assets/images/open_the_device_configurator.png" alt="Open the Device Configurator" style="width:609px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

5. In device configurator, open the **Memory** tab, and double-click the **m33s\_nvm** region inside **Serial Memory Interface block 0, memory 1**

<div class="figure-images">
<img src="assets/images/select_memory_region_in_memory_configurator.png" alt="Select memory region in memory configurator" style="width:900px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

6. Set the memory region start offset to `0x00200000` and adjust the image size to `0x00100000` so that it does not overlap with the next section. Then, click **OK**

<div class="figure-images">
<img src="assets/images/adjust_memory_offset_and_size.png" alt="Adjust memory offset and size" style="width:608px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

7. Save the changes (Ctrl+S) in **Device Configurator** to regenerate files, then close the tool

8. If the cm33\_s application contains veneer files, remove them. This is required because the address of the secure project was modified after the last build

<div class="figure-images">
<img src="assets/images/remove_veneer_files_from_cm33_s.png" alt="Remove veneer files from cm33_s" style="width:350px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

9. Build and run the application. Verify that the application executes again

### <span id="_Revert_to_default"></span>Revert to default configuration

The changes made during this training may affect the default behavior of other code examples. Revert the changes unless you intend to continue using a provisioned device or a custom boot address.

1. In *`policy/policy_oem_provisioning.json`*, set `secure_boot` to `false`

<div class="figure-images">
<img src="assets/images/disabling_secure_boot.png" alt="Disabling secure boot" style="width:624px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

2. Set `oem_alt_app_address` to its default value, `0x70100000`

<div class="figure-images">
<img src="assets/images/revert_oem_alt_app_address.png" alt="Revert oem_alt_app_address" style="width:547px; max-width:100%; height:auto; display:block; margin:0 auto;" />
</div>

3. Revert any other policy changes made during the training and save the policy file

4. Provision the device using the private key created during ownership transfer:

    **B0 silicon**

    ```bash
    edgeprotecttools -t pse8xs2 --rev B0 provision-device -p policy/policy_oem_provisioning.json --key keys/oem_private_key_0.pem
    ```

    **B1 silicon (default)**

    ```bash
    edgeprotecttools -t pse8xs2 provision-device -p policy/policy_oem_provisioning.json --key keys/oem_private_key_0.pem
    ```

5. If the challenge is completed, restore the original memory configuration or create a new copy of the Basic Secure App. Rebuild and program an application at the default address to verify that it starts

> **Note:** This procedure restores the changed policy settings, not the original ownership or keys. Retain the provisioned private key for future authenticated changes.

#### Optional factory reset

To restore the device to its factory state instead of only reverting the policy settings, optionally perform a factory reset using Edge Protect Tools v2.2.0. This is not required for the policy-only procedure above.

> **Warning:** A factory reset is a destructive operation, not a normal reboot. Back up any device data you need and retain your local keys and certificates before proceeding.

Connect the kit's KitProg3 program/debug USB connector to the PC. From the application directory, run the command matching the device's silicon revision:

**B0 silicon**

```bash
edgeprotecttools -t pse8xs2 --rev B0 factory-reset
```

**B1 silicon (default)**

```bash
edgeprotecttools -t pse8xs2 factory-reset
```

Check the logs to confirm that the factory reset completed successfully. If you repeat the secure application training, perform the ownership transfer and provisioning steps again.

<a id="appendix-a"></a>

## Appendix A: Creating a PSOC&trade; Edge application in ModusToolbox&trade;

The following steps show how to create a new project for PSOC&trade; Edge in ModusToolbox&trade;, using either Visual Studio Code (VS Code) or the command-line interface (CLI).

### Creating an application using VS code

This appendix describes how to create and open a PSOC&trade; Edge "Hello World" application using ModusToolbox&trade; and Visual Studio Code.

1. Open **ModusToolbox&trade; Dashboard**. Select **Microsoft Visual Studio Code** as the target IDE, then launch **Project Creator**. If ModusToolbox&trade; or Visual Studio Code is not installed, see the [Required development tools](#required-development-tools) section

<img src="assets/images/MTB_Dashboard.png" alt="ModusToolbox&trade; Dashboard" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />

2. Choose the PSOC&trade; Edge BSP that matches your kit: **KIT_PSE84_EVAL_EPC2** or **KIT_PSE84_AI**. Then, click **Next**
<img src="assets/images/image_a1001.png" alt="Project Creator start screen" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />

3. Select a **path** for your project, ensure that **target IDE** is Microsoft Visual Studio Code, and then select the **Hello World** project under the **Getting Started** section
	Optionally, rename the project and click **Create**

    > **Note:** Windows has a 260-character path length limit. A long workspace path and/or a long project name may cause build issues when creating some applications.

<img src="assets/images/image_a1002.png" alt="Project Creator target and template selection" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />

4. After project generation completes, open the generated workspace in Visual Studio Code by opening the `.code-workspace` file created in the project folder

    > **Note:** Trust the workspace when prompted so the **ModusToolbox™ for VS Code** extension can run.

<img src="assets/images/VSC_open1.png" alt="Open generated project in VS Code" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />

5. The project is imported, and its files appear in Visual Studio Code. The **ModusToolbox&trade; for VS Code extension** can be used to build and program the project

    > **Note:** The **ModusToolbox&trade; for VS Code extension** might show some warnings. Click the corresponding buttons to fix the configuration issues.

<img src="assets/images/VSC_open2.png" alt="Verify project in VS Code" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />

### Creating an application using the CLI

ModusToolbox™ also includes a `project-creator-cli` tool so you can create applications without a GUI, or automate project creation in scripts.

> **Note:** On Windows, run CLI commands from the `modus-shell` terminal included with the ModusToolbox™ installation, instead of a standard Windows command-line application. This shell provides access to all ModusToolbox™ tools. On Linux and macOS, you can use any terminal application.

1. Open a `modus-shell` (Windows) or terminal (Linux/macOS) window, and navigate to the folder where you want to create the application

2. Run the following command to list the available code examples for the **KIT_PSE84_EVAL_EPC2** BSP

    ```bash
    project-creator-cli --list-apps KIT_PSE84_EVAL_EPC2
    ```

    Or, use the following command for the **KIT_PSE84_AI** BSP:

    ```bash
    project-creator-cli --list-apps KIT_PSE84_AI
    ```

3. Run the following command to create the **PSOC™ Edge Hello World** application for the EVK:

    ```bash
    project-creator-cli --board-id KIT_PSE84_EVAL_EPC2 --app-id mtb-example-psoc-edge-hello-world --user-app-name PSOC_Edge_Hello_World
    ```

    Or, for the AI kit:

    ```bash
    project-creator-cli --board-id KIT_PSE84_AI --app-id mtb-example-psoc-edge-hello-world --user-app-name PSOC_Edge_AI_Hello_World
    ```
4. User can build, program, and launch other ModusToolbox&trade; tools directly from the `modus-shell` or terminal, for example `make build`, `make program`, `make device-configurator`, and `make library-manager`.
	Go to [ModusToolbox™ user guide](https://www.infineon.com/modustoolboxuserguide) for more information
<a id="appendix-b"></a>

## Appendix B: KIT_PSE84_EVAL details

### KIT_PSE84_EVAL_EPC2 details

<img src="assets/images/image_039.png" alt="KIT_PSE84_EVAL board overview" style="width:760px; max-width:100%; height:auto; display:block; margin:0 auto;" />

| No. | Item | No. | Item |
| ---: | --- | ---: | --- |
| 1 | Baseboard power LED (D1) | 26 | 3-axis magnetometer (U4) |
| 2 | KitProg3 program/debug USB-C connector (J8) | 27 | Raspberry Pi-compatible display capacitive touch connector (J41)** |
| 3 | PSOC&trade; 5LP-based KitProg3 programmer and debugger (CY8C5868LTI-LP039, U2) | 28 | Linear potentiometer (R34) |
| 4 | Reset button (SW1) | 29 | Analog microphones (IM73A135V01XTSA1 - U36, U37)** |
| 5 | KitProg3 status LED (D2) | 30 | User LEDs (D3, D4, D5) |
| 6 | PSOC&trade; Edge E84 MCU ETM/JTAG debug and trace header (J15) | 31 | Thermistor (TH1) |
| 7 | PSOC&trade; Edge E84 MCU 10-pin SWD/JTAG program and debug header (J16) | 32 | CAPSENSE&trade; buttons and slider (CSB1, CSB2, CSS1) |
| 8 | Alternative serial interface configuration headers (J20, J21) | 33 | BOOT configuration switch (SW6) |
| 9 | PSOC&trade; Edge E84 MCU USB host Type-A connector (J27) | 34 | Proximity sense connector (J19) |
| 10 | USB-C power delivery (PD) fault LED (D6) | 35 | I/O headers compatible with Arduino UNO R3 (J2, J3, J4) |
| 11 | Custom display capacitive touch panel connector (J37)** | 36 | Alternative serial interface I/O header (J14)* |
| 12 | PSOC&trade; Edge E84 MCU USB-C connector (J30) | 37 | Power header compatible with Arduino UNO R3 (J1) |
| 13 | External power supply VIN connector (J31) | 38 | PSOC&trade; Edge E84 MCU expansion I/O headers (J6, J7, J40)* |
| 14 | PSOC&trade; Edge E84 MCU user buttons (SW2, SW4) | 39 | MicroSD card holder (J35)** |
| 15 | M.2 (B-key) memory interface connector (J29) | 40 | Infineon's Shield2Go interface headers (J10, J12)* |
| 16 | 128 Mb Octal-SPI HYPERRAM&trade; (S70KS1283GABHI020, U12)*** | 41 | PDM microphones (IM72D128V01XTMA1 - U7, U8)** |
| 17 | Processor System on Module (SoM) 260-pin SODIMM connector (J28) | 42 | mikroBUS compatible headers by Mikroelektronika (J9, J17)* |
| 18 | CYW55513 tri-band (Wi-Fi & Bluetooth&reg;) combo radio (U3) section | 43 | Extended I2S header (J11)* |
| 19 | Processor System on Module (SoM) power LED (D3) | 44 | 6-axis accelerometer and gyroscope IMU (U5) |
| 20 | 1 Gb Octal-SPI NOR flash (S28HS01GTGZBH1030, U10)*** | 45 | M.2 (E-key) radio interface connector (J13) |
| 21 | 128-Mb Quad-SPI NOR flash (S25FS128SAGMFB100, U11) | 46 | PSOC&trade; Edge E84 MCU power selection/monitoring headers (J18, J22, J23, J24, J25, J26) |
| 22 | MIPI-DSI custom display connector (J38)** | 47 | Headphone connector (J34)* |
| 23 | PSOC&trade; Edge E84 MCU (PSE846GPS2DBZC4A, U1) | 48 | Speaker (ACC6) |
| 24 | PSOC&trade; 4000T CAPSENSE&trade; co-processor (U9)*** | 49 | RJ45 Ethernet MagJack connector (J5)* |
| 25 | Raspberry Pi-compatible MIPI-DSI display connector (J39)** | 50 | KitProg3 programming mode selection button (SW3) |

\*Footprint only, not populated on the board

\*\*Component at the bottom side of the baseboard

\*\*\*Component at the bottom side of the SoM

<a id="appendix-c"></a>

## Appendix C: KIT_PSE84_AI details

### KIT_PSE84_AI details

<img src="assets/images/image_002.png" alt="PSOC Edge AI kit top and bottom views" style="width:631px; max-width:100%; height:auto; display:block; margin:0 auto;" />

| No. | Item | No. | Item |
| ---: | --- | ---: | --- |
| 1 | PSOC&trade; Edge E84 USB-C device/host connector (J2) | 17 | Raspberry Pi compatible MIPI-DSI display connector (J10) |
| 2 | PSOC&trade; Edge E84 MCU user button (SW1) | 18 | PSOC™ Edge E84 MCU 10-pin SWD/JTAG program and debug header (J4)* |
| 3 | PSOC&trade; Edge E84 USB-C host/device mode indication LEDs (D11, D14) | 19 | 128-Mbit Octal-SPI HYPERRAM™ (S70KS1283GABHI020, U3) |
| 4 | KitProg3 program/debug USB-C connector (J1) | 20 | 3.3 V supported I/O expansion header (J14)* |
| 5 | KitProg3 status LED (LED4) | 21 | Battery input connector (J3)* |
| 6 | 6-axis IMU, Bosch Sensortec (BMI270, U18) | 22 | Power LED (LED5) |
| 7 | User LEDs (LED1, LED2, LED3) | 23 | XENSIV&trade; digital MEMS microphones (IM73D122V01, U7, U8)** |
| 8 | Humidity and temperature sensor, Sensirion (SHT40-AD1B-R2, U22) | 24 | Speaker connector output (J8)* |
| 9 | XENSIV&trade; 60 GHz RADAR sensor (BGT60TR13C, U5) | 25 | Audio DAC and amplifier (U28)** |
| 10 | XENSIV&trade; digital barometric pressure sensor with built-in temperature sensor (DPS368, U6) | 26 | 512 Mb Quad-SPI NOR flash (S25HS512TFABHI013, U4)** |
| 11 | PSOC&trade; Edge E84 MCU reset button (SW2) | 27 | Analog microphones (IM73A135V01XTSA1, U9, U10)** |
| 12 | 3-axis magnetometer, Bosch Sensortec (BMM350, U20) | 28 | Display power and capacitive touch I2C connector (J16)* |
| 13 | PSOC&trade; Edge E84 MCU (PSE846GPS2DBZC4A, U1) | 29 | I2C interface (J7)* |
| 14 | Expansion I/O headers (J5)* | 30 | Analog I/O interface header (J17)* |
| 15 | CYW55513-based Murata Type 2FY radio module (LBEE5HY2FY, U25) | 31 | KitProg3 (PSOC&trade; 5LP) programmer and debugger (CY8C5868LTI-LP039, U2) |
| 16 | Wi-Fi/Bluetooth&reg; antenna (ANT1) | 32 | KitProg3 programming mode selection button (SW3)** |

\*Footprint only, not populated on the board

\*\*Component at the bottom side of the board

## Revision history

<table><thead><tr><th><p>Document revision</p></th><th><p>Date</p></th><th><p>Description of changes</p></th></tr></thead><tbody><tr><td><p>**</p></td><td><p>2025-11-14</p></td><td><p>Initial release</p></td></tr><tr><td><p>*A</p></td><td><p>2026-02-16</p></td><td><p>Fixed list of components for <a href="#appendix-b">PSOC&trade; Edge EVK details</a>.</p><p>Updated section <a href="#_Revert_to_default">Revert to default configuration</a>.</p></td></tr><tr><td><p>*B</p></td><td><p>2026-06-04</p></td><td><p>Added the KIT_PSE84_AI details.</p></td></tr><tr><td><p>*C</p></td><td><p>2026-07-18</p></td><td><p>Added information to determine the silicon revision before using the Edge Protect Tools commands.</p></td></tr><tr><td><p>*D</p></td><td><p>2026-12-06</p></td><td><p>Converted the training manual to Markdown and published the MkDocs site.</p><p>Updated tool versions.</p><p>Updated instructions to use VS Code.</p></td></tr></tbody></table>

## Disclaimer
All referenced product or service names and trademarks are the property of their respective owners.

The Bluetooth® word mark and logos are registered trademarks owned by Bluetooth SIG, Inc., and any use of such marks by Infineon is under license.

PSOC™, formerly known as PSoC™, is a trademark of Infineon Technologies. Any references to PSoC™ in this document or others shall be deemed to refer to PSOC™.

---------------------------------------------------------

(c) 2026, Infineon Technologies AG, or an affiliate of Infineon Technologies AG. All rights reserved.
This software, associated documentation and materials ("Software") is owned by Infineon Technologies AG or one of its affiliates ("Infineon") and is protected by and subject to worldwide patent protection, worldwide copyright laws, and international treaty provisions. Therefore, you may use this Software only as provided in the license agreement accompanying the software package from which you obtained this Software. If no license agreement applies, then any use, reproduction, modification, translation, or compilation of this Software is prohibited without the express written permission of Infineon.
<br>
Disclaimer: UNLESS OTHERWISE EXPRESSLY AGREED WITH INFINEON, THIS SOFTWARE IS PROVIDED AS-IS, WITH NO WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, ALL WARRANTIES OF NON-INFRINGEMENT OF THIRD-PARTY RIGHTS AND IMPLIED WARRANTIES SUCH AS WARRANTIES OF FITNESS FOR A SPECIFIC USE/PURPOSE OR MERCHANTABILITY. Infineon reserves the right to make changes to the Software without notice. You are responsible for properly designing, programming, and testing the functionality and safety of your intended application of the Software, as well as complying with any legal requirements related to its use. Infineon does not guarantee that the Software will be free from intrusion, data theft or loss, or other breaches ("Security Breaches"), and Infineon shall have no liability arising out of any Security Breaches. Unless otherwise explicitly approved by Infineon, the Software may not be used in any application where a failure of the Product or any consequences of the use thereof can reasonably be expected to result in personal injury.
