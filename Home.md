# Introduction

This project started as a research fellowship carried out by the Department of Mathematics "Tullio Levi-Civita" at the University of Padua with the title: **Design and development of solutions for the protection of virtualized Android applications**. 

This project was divided into 8 Tasks which were completed between August 1, 2026 and November 24, 2026:

**Task 1** — Threat taxonomy and security model  
**Task 2** — Reproducible attack benchmark for VirtualXposed  
**Task 3** — Virtualization-aware analysis and detection  
**Task 4** — Module and hook governance  
**Task 5** — Identity, fingerprint, and session-integrity defenses  
**Task 6** — IPC, lifecycle, and semantic-consistency hardening  
**Task 7** — Defense integration and policy layer  
**Task 8** — Open-source release, documentation, and dissemination  

# Goals

This project was created with the express goals of:

1. Finding vulnerabilities in existing VirtualApp/VirtualXposed implementations
2. Creating defenses against existing vulnerabilities
3. Creating a research environment in which researchers can analyze app behavior

Additionally, as an auxiliary goal to goal 3, we sought to update VirtualXposed to be compatible with the latest Android versions. This is thereby a continuation of [VirtualXposed](https://github.com/android-hacker/VirtualXposed) project released by android-hacker.

Notably this project did not focus on secondary tasks not related to the above goals. As a consequence of this the user interface and launcher remains identical to the old VirtualXposed.

# Results

We achieved all of our goals, however there is still work to be done to further increase security and compatibility of VirtualXposed. While VirtualXposed is hardened against attacks, it is not impervious, and there still exists vulnerabilities affecting it. These are discussed in Task 7.

### Finding vulnerabilities
We successfully found and categorized multiple attacks, both between guest apps, but also from Xposed modules. All of the attacks can be found in our [Module-attacks](https://github.com/virtuandroid/Module-Attacks) repository. They are freely available and open source to make the attacks repeatable.

### Creating defenses
We successfully mitigated almost all of our attacks. These mitigations are discussed in Task 3, 4, 5, 6, 7.   
Notably we were able to prevent all attacks compromising the storage security of VirtualXposed, and all attacks leveraging VirtualXposed services to perform guest-to-guest attacks.

### Creating a research environment
We were able to create a configurable research environment which logs the behavior of all guest apps.  VirtualXposed can be configured with different security profiles to change the level of security hardening. This makes it possible for researchers to reproduce the attacks found in Task 2. Additionally, individual security policies can be adjusted to fit the user's threat model.

We were able to make VirtualXposed compatible with Android 17, including the hooking framework. We also extended support for Xposed modules to x86_64 (commonly used in emulators), to further increase research availability. 

However, the upgrade to Android 17 is done as a best-effort, with no guarantees of stability or wide Android API coverage. Apps may therefore crash within VirtualXposed. Commercial virtualization apps focusing on stability rather than security will have better Android 17 support. 

# Future work

There are currently three major directions for future work: Increased security, increased compatibility and increased support for modern Xposed modules.

### Increased security

We found that the major remaining security issue of virtualized apps is that a dedicated attacker will always be able to gain full access to the underlying un-proxied Android API. This makes it possible for attackers to access sensitive APIs (such as GPS location), if the host app is granted the necessary permissions. The only viable and robust method to prevent this attack is by moving all guest app processes to [IsolatedProcess](https://developer.android.com/guide/topics/manifest/service-element#isolated). This is the "holy grail" of secure virtualization and has yet to be replicated after the 2015 [Boxify paper](https://www.researchgate.net/publication/283357044_Full-fledged_App_Sandboxing_for_Stock_Android). We believe that we are closer to replicating this implementation after our hardening efforts, but significant efforts remain to fully implement it. This is further discussed in Task 7.

### Increased compatibility

We support installing VirtualXposed on Android 17. However, each Android Version introduces changes and new additions to the system_server Android API. In practice this means that Android apps may try to call methods which are not yet supported by VirtualXposed, causing crashes. We have tried to make VirtualXposed generally compatible with modern apps, but much work remains to make VirtualXposed truly stable.

### Increased Xposed module support

VirtualXposed by android-hacker was last updated in 2022. During this time new Xposed module API versions have been released, as have new hooking frameworks. As of 2026 the most popular hooking framework is [Vector](https://github.com/JingMatrix/Vector). We have sought to be compatible with their Xposed manager (as opposed to the Legacy Xposed manager). However, VirtualXposed does not yet support the latest module APIs, used by new Xposed modules. It only supports legacy Xposed modules. 
