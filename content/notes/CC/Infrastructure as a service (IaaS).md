Customers can rent computing resource from a provider. We get access to virtual machines and containers. Networks, security group rules, ssh keys for accessing the VMs are administered by customers. There is no access to hardwares directly. Removing and adding resources should be able to be automated using SDK and APIs. The resources should be scalable. 

Consumed resources and prices should computable. You pay for storage not for uploading or downloading. You get accurate overview for resource utilization.

- **Virtualization**: Creating virtual computer with in a computer that has its own operating system. It is the basis of cloud technology. Divide resources of one computer in to multiple smaller virtual computers (virtual machines. GPUs are not easy to partition.
	![[Pasted image 20250601165250.png]]

If there are bugs in the hypervisor there might happen some security risks. Hypervisor is a firmware or software that enables to partition underlying hardware for virtual machine by abstracting them. 
They do hardware abstraction, resource management, and isolation (One vm shouldn't affect another one). `VmWare`, `Vitualbox`, `Xen`, `KVM` (open stack works on this e.g,).

Best for cloud (KVM and Xen), For desktop (Virtual Box, VMware). Easy to back up and also to set up from images and snapshots.

**Snapshot** is a point in time state of the vm (could include, running apps, data, memory states etc.). Used for temporary saves and roll backs. 

**VM-Images** Serve as a template or a model to quickly setup a replica vm with similar specs and property.
- **Containers**: Isolating smaller environments within a single OS. This helps us conserve some space that would have been wasted on VMs. Containers share the OS and they isolate the resource through name spaces. Containers only assign the resource that are necessary to run a given application. They use `namespace` and `cgroup` to isolate and allocate resources and networks. Container image is a file that contains all the necessary dependencies for a container to run. Application code, libraries, runtime, command, configuration files etc. A ready to run container (packaged software).
	**Name Spaces** define what resources are visible and accessible by process. They can be used to create isolated process groupings.
	![[Pasted image 20250601180036.png]]

Cgroupes: Used to allocate resource in linux kernel. They enable to allow access certain resource to process within a certain namespaces.
Advantage of Containers: They are more light weight, quicker to setup, better performance, they are portable, 
Docker Volume: It is essentially a folder that is outside the container that you mount it to the container.
![[Pasted image 20250601182552.png]]

- Advantages and disadvantages of IaaS
In [[Infrastructure as a service (IaaS)]] models developers have more responsibility in setting up the environments and dependencies.  They are scalable and elastic, they are cost efficient, globally available, instantly provided (instant provisioning), They provide control and flexibility on everything above the hardware. However they can be complex for someone who doesn't to mange everything necessary to run application such as os, dependency and other resources. security responsibility and vendor lock in. Mismanagement might happen which would cause accidental unnecessary costs. Good choice for startups who want to start with small resources and scale up when necessary. Service providers with custom OS  and softwares, Deve ops who need infrastructure automations (using terraform and kubernetes.)

AWS 
![[Pasted image 20250601202857.png]]
![[Pasted image 20250601202923.png]]

Spot instance: For something that can be run temporarily. 