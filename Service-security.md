# Service security

We reviewed VirtualXposed service security to find vulnerabilities and we refactored the code in VirtuAndroid to prevent all found service attacks.

## VirtualXposed service review

We found in that VirtualXposed handles app virtualization by creating proxy system services, which rewrite and reroute system API calls. Notably, we found that VirtualXposed manages activities, services, broadcasts, content providers, stub component lifecycles, intent rewriting and binder-mediated interactions via a centralized engine process, emulating Android’s system server. This creates an attack surface since the replicated services lack the sophisticated security measures implemented in the Android system. This is the root cause for many of the IPC and permission attacks documented in Task 2.0. Therefore, we audited some of the more sensitive IPC components and compared it to the Android source code to identify inconsistencies.

We found that almost all methods in VirtualXposed lack caller authentication. We found and exploited this vulnerability in Task 2 in our lifecycle attacks. When auditing the code we found that VirtualXposed fails to implement four core security checks, namely:

- **No caller checks**. Some service calls (such as bindService) include a package name argument which specifies the package name caller, and thereby which package should be affected by the service call. However, VirtualXposed lacks caller package verification on many methods. This is a major security risk, since it allows guest apps to leak sensitive data or perform sensitive actions as other guest apps, or bypass permission requirements.    
- **No checks for used ID spoofing**. Some service calls require a userId parameter, which specifies which instance of an app should be affected by the service call. Within VirtualXposed it affects app clones. Cross-user interactions are restricted in Android by the INTERACT\_ACROSS\_USERS permission, but VirtualXposed does not verify or authenticate method calls using user identifiers. This makes it possible for guest apps to affect cloned apps (which they should not be able to interact with).  
- **No checks for isolated processes**. Isolated processes are intended to be secure execution environments separate from the guest app processes. Therefore they are not able to access many common service methods, such as startActivity. When this check is not implemented it substantially weakens isolated process security.  
- **No checks for SDK sandbox permissions**. Android implements another sandboxing method intended to grant Advertising SDKs a secure execution environment, separate from the app itself. We found that VirtualXposed does not implement any security checks to restrict excessive Advertising SDK service actions. This is not a substantial security issue, since the sandbox SDK is experimental and was deprecated by Google due to low app usage.

## VirtuAndroid service hardening implementation

### Authenticating service API calls

The virtualization engine needs to know the identity of the calling app in order to determine how the system API call should be handled. Otherwise, it may grant a malicious guest app access to private services from another guest app, as seen in the IPC attacks in Task 2.0. However, it is not possible to inherently trust any of the arguments received in system API calls (such as callingPackage or userId), since any of the arguments can be spoofed by the caller.

The Android OS relies on the Kernel by using `Binder.getCallingUid` to get the unspoofable record of the calling app. From the UID it can determine if the calling app is granted the prerequisite permissions to perform the system API call, or which data the calling app can access. However, in VirtuAndroid, all guest apps share the same UID. Therefore, we need to substitute `Binder.getCallingUid` with `Binder.getCallingPid`. However, the Android documentation explicitly discourages using the calling PID as a security identifier, since unlike the UID, the PID is ephemeral and can be re-used by a new process [1]. 

We solved the PID issue by imposing a strict PID lifecycle management, wherein we track all living apps and their PIDs in VActivityManagerService. When starting a new service or activity it stores the PID and Process information, including the source package. This makes it possible to correlate a calling PID with a specific app. Using this system we can disallow any system API calls coming from an unknown PID. This prevents malicious guest apps from bypassing the security authentication by manipulating the PID tracking in `Binder.getCallingPid`. We are thereby able to emulate the caller verification found in the Android OS to verify the source of all VirtuAndroid system API calls. After determining the calling guest app we can create safeguards to ensure that guest apps are unable to access each other using the VirtuAndroid system API.

### Safeguard implementation

We aimed to emulate the security architecture found in the Android OS, since we are functionally re-implementing Android system server components. Emulating the Android OS failure states results in expected failure behavior for guest apps. 

The two security measures we implemented from the Android OS were caller assertions and return value filtering. Additionally, we refactored the code to increase the reliability of the services. 

#### Caller assertions

All applicable function arguments were verified against the calling PID. For example, in the `killAppByPkg(pkg: String, userId: Int)` method we assert that the caller matches both the package and the user ID. Thereby it prevents guest apps from using this system API method to kill other apps, since spoofing the arguments to kill another app will interrupt the control flow with a security exception.

We implemented these assertions as helper functions in [SecurityUtils](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/security/SecurityUtils.kt). It includes methods such as: [enforceCallingUser(userId)](https://github.com/virtuandroid/VirtualXposed/blob/6e9bc012b662c1703b771c32aaaeec6d40bff2be/virtual-core/src/main/java/com/lody/virtual/server/security/SecurityUtils.kt#L93) and [assertPackageMatchesCallingUid(pkg)](https://github.com/virtuandroid/VirtualXposed/blob/6e9bc012b662c1703b771c32aaaeec6d40bff2be/virtual-core/src/main/java/com/lody/virtual/server/security/SecurityUtils.kt#L34) which throw a security exception if the user id or package name does not match the caller information. Notably these methods do not throw exceptions if the calling user is the engine process itself, since the engine process is both trusted and needs to manage the guest apps. 

This safeguard prevents the IPC attacks found in Task 2.0, including additional attacks we found while auditing the code in Task 6.2.

#### Action filtering

Actions from the VirtuAndroid services are now filtered according to the caller app. For example, the method queryIntentServices can be used to get a list of services which support a specific Intent. However, `queryIntentServices` now only returns the services matching the intent *and* visible to the calling guest app, i.e exported. 

Similarly, the method [killAllApps](https://github.com/virtuandroid/VirtualXposed/blob/6e9bc012b662c1703b771c32aaaeec6d40bff2be/virtual-core/src/main/java/com/lody/virtual/server/am/VActivityManagerService.kt#L1014) is scoped to only kill the calling app (if not called by the engine process). This safeguard works together with caller assertions to fully emulate the expected behavior of the Android OS.

#### Caller permission checks

We extended the existing permission system to support app-declared permissions. This is especially important when safeguarding IPC services, since some apps declare exported services guarded by a custom permission. Such a configuration would not be safe from malicious apps if only the exported status was checked. 

The updated permission system ensures that permissions cannot be re-declared (multiple apps declaring the same permission), and that guest apps sharing the same signature are automatically granted the permission if applicable, akin to the Android OS. However, unlike Android we allow the user to grant signature permissions to guest apps with a different signature, which can be useful for researchers. 

We implemented caller permission checks on all IPC services. These ensure that both the exported status and the permission is verified before allowing an IPC call.

#### Code refactoring

We refactored all system API services to generally improve their resilience against unexpected failures. This included defenses against:

- Nullpointer exceptions, including corrupted state using null  
- Deadlocks  
- Concurrent modification exceptions  
- Class casting exceptions  
- Key-value collisions in guest state

The affected services are:

- [VUserManagerService](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/pm/VUserManagerService.kt)  
- [VAppManagerService](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/pm/VAppManagerService.kt)  
- [VirtualStorageService](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/vs/VirtualStorageService.kt)  
- [VJobSchedulerService](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/job/VJobSchedulerService.kt)  
- [VPackageManagerService](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/pm/VPackageManagerService.kt)  
- [VActivityManagerService](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/am/VActivityManagerService.kt)  
- [VDeviceManagerService](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/device/VDeviceManagerService.kt)  
- [VAccountManagerService](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/accounts/VAccountManagerService.kt)  
- [VNotificationManagerService](http://VNotificationManagerService)

We also refactored the internal permission system:

- [Server permission package](https://github.com/virtuandroid/VirtualXposed/tree/master/virtual-core/src/main/java/com/lody/virtual/server/permission)

The main contribution to safety was our switch from Java code to Kotlin code within these services. We chose to switch programming languages due to the safety measures within Kotlin estimated to decrease app crashes by 20% [2]. This allowed us to write safer code while remaining interoperable with the remaining Java code base. One core safety feature in Kotlin is the inherent null safety within the Kotlin type system, which greatly benefits VirtuAndroid, since any system API call can contain null arguments. 

We refactored data structures within VirtuAndroid to reduce the risks of key-value collisions between guest apps. Previously some data structures used the same object to represent data for multiple one guest apps, which meant that modifying the shared object affected all guest apps. For example, [mProvidersByAuthority](https://github.com/virtuandroid/VirtualXposed/blob/cbc37bc6e9dd734314f7a4be195d11a122b54640/virtual-core/src/main/java/com/lody/virtual/server/pm/VPackageManagerService.java#L100) previously stored all providers indexed by their authorities, however, a malicious app could register a provider with a duplicate name, which would overwrite the legitimate provider. This would let the attacker receive sensitive provider calls, such as private file writing calls in a file provider. Notably the switch to Kotlin and its null-safe type system also statically ensured that a null key in a state map could not be used to leak state between processes, such as in [mLruHistory](https://github.com/virtuandroid/VirtualXposed/blob/cbc37bc6e9dd734314f7a4be195d11a122b54640/virtual-core/src/main/java/com/lody/virtual/server/am/PendingIntents.java#L17).  

We also reviewed usage of synchronized and guest app state stored in thread-unsafe data structures. Unstructured synchronized usage can lead to deadlocks, while thread-unsafe data structures can lead to concurrent modification exceptions and race conditions (such as check-then-act issues), thereby causing unexpected control flows. We solved these issues with thread-safe data structure replacements such as ConcurrentHashMap, MutableStateFlow and PersistentMap and structured usage of synchronized (consistent locks using a single lock object). For example, we created [ProcessTable](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/am/ProcessTable.kt) which uses immutable maps to ensure that its internal state is always self-consistent, while using a MutableStateFlow in [VActivityManagerService](https://github.com/virtuandroid/VirtualXposed/blob/14c8f04365db0f7dc95036130b3417471e2f7010/virtual-core/src/main/java/com/lody/virtual/server/am/VActivityManagerService.kt#L89) to ensure that the process table instance is always atomically updated.

## References

\[1\] Google, “Binder.getCallingPid() \| Android Developers.” \[Online\]. Available: https://developer.android.com/reference/android/os/Binder\#getCallingPid()

\[2\] Google, “Android’s Kotlin-first approach.” 2026\. \[Online\]. Available: https://developer.android.com/kotlin/first