# Attest Intel TDX-based Confidential VMs on OpenStack

!!! note
    CanaryBit is the [solo contributor](https://blueprints.launchpad.net/nova/+spec/intel-tdx-libvirt-support) to Intel TDX support enablement in Openstack 2026.2 (Hibiscus).

## Requirements

- [Openstack 2026.2 (Hibisus)](https://docs.openstack.org/nova/2026.2/admin/tdx.html), or later
- Intel Trust Domain Extension (Intel TDX) 5th gen "Emerald Rapids", or later
- Confidential Computing capability enabled in the [host BIOS](/requirements/host/#intel-tdx)
- A CanaryBit account

## Introduction
[Confidential Computing]() enables data protection data in use. It does this with a hardware-based Trusted Execution Environment (TEE) built into the processor, which keeps a workload’s memory and execution state isolated from everything else on the system.
The result is a different trust model: rather than trusting the infrastructure operator to behave, you trust the silicon and verify it! 

[Intel Trust Domain Extensions (Intel TDX)]() technology provides a hardware-based Trusted Execution Environment (TEE) that deploys isolated virtual machines - termed Trust Domains (TDs) - preventing read/write access from the hypervisor, host OS, and privileged host administrators. 

[OpenStack]() is an open-source cloud platform that turns pools of compute, storage, and networking hardware into a self-service cloud, managed through APIs and a dashboard. It is built from a family of cooperating services, each responsible for one slice of the infrastructure, which together let an organization run its own cloud on its own machines.

This guide describes how CanaryBit solutions allow end-users to create and verify security and privacy of a Confidential Computing based environment deployed on Openstack and Intel TDX hardware. 
Through [CanaryBit Inspector](/products/inspector.md) Remote Attestation mechanism, a workload can cryptographically prove that it is running on genuine TEE hardware (e.g. Intel TDX), in an expected configuration.

<br>![OpenStack Intel TDX Architecture Overview](/img/openstack-intel-tdx-architecture.svg)

## The relevant Openstack components

Upon a deployment of the required Openstack version, the following components provide support for Confidential Computing. 

### Controller

The _Controller_ is the brain on the entire deployment and outside communication goes via it. Internal APIs are then used to communicate with the _Compute_ nodes that actually enable the creation of compute resources. 

### Compute Node

The _Compute_ node in itself consists of a handful of components. With every Compute node deployment of OpenStack comes the main driver Libvirt, which in turn comes with QEMU which both depend on the Kernel Virtual Machine (KVM) from the Linux Kernel. This is the core virtualization stack that is leveraged and what actually creates the instance. 

!!! note 
    The life cycle management of these instances can be managed by [OpenStack API]() or [CanaryBit Tower]().

#### Trust Domain launch with Nova

[Nova](https://docs.openstack.org/nova/2026.2/admin/tdx.html), the Openstack compute service, creates and orchestrates instances across a wide range of platforms. It hands the hands-on work to Libvirt, which creates and manages resources. Libvirt in turn drives QEMU, which emulates the interfaces a guest expects, and QEMU relies on the Linux kernel’s KVM as the hypervisor underneath. OpenStack weaves these layers into a fully managed cloud service, one that can stretch across far more machines than a typical standalone deployment.

<br>![OpenStack Virtualisation Stack](/img/openstack-stack-simple.png)

From Openstack 2026.2 (Hibiscus), Nova has the new capability to **launch and manage Trust Domains (TDs)**.

!!! success "Checklist"

    As an **Openstack operator**, the following _default_ configuration is required:

    1. Enable `host-passthrough` in Nova config: 

    ```
    [libvirt]
    cpu_mode = host-passthrough
    ```

    2. Create a new TDX VM flavor with memory encryption enabled:

    ```
    hw:mem_encryption=true 
    hw:mem_encryption_model=intel-tdx
    ```

    3. Create an OS image with the following required params:

    ```commandline
    hw_mem_encryption=true              // TBC
    hw_mem_encryption_model=intel-tdx   // TBC
    hw_firmware_stateless=True
    hw_video_model=none 
    ```

    Follow the official Openstack documentation on [how-to](https://docs.openstack.org/nova/latest/admin/tdx.html#configuring-a-flavor-or-image).

#### Intel Quote Generation Service (QGS)

In addition to the regular deployment of an OpenStack Compute node the [Intel Quote Generation Service (QGS)](https://cc-enabling.trustedservices.intel.com/intel-tdx-enabling-guide/05/host_os_setup/#install-qgs){target=_blank} is required. The service runs on the host and communicates with the hardware and the [Intel Provisioning Certification Service (PCS)]() for Quote generation, used for remote attestation.

!!! success "Checklist"

    As an **Openstack operator**, follow the [official documentation to install the Intel QGS]() on every Openstack Compute node where Trust Domains will be launched.

### Limitations

For information about the current limitations, please read the official [Openstack Nova project documentation](https://docs.openstack.org/nova/latest/admin/tdx.html#limitations){target=_blank}.

## Automated CVM deployment with CanaryBit Tower

A Confidential VM instance can be **automatically** created & attested with [CanaryBit Tower](/products/tower) instead of the **standard** Openstack CLI procedure.

!!! note    
    In this workflow we assume that a TDX VM Flavor named `tdx.osimage` and an OS image named `tdx.flavor` have been created following the [Operator checklist](#trusted-domain-orchestration)

CanaryBit Tower is an infrastructure-agnostic CVM orchestrator that builds on Terraform modules to provide Infrastructure as Code (IaC) capabilities for the creation of Truested Execution Environments (TEEs).
It communicates with the infrastructure provider APIs to create a Confidential VM instance backed by hardware with Confidential Computing capability. 

!!! example
    ``` 
    // =====================
    //  Confidential VM (CVM)
    // =====================
    
    module "confidential-vm" {
      ...
      
      cb_username = var.cb_username
      cb_password = var.cb_password
    
      // Confidential VM
      count             = var.n_of_cvm
      cvm_name          = "demo-cvm-${count.index}"
      cvm_network       = "private"
      cvm_image_id      = <IMAGE_ID>   // "tdx.osimage" OS Image ID
      cvm_flavor_id     = <FLAVOR_ID>  // "tdx.flavor" Flavor ID
      cvm_platform = {
        cpu = "tdx"
      }
    
      remote_attestation = {
        custom_policy_file = "./my-policy.rego"
        frequency = "daily"
      }
    
      external_network = "public"
    }
    ```

Once CanaryBit Tower configuration is applied, it:

1. validates the Confidential VM configuration specification;
2. performs the necessary API calls to OpenStack and instructs the _Controller_ to provision and control the new instance;
3. automatically injects an auditable _cloud-init_ configuration with the necessary CVM requirements for remote attestation, such as software updates, installation of the **CanaryBit Inspector client** (see ["The Attester client"](#the-attester-client) Section), configuration for **recurrent attestations**, and more.

In a few minutes, the Confidential VM is created and validated by CanaryBit Inspector.

## Extended Attestation with CanaryBit Inspector

Remote attestation follows two steps: _attest_ + _verify_.

CanaryBit Inspector is what facilitates these two steps and **extends the verification steps** to the entire technology stack defining your system, from the hardware to the application layer. 

### The Attester client

The first part is when evidence is gathered from the hardware. 
This is where the hardware provides a cryptographically valid report of its state including hardware keys that prove the origin and authenticity of the environment; this is what builds the hardware root of trust. For Intel TDX the validation goes via the Intel Quote Generation Service (Intel QGS) which communicates with the hardware to create the evidence and additionally adds the _quote_ needed for it to be remotely verified. This is done by communicating from the instance over an _unix_ socket. 

The second part is when additional metadata is collected from the instance to further build on the hardware root of trust.
This additional data can then be used to determine if the correct configuration was applied, what hypervisor it is running on, what operating system is running, what IP it has and so on.

In conclusion, CanaryBit Inspector client (_Attester_) gathers **both the hardware evidence and additional metadata** and sends it over to CanaryBit Inspector server (_Verifier_) for final verification. 

### The Verifier server

Once CanaryBit Inspector _Verifier_ server gets the quote generated by the _Attester_, it verifies it by checking: 

1. Nonce
2. Quote
3. Verifier policy (default or custom)
4. Custom policy (if set)
5. **TODO: INSERT checks here**. 
2. ...

At the end of the verification, Inspector confirms with cryptographic proof that the environment is in fact an authentic Intel TDX deployment and thus the **confidentiality and integrity guarantees hold over time**.

The final results of the extended verification are then stored in a database and the detailed reports are presented to the end-user via the Inspector dashboard.

### The Dashboard

Through its dashboard, it further improves the integrity and hardening of the environment by enabling **vulnerability scanning**, rooted in the same trust given by Intel TDX. 

It enables fine-grained auditing of the deployments which can be used to **enforce compliance and custom policies**. 

All in all it gives the assurance that a deployed instance is in the desired configuration and state that cannot be tampered with.

## Deployment Model and Compliance  

CanaryBit Inspector **can be deployed in different ways**: 

- under the OpenStack provider control, as part the OpenStack deployment;
- locally, under your control, alongside the CVM instance;
- remotely, under your own control (recommended)

As long as the instance can communicate with it, there are no technical limitations despite architectural requirements. 

However, the deployment model has an impact on the regulatory and compliance aspects that need to be considered when deploying TEEs for sensitive data analysis.

!!! tip "EU Regulations & Compliance"

    CanaryBit went through a legal regulatory sandbox with Swedish Authority for Data Protection (IMY). The [published final report](https://www.imy.se/en/publications/betrodda-exekveringsmiljoer-for-uppkopplade-fordon/) highlighted that the Verifier (CanaryBit Inspector) used for the remote attestation must be owned - or at least trusted - by the same party that deploys the instance, thus separating it from the infrastructure provider.

## Use Cases

Once deployed and attested, a CVM instance is confirmed to use memory encryption backed by Intel TDX, and evidence of it is available through CanaryBit Inspector. 

Sensitive data can then be processed, and proprietary algorithms or AI models can be used inside the instance without concerns of the infrastructure provider getting access to it. 

In this model, the OpenStack-based cloud provider becomes the untrusted compute provider, with trust required only between the hardware provider (Intel) and the end-user controlling the (extended) Remote Attestation mechanisms (CanaryBit Inspector)

**Ensurances backed by Intel TDX hardware encryption and constantly verified by CanaryBit Inspector!**

## Want to know more?

Contact us at [hi@canarybit.eu](mailto:hi@canarybit.eu)