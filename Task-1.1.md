### Define the main actors in the VirtualXposed threat model: malicious host, malicious guest app, benign guest app, malicious module, over-privileged module, downloaded payload, and external service relying on device or account identity.

---

### Malicious host

A malicious host is a virtualization app which exploits its host privileges to perform malicious actions against its guest apps. For example, the malicious host app may inspect benign guest app traffic to intercept sensitive user credentials.

### Malicious guest app

A malicious guest app exploits vulnerabilities or oversights within the virtualization framework to perform unwanted actions against other guest apps, or the host app, or against the host device. For example, a malicious guest app may exploit improper file isolation to read data from benign guest apps, or it may abuse an improperly secured system API to perform malicious system actions using the host app’s permissions. 

### Benign guest app

A benign guess app is a normal Android app running within a virtualized environment. It is used by the host environment, or the device user, to run regular app interactions.

### Malicious module

The host app provides functions for modules to intercept or modify guest app code. This makes it possible for third-party developers to develop modules which modify virtualized apps. However, malicious modules masquerade as a legitimate app module, they can be used to make the guest app perform unwanted actions, such as leaking guest app credentials. Additionally, the malicious module may attack the host app to gain elevated privileges or to hook other apps.

### Over-privileged module

An over-privileged module is a module which is granted permissions exceeding what is required for its use case. For example: a module created for one specific app, but is granted permissions to hook all installed apps. 

### Downloaded payload

A downloaded payload is a set of instructions which is downloaded during app runtime to be executed. This payload is used to be able to dynamically alter the execution of the app.

### External service relying on device or account identity

Some external services need to rely on device or account identity to identify who uses the service. This identification may be important to prevent impersonation, bot accounts, fraud, or otherwise breaking the terms of service. 