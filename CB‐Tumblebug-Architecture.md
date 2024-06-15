## Subsystem Structure

The overall structure of the CB-Tumblebug subsystem is shown in the diagram below, with detailed functions defined as follows:

<br>
<center><img src="https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/docs/images/4-15.png" alt="MCIS Integrated Management Framework Structure"/></center>
<br>

1. **Namespace Manager**  
   Namespaces are a concept used to specify the space in which objects belong. Even if objects have the same name, they can be distinguished by their namespaces. This logical separation allows users to manage and control their MCIR and MCIS objects based on different namespaces. For instance, different projects can use different namespaces to isolate their MCIR and MCIS. The Namespace Manager provides functionalities to create, view, and delete namespace objects.

2. **MCIR Manager**  
   The CB-Tumblebug subsystem offers centralized management for cloud infrastructure resources used by each cloud to provide services. These resources are necessary for the configuration and setup of MCIS and must be managed as objects. The MCIR Manager provides functionalities for creating, registering, viewing, and deleting various MCIR types, such as VM images, VM specifications, networks, and access resources.

3. **MCIS Provisioning Manager**  
   This manager handles all processes involved in creating an MCIS. It includes creating the VMs that comprise the MCIS, configuring them, and incorporating them into a logical MCIS object. It optimally places and schedules the VMs, selecting those that best meet the service requirements of the MCIS, to provide users with the optimal MCIS.

4. **MCIS Lifecycle Manager**  
   Once an MCIS is provisioned to a user, this manager oversees its lifecycle, managing its state (running, suspended, terminated, etc.). It ensures synchronization between the lifecycle states of MCIS managed by Cloud-Barista and the actual VMs managed by CSPs. It also handles user requests for lifecycle-related control actions.

5. **MCIS Automatic Controller**  
   This component automates the control of MCIS based on user-defined rules. Users can specify conditions under which certain actions should be automatically performed when those conditions are met or unmet. The MCIS Automatic Controller provides a mechanism to handle various conditions and actions specified by users.

6. **MCIS Specialized Services**  
   These services address the challenges of running distributed applications in a multi-cloud environment with geographically dispersed VMs. They include "MCIS Unified Subnet Environment (MC-VPN)" and "MCIS Load Balancing (MC-LB)". Users can select these services during MCIS deployment, which then configure the MCIS with the chosen specialized service environments.

7. **MCIS Integrated Management Open API Runtime**  
   The CB-Tumblebug subsystem includes an open API runtime server to offer MCIS functionalities to other frameworks or users. It also includes an open API client to leverage functionalities from other frameworks.

The CB-Tumblebug subsystem communicates with the multi-cloud infrastructure interface framework for VM and resource creation and with the multi-cloud integrated monitoring framework to share the status of MCIS. Similar to other frameworks, CB-Tumblebug uses middleware to relay communication between these frameworks.

