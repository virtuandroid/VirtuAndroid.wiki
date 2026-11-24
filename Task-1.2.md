### Classify attack surfaces across host trust, guest-to-guest interaction, module execution, runtime integrity, identity and fingerprinting, IPC and lifecycle emulation, analysis visibility, and abuse-oriented use cases.

---

# Across host trust

## Missing hook abuse

VirtualXposed functions by only hooking the necessary system APIs to virtualize apps, all other system calls are transparently forwarded to the underlying Android system. This reduces development complexity, but can expose unprotected and privileged system APIs, which a guest app or hook can abuse to bypass their virtualization constraints. These system APIs get changed in every major Android version and can differ between Android vendors, which makes it difficult to guarantee virtualization integrity.

## Compatibility abuse

VirtualXposed contains specialized code to be compatible with non-AOSP components such as Google apps, or the app launcher. This compatibility code exposes an attack surface, and a way to affect the host system, as it is an exception to the otherwise virtualized Android system.

## Unsafe hook implementation

The hooks present in VirtualXposed may contain oversights or vulnerabilities, which can be abused by callers to bypass privilege checks, or otherwise affect the system and host in a malicious manner.

## Shared process abuse

The current VirtualXposed implementation runs as a single process, wherein all apps and the host app share the same UID. This makes it possible to, for instance, read the memory mapping of the process using native code, since it is exposed in /proc/pid/maps [1]. 

# Guest-to-guest attacks

## Improper storage isolation

Since all guest apps are running within the same host app, the guest apps have access to all other guest app storage by default. However, VirtualXposed restricts storage access by using hooks to redirect storage calls to an app-specific sub-directory. This solution prevents guest apps from reading the other’s storage, but the hooking solution can be bypassed by a malicious app using storage APIs which are not secured with hooks, such as MediaStore [2].

## Reference misuse

Communication between Android apps mandates data serialization (such as serializing data with Parcelable). This prevents any memory or reference sharing, as all objects are re-initialized by the receiving app. However, within VirtualXposed, references and memory can be shared between guest apps. This sharing may be achieved using unserialized shared data, and references inside of the virtualization framework. By manipulating another app’s references it becomes possible for one guest app to arbitrarily affect the execution of another app. 

## Shared-context abuse

The Android sandbox prevents apps from impersonating other apps by validating and authenticating app identity outside of the app runtime. This makes it impossible to use forged Context objects to perform actions as another app, or to send inter-app communication with another app’s identity. However, guest apps running within VirtualXposed are not disambiguated by the host Android OS. Guest apps are therefore not limited by the Android sandbox from spoofing their app identity and impersonating another guest app. The spoofed app identity can be used to affect other guest apps, by for example reading their app data. 

## Cross-app interference

Since VirtualXposed is running within a single app the guest apps may be able to interfere with each other. This is because the Android system does not fully isolate each process of one app. For example, one guest app may utilize all CPU time, which may indirectly interfere with the other guest app’s execution, since the Android system scheduler allocates CPU time to the VirtualXposed host process without disambiguating between the guest app processes (as they share one real process). This cross-app interference may also be possible using other shared resources such as memory, or directly by faulty VirtualXposed-specific guest-to-guest interactions. 

# Module execution

## Broad permissions

Xposed modules may be granted too broad permissions, which let them execute code outside of their intended and expected bounds. For example, an Xposed module intended for one app may be granted privileges to another app. This makes Xposed modules a viable method of unexpected privilege escalation.

## Unexpected hooking side effects

Xposed hooks can alter the app execution in unexpected ways, which can be used to cause unintended side effects. For example, Xposed hooks may create recursive hooks, whereas a hooked function recursively calls other hooked functions. Hooks can rewrite the return value of functions to directly change app behavior, or suppress exceptions to continue faulty execution paths.

## Cross-module exploits

Xposed modules may target the execution of other modules, in order to escalate their own privileges. For instance, if one legitimate module hooks login methods then a malicious module can hook the legitimate module to gain unauthorized credentials.

# Runtime integrity

## Dynamic code execution

Runtime code execution makes it possible for malicious apps and modules to run code which cannot be verified by static analysis, since the code is only present at runtime. The runtime integrity can therefore not be guaranteed with static analysis.

## Dangerous compositions

Because components (guest apps, modules, host) affect each other, compositions of harmless components can therefore create security vulnerabilities, or activate malicious behavior. 

For example, the host runs a local network proxy layer, which is harmless in of itself, since the guest apps encrypt important traffic using SSL, preventing traffic capture by the local proxy. However, an Xposed module which performs certificate unpinning on the guest apps makes it possible for the local proxy to read all sensitive app traffic. The Xposed module itself is not malicious, and is commonly used by researchers to debug and inspect app traffic. 

# Identity and fingerprinting

## Spoofed Android identifiers

Since the host app can intercept all system API calls it can spoof the reported device identifiers. The guest app may rely on specific device identifiers to create a device fingerprint, which is used to prevent abuse or fraud. For example, apps may offer new customers sign-up rewards, but to prevent one person from claiming multiple rewards it uses device identifiers to enforce that every new user has a unique device. However, this creates an attack surface wherein the host app can spawn multiple instances of the same guest app with different device identifiers, to claim the sign-up reward multiple times.  

Spoofed identifiers can also be used to bypass security checks, with the most prominent example being device login protection. If a user logs in from a new device they are prompted to accept the login attempt. However, this security check is not present if the new device matches an existing user device. 

## Inconsistent device attributes

VirtualXposed may spoof some device attributes while leaving others unchanged, creating an inconsistent device fingerprint. An attacker can exploit this by modifying only the identifiers used by an app's anti-abuse system, such as Android ID, model, or advertising ID, while other hardware properties remain tied to the real device. The app may then incorrectly treat multiple virtual profiles as distinct devices, enabling repeated registrations, trial abuse, or evasion of per-device restrictions.

## Cloned sessions

Some apps use device fingerprints to protect users against fraudulent login attempts. If the correct login credentials are used, the real user will be prompted to accept the login attempt, since the login is from a new device. However, this security check can be bypassed by fully cloning the app session, including device identifiers, which makes the new session bypass security measures against account stealing.

# IPC and lifecycle emulation

## Lifecycle confusion

The virtual host is not guaranteed to properly manage the lifecycle of intents, broadcasts, stub components, content-provider routing, Binder-mediated calls and components. This lifecycle confusion can happen across guest apps, or between the host and the underlying Android system. This can break the expected usage of lifecycle-dependent components, by, for instance, transferring data to the wrong app instance, affecting other guest app object references or otherwise altering the code execution.  

## Analysis visibility

While VirtualXposed can be used to inspect and analyze guest apps, its own internals are difficult to analyze and verify. This makes it difficult to detect when the underlying virtualization framework is probed, attacked or faulty. 

Additionally, VirtualXposed combines the runtimes of the virtualization framework, guest apps and Xposed modules in an opaque manner. This makes it possible for attackers to combine malicious behavior in modules and guest apps (which appears benign on its own) to bypass security measures within VirtualXposed.

# Abuse-oriented use cases

VirtualXposed can be abused to support activities such as multi-accounting, reward or free-trial abuse, botting, fraud, and device-ban evasion. By running multiple instances of the same app, spoofing device identifiers, cloning application state, and using Xposed modules to automate or modify app behavior, an attacker can make several virtual instances appear as independent or trusted devices. This may allow bypassing per-device restrictions, rate limits, anti-fraud mechanisms, integrity checks, or other controls that assume one app instance corresponds to one physical device.

## References

\[1\] D. Dai, R. Li, J. Tang, A. Davanian, and H. Yin, “Parallel Space Traveling: A Security Analysis of App-Level Virtualization in Android,” in Proceedings of the 25th ACM Symposium on Access Control Models and Technologies, New York, NY, USA: ACM, Jun. 2020, pp. 25–32. doi: 10.1145/3381991.3395608.

\[2\] L. Boscolo Meneguolo, “Towards Secure Virtual Apps: Bringing Application-Level Isolation to Android Virtualization,” 2024\. \[Online\]. Available: https\://hdl.handle.net/20.500.12608/89883