# Syscall security

To protect against storage bypasses, ptrace usage and process killing we decided to implement defenses against malicious syscalls.

## Storage sandboxing

We needed robust storage sandboxing in VirtuAndroid due to two core reasons:

1. Guest sandboxing is contingent on robust storage sandboxing, since the entire VirtuAndroid state (such as guest app APKs and permissions) is stored on disk.  
2. We found multiple methods to bypass the existing storage sandboxing (shell bypass, syscall bypass, file descriptor bypass, ptrace injection and backtrace bypass).

We found that a sophisticated attacker could feasibly take full control over the guest app process and bypass hooking methods. Additionally, we also found that guest attackers can use syscalls (as opposed to higher-level C methods), which cannot be hooked by inline hooking frameworks. Therefore we needed a security policy which could not be removed by an attacker-controlled guest process, and has the capability to reject individual kernel syscalls.

### Seccomp solution

Therefore we used seccomp to implement the storage sandbox. Seccomp is a kernel-enforced security policy which determines how syscalls should be handled by the kernel. This makes it possible for a process to restrict itself from executing specific syscalls. Notably, a security policy set by seccomp is not possible to remove after creation, and child processes always inherit the same security policy. This makes it possible to define a security policy within guest apps on startup, which cannot later be removed.

However, we cannot deny all storage syscalls, since guest apps need to open their own files to function. Therefore we decided to create a syscall-proxy system wherein sensitive syscalls such as open are proxied to the host process. The host process inspects the syscall and performs it (in place of the guest process) only if the guest process is allowed access to the specific storage path. This design offloads the storage security to the trusted host process, and guest processes cannot perform sensitive syscalls on their own.

We used the `SECCOMP_RET_USER_NOTIF` rule to intercept all kernel syscalls. This seccomp rule sends all syscalls to a special file descriptor in the form of a ‘syscall notifications’. These notifications can be inspected to read the arguments of every syscall, and then send back a modified result as a response notification on the same file descriptor. This makes it possible for a host process to intercept all sensitive syscalls to and send back modified results, without the guest app knowing the syscall has been intercepted. We can then emulate storage syscall in the host process, but with sandbox checks, to send back the emulated storage result to the guest process. This lets us redirect or block all storage syscalls. An example syscall execution flow is shown in Figure 1\.

<img width="500" alt="syscalls" src="https://github.com/user-attachments/assets/387f0b01-37da-401b-bfde-bac4a843b6f0" />

**Figure 1\.** Simplified example syscall execution flow with the sensitive open syscall. 

Since the syscall serialization and IPC message passing is performed by the kernel itself this implementation is easy to extend to cover any syscalls. The syscall broker only needs to implement one [proxy function for each proxied syscall](https://github.com/virtuandroid/VirtualXposed/blob/8b72662966fde3d9e7bf3a9e83398f91e655cebe/virtual-core/src/main/jni/Foundation/broker_server.cpp#L1018-L1083), and may re-use proxy functions for similar syscalls. The total syscall broker code is therefore relatively small (and thereby easily auditable). The syscall broker server code is found in [broker\_server.cpp](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/jni/Foundation/broker_server.cpp). The guest only needs to install the seccomp filter once, which we do in [broker\_client.cpp](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/jni/Foundation/broker_client.cpp).

### Path check implementation

In order to determine which storage syscalls to block we needed an effective path whitelist, which would let us securely whitelist a set of allowed directories and their sub-directories, while blocking all other directories. This is a non-trivial problem, especially when accounting for symlinks, path traversal, read/write permissions and recursive directories. We therefore chose to implement the path checking algorithm in Kotlin (in [StorageSandbox.kt](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/security/StorageSandbox.kt)), this made it easier to audit and [test](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/test/java/com/lody/virtual/server/security/StorageSandboxTest.kt) the code for vulnerabilities, at the cost of a bigger performance overhead compared to a C implementation. 

## Seccomp ptrace protections

In addition to storage sandboxing we created a seccomp filter to always deny `ptrace` syscalls. This was necessary, since we found that a malicious guest app can use `ptrace` to hijack the host engine process and bypass all other security measures, including the other seccomp filters. Denying the syscall ensures host engine integrity and that all other security measures will work as expected.

## Seccomp kill sandboxing

Guest apps are able to kill other apps both via service calls, and via various Linux kernel syscalls. We proxied all killing syscalls to the syscall broker process, which kills the target on behalf of the guest process. This implementation ensures that guest apps cannot kill each other using syscalls, emulating the Android Sandbox killing protections.