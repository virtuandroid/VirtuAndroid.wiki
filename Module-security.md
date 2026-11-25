# Module security

## Deciding to move from the Legacy Xposed to Vector

To best accomplish the task of module security we decided to update the Xposed dependency to its modern (and backwards compatible) successor: [The Vector Framework](https://github.com/JingMatrix/Vector). This choice was primarily due to three reasons:

**1\. Maintained and up-to-date hooking framework**  
The latest release of the original Xposed framework was in 2018 (8 years ago). Other hooking frameworks have thereafter continued work on Xposed-like hooking APIs. Therefore, to make this project fully applicable to new research, and compatible with widely-used modules, we needed to support an up-to-date version of the Xposed APIs. The Vector framework was determined to be the most up-to-date successor of Xposed, with active maintenance and Android 17 support.

**2\. Existing module scopes**  
We found that the Vector framework includes built-in module scopes. These scopes restrict module loading to specific apps, which was one of the goals of Task 4\. Given the built-in module scoping rules it was also determined to be easy to expand the scoping system to include other rules (such as classes and hook points).

**3\. More maintainable design decisions**  
The Vector framework was designed to use a daemon process and manager app, which communicate over IPC with a Binder. The daemon process is designed to live outside of Android’s sandbox using root privileges in order to perform sensitive app operations. We found that this design mirrored the VirtualXposed framework, wherein the host app process can perform the actions required of the Vector daemon. We therefore only needed to implement the daemon binder in order to be compatible with the Vector module manager. This let us offload module installation and scoping logic to the manager app when testing. Additionally, we are able to add new features to the daemon binder, without losing compatibility with the manager app. These design decisions make it comparatively much easier to add new features to the Xposed module system.

## Security risks

Hooking in VirtualXposed works by dynamically loading APK files of modules within app processes. The modules are able to access a hooking API (supplied by VirtualXposed) which lets them hook Java functions. This presents two major security risks: 

1. **Unexpected app scope**: Loaded modules gain the same permissions as the guest app they are loaded into (e.g. they can read the private guest app data).   
2. **Unexpected app execution flow**: Loaded modules can unexpectedly alter the execution flow of the guest app by using the hooking framework to hook sensitive app functions.

## Security mitigations

### Unexpected app scope

In order to defend against the first security risk we created app scopes. App scopes restrict module loading to specific guest apps, configurable by the VirtualXposed user. By default modules are not allowed to load within other guest apps. This prevents privilege escalation via secret module loading. 

However, this cannot prevent modules from abusing their privileges once they are loaded. This is a design weakness of the Xposed framework itself which is difficult to prevent within VirtualXposed. Modules should ideally be executed within a separate sandboxed environment (isolatedProcess), but it is not feasible to send arbitrary Java objects between processes since few Java objects used within apps are safely serializable.

### Unexpected app execution flow

To prevent modules for hooking arbitrary Java methods we created a hook scope system. These hook scopes restrict which hooks should be created by the VirtualXposed hook framework. When a module requests the creation of a new hook it asks the user using a permission popup, before creating the hook.

An example of a hook scope permission popup can be seen in Figure 1\.

**Figure 1\.**  
Example permission dialog shown whenever a module tries to create a new hook. This example shows the File spoofer module trying to create a hook on a constructor in the java.io.File class.  
<img width="200" alt="image1" src="https://github.com/user-attachments/assets/ac1e9cc1-67d9-4856-833f-1b2ec9e583fa" />


These popups make it clear to the user which hooks are used by each Xposed module. However, this layer of defense exists within the guest app (which cannot be trusted). This defense is therefore possible to bypass by sophisticated attacking modules. For example, a malicious module can use its own hooking framework to create its own Java hooks, which thereby does not use the VirtualXposed hooking framework, and consequently bypasses the permission system. This defense should therefore be viewed as fallible, even though it is (likely) applicable to almost all existing Xposed modules. 

### Hook scoping implementation

We implemented scopes for specific guest apps, and scopes to specific packages or classes. The package scopes are implemented using globs (e.g com.example.\*) to make it easy to block or allow multiple methods or classes. The module scopes are implemented using a priority list, akin to iptables. By default no hooks are allowed. Therefore *all* hooks must be allowed by the host user via the permission popups or by manually adding a hook scope.

An example of hook scopes is shown in Figure 2, wherein the Network Interceptor module is only allowed to hook two OkHttp (networking library) functions within the Victim app. 

**Figure 2\.**  
Example Hook scope configuration in the Network interceptor module settings. Permissions to hook two OkHttp methods is granted.

<img width="200" alt="image2" src="https://github.com/user-attachments/assets/7ae72c50-4022-45a2-8bb9-92fd847dd787" />

However, the module scoping system presented a challenge: how to attribute hook creation calls to specific modules? The Xposed framework does not have module attribution for hook creation, meaning that it is not possible to determine the origin of a hook if multiple modules are running within the same app. 

We solved this issue by using a finding from one of our attacks. Namely, we previously found that it is possible to get Class references to all classes within the stack trace. We use these class references to find all ClassLoader instances within the stack trace, which we can cross-reference with the APK files of all loaded modules. Thereby it becomes possible to unambiguously determine the module source of a hook call, and reject hooks with multiple or no module sources. This system archives multiple security features:

1. Modules can only use their own hook scopes  
2. Modules can not execute functions in other modules to create hooks  
3. The guest app can not register its own hooks

### Hook transparency 

We created a new module management user interface within VirtualXposed. This interface is launched from settings, whereas it previously launched the Xposed Manager app. This interface shows all installed Xposed modules and for each module it shows:

1. If the module is enabled  
2. Which apps the module is allowed to load into  
3. Which hooks the module is allowed to create  
4. Full module package details (module description, version, APK path and more)  
5. If the module is given access to the VirtualXposed framework classloader

This makes it clear to the user both how modules affect guest apps, and which apps they can affect. 

## Safe module development

We created a [repository](https://github.com/virtuandroid/Safe-module-development) for safe module development. The readme file contains guidelines for safe module development. These guidelines include “Do’s” and “Don’ts” for common mistakes when creating modules. It also briefly explains the reasoning behind every guideline. The repository also contains a simple example module which can be used as a base to create new modules.