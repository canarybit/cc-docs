# Attest Intel TDX-based Confidential VMs on OpenStack

!!! note
    CanaryBit is the [main contributor](https://blueprints.launchpad.net/nova/+spec/intel-tdx-libvirt-support){target=_blank} to Intel TDX support enablement in OpenStack 2026.2 (Hibiscus).

## Requirements

- [OpenStack 2026.2 (Hibisus)](https://docs.openstack.org/nova/2026.2/admin/tdx.html){target=_blank}, or later
- Intel Trust Domain Extension (Intel TDX) 5th gen "Emerald Rapids", or later
- Confidential Computing capability enabled in the [host BIOS](/requirements/host/#intel-tdx)
- Intel TDX platform registration ([How-to](https://cc-enabling.trustedservices.intel.com/intel-tdx-enabling-guide/02/infrastructure_setup/#platform-registration))
- A CanaryBit account ([Register here](https://www.canarybit.eu/contact/))

## Introduction
[Confidential Computing](https://www.canarybit.eu/what-is-confidential-computing/){target=_blank} enables data protection data in use. It does this with a hardware-based Trusted Execution Environment (TEE) built into the processor, which keeps a workload’s memory and execution state isolated from everything else on the system.
The result is a different trust model: rather than trusting the infrastructure operator to behave, you trust the silicon and verify it! 

[Intel Trust Domain Extensions (Intel TDX)](https://www.intel.com/content/www/us/en/products/details/processors/xeon/features/trust-domain-extensions.html){target=_blank} technology provides a hardware-based Trusted Execution Environment (TEE) that deploys isolated virtual machines - termed Trust Domains (TDs) - preventing read/write access from the hypervisor, host OS, and privileged host administrators. 

[OpenStack](https://www.openstack.org) is an open-source cloud platform that turns pools of compute, storage, and networking hardware into a self-service cloud, managed through APIs and a dashboard. It is built from a family of cooperating services, each responsible for one slice of the infrastructure, which together let an organization run its own cloud on its own machines.

This guide describes how CanaryBit solutions allow end-users to create and verify security and privacy of a Confidential Computing based environment deployed on OpenStack and Intel TDX hardware. 
Through [CanaryBit Inspector](/products/inspector.md){target=_blank} Remote Attestation mechanism, a workload can cryptographically prove that it is running on genuine TEE hardware (e.g. Intel TDX), in an expected configuration.

<br>![OpenStack Intel TDX Architecture Overview](/img/inspector-openstack-intel-tdx-architecture.png)

## The relevant OpenStack components

Upon a deployment of the required OpenStack version, the following components provide support for Confidential Computing. 

### Controller

The _Controller_ is the brain on the entire deployment and outside communication goes via it. Internal APIs are then used to communicate with the _Compute_ nodes that actually enable the creation of compute resources. 

### Compute Node

The _Compute_ node in itself consists of a handful of components. With every Compute node deployment of OpenStack comes the main driver Libvirt, which in turn comes with QEMU which both depend on the Kernel Virtual Machine (KVM) from the Linux Kernel. This is the core virtualization stack that is leveraged and what actually creates the VM instance. 

!!! note 
    Instance life cycle management can be managed by [CanaryBit Tower](/products/tower) or [OpenStack API](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/compute/v2/index.html){target=_blank}.

#### Trust Domain launch with Nova

[Nova](https://docs.openstack.org/nova/2026.2/admin/tdx.html){target=_blank}, the OpenStack compute service, creates and orchestrates instances across a wide range of platforms. It hands the hands-on work to Libvirt, which creates and manages resources. Libvirt in turn drives QEMU, which emulates the interfaces a guest expects, and QEMU relies on the Linux kernel’s KVM as the hypervisor underneath. OpenStack weaves these layers into a fully managed cloud service, one that can stretch across far more machines than a typical standalone deployment.

<br>![OpenStack Virtualisation Stack](/img/openstack-stack-simple.png)

From OpenStack 2026.2 (Hibiscus), Nova has the new capability to **launch and manage Trust Domains (TDs)**.

!!! success "Checklist"

    As an **OpenStack operator**, the following _default_ configuration is required:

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
    hw_mem_encryption=true
    hw_mem_encryption_model=intel-tdx
    hw_firmware_type=uefi
    hw_machine_type=q35
    hw_firmware_stateless=True
    hw_video_model=none 
    ```

    For alternative configurations, follow the official OpenStack documentation on [how-to](https://docs.openstack.org/nova/latest/admin/tdx.html#configuring-a-flavor-or-image).

#### Intel Quote Generation Service (QGS)

In addition to the regular deployment of an OpenStack Compute node the [Intel Quote Generation Service (QGS)](https://cc-enabling.trustedservices.intel.com/intel-tdx-enabling-guide/02/infrastructure_setup/#intel-tdx-quote-generation-and-quote-verification-collateral){target=_blank} is required. The service runs on the host and communicates with the hardware and the [Intel Provisioning Certification Service (PCS)](https://api.portal.trustedservices.intel.com/provisioning-certification){target=_blank} for Quote generation, used for remote attestation.

!!! note

    Intel PCS **enforces rate limiting** on all requests. 

    For a **production-ready deployment**, the [Intel Provisioning Certification Caching Service (PCCS) must be deployed](https://cc-enabling.trustedservices.intel.com/intel-tdx-enabling-guide/02/infrastructure_setup/#provisioning-certificate-caching-service-pccs) on the infrastructure provider side whilst [CanaryBit Inspector Caching Service (CBCS)](/products/inspector) is part of CanaryBit Inspector deployment. 
    However, the Intel Provisioning Certification Caching Service (PCCS) doesn't need necessarely to be deployed on the infrastructure provider side. It can deployed anywhere as long as the QGS has access to it.

!!! success "Checklist"

    As an **OpenStack operator**, follow the [official documentation to install the Intel QGS](https://cc-enabling.trustedservices.intel.com/intel-tdx-enabling-guide/05/host_os_setup/#install-qgs){target=_blank} on every OpenStack Compute node where Trust Domains will be launched. QGS must point to an Intel PCCS instance.

### Limitations

For information about the current limitations, please read the official [OpenStack Nova project documentation](https://docs.openstack.org/nova/latest/admin/tdx.html#limitations){target=_blank}.

## Automated CVM deployment with CanaryBit Tower

!!! success "Checklist"
    As an **end user** - independently of your preferred CVM deployment approach - an **Intel TDX-specific VM Flavor and OS image must be available to you**. If not, please contact your Cloud provider and ask to configure them using the steps described in the [checklist for the OpenStack Operator](#trust-domain-launch-with-nova) .

A Confidential VM instance can be **automatically** created & attested with [CanaryBit Tower](/products/tower) instead of using the OpenStack CLI [standard](https://docs.openstack.org/python-openstackclient/yoga/cli/command-objects/server.html#server-create){target=_blank} approach.

CanaryBit Tower is an infrastructure-agnostic CVM orchestrator that builds on Terraform modules to provide Infrastructure as Code (IaC) capabilities for the creation of Truested Execution Environments (TEEs).
It communicates with the infrastructure provider APIs to create a Confidential VM instance backed by hardware with Confidential Computing capability. 

!!! example "Example - CanaryBit Tower Module"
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
      cvm_image_id      = <IMAGE_ID>   // OS Image ID for Intel TDX
      cvm_flavor_id     = <FLAVOR_ID>  // Flavor ID for Intel TDX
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
3. automatically injects an auditable _cloud-init_ configuration with the necessary CVM requirements for remote attestation, such as software updates, installation of the **CanaryBit Inspector client** (see ["Attester client"](#the-attester-client) Section), configuration for **recurrent attestations**, and more.

In a few minutes, the Confidential VM is created and validated by CanaryBit Inspector.

## Extended Attestation with CanaryBit Inspector

Confidential Computing Remote attestation follows two simple steps: 

1. Attest
2. Verify

CanaryBit Inspector **extends the verification steps** to the entire technology stack defining your system, from the hardware to the application layer. 

### Attester client

The first part is when evidence is gathered from the hardware. 
This is where the hardware provides a cryptographically valid report of its state including hardware keys that prove the origin and authenticity of the environment; this is what builds the hardware root of trust. For Intel TDX the validation goes via the Intel Quote Generation Service (Intel QGS) which communicates with the hardware to create the evidence and additionally adds the _quote_ needed for it to be remotely verified. This is done by communicating from the instance over an _unix_ socket. 

The second part is when additional metadata is collected from the instance to further build on the hardware root of trust.
This additional data can then be used to determine if the correct configuration was applied, what hypervisor it is running on, what operating system is running, what IP it has and so on.

The third part is when optional policies are passed by the Attester client to enforce specific expectations of the status of entire technology stack that defines the processing environment. 

In conclusion, CanaryBit Inspector client (_Attester_) gathers **both the hardware evidence and additional metadata** and sends it over to CanaryBit Inspector server (_Verifier_) for final verification according to the provided custom policy (if provided).

### Verifier server

Once CanaryBit Inspector _Verifier_ server gets a request from a legit _Attester_, it validates: 

1. Nonce (request freshness)
2. Report format
3. Claims
4. Verifier policy (default or custom minimum requirements)
5. Custom policy (if provided, against any collected information.

At the end of the verification, Inspector confirms with cryptographic proof that the environment is in fact an authentic Intel TDX deployment and thus the **confidentiality and integrity guarantees hold over time**.

The final report of the extended verification is presented to the end-user via the Inspector dashboard and a successful verification result can be used for further service requests, e.g. open a connection to a Data Lake, Registry, Key Management System (KMS) or other systems.

### Dashboard

Through its dashboard, it further improves the integrity and hardening of the environment by enabling **vulnerability scanning**, rooted in the same trust given by Intel TDX.

It enables fine-grained auditing of the deployments which can be used to **enforce compliance and custom policies**.

All in all it gives the assurance that a deployed instance is in the desired configuration and state that cannot be tampered with.

![OpenStack Virtualisation Stack](/img/inspector-dashboard-simple.png){:width="30%"}
![OpenStack Virtualisation Stack](/img/inspector-dashboard-intel-tdx-openstack-report.png){:width="30%"}
![OpenStack Virtualisation Stack](/img/inspector-dashboard-intel-tdx-vuln.png){:width="30%"}

### Compliance & Sovereignty 

CanaryBit Inspector can be deployed in different ways: 

- under the OpenStack provider control, as part the OpenStack deployment;
- under your control, locally alongside the CVM instance;
- under your control, remotely _(recommended)_

As long as the instance can communicate with CanaryBit Inspector, there are no technical limitations despite architectural requirements. 

However, the deployment model has an impact on the regulatory and compliance aspects that need to be considered when deploying TEEs for sensitive data analysis.

!!! tip "EU Regulations & Compliance"

    CanaryBit went through a legal regulatory sandbox with Swedish Authority for Data Protection (IMY). The [published final report](https://www.imy.se/en/publications/betrodda-exekveringsmiljoer-for-uppkopplade-fordon/) highlighted that the Verifier (CanaryBit Inspector) used for the remote attestation must be owned - or at least trusted - by the same party that deploys the instance, thus **separating it from the infrastructure provider.**

## Use Cases

Once deployed and attested, a CVM instance is confirmed to use memory encryption backed by Intel TDX, and evidence of it is available through CanaryBit Inspector. 

Sensitive data can then be processed, and proprietary algorithms or AI models can be used inside the instance without concerns of the infrastructure provider getting access to it. 

In this model, the OpenStack-based cloud provider becomes the untrusted compute provider, with trust required only between the hardware provider (Intel) and the end-user controlling the (extended) Remote Attestation mechanisms (CanaryBit Inspector)

**Ensurances backed by Intel TDX hardware encryption and constantly verified by CanaryBit Inspector!**