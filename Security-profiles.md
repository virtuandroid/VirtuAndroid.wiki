# Security profiles

We created three security profiles: None, Transparent hardening and Strict hardening. These policies automatically configure the VirtualXposed security policies according to a preset.

## None

This profile disables all security hardening settings, which allows all guest attacks found in Task 2. This option should only be used for research purposes.

## Transparent hardening

This is the recommended, and default security profile. It emulates the security policies of the Android Sandbox. Notably, this profile enables seccomp protections, which guarantees storage sandboxing in practice. 

This security profile does not enable strict permission checks, it only shows a warning toast whenever an app uses a permission which exceeds the granted guest app permissions. This was a deliberate decision to increase app compatibility, since the permission check system is non-exhaustive, and will therefore trigger on benign apps. 

## Strict hardening

This security profile enables all hardening measures, including killing guest apps whenever any dangerous action is invoked. This profile is not desirable for normal usage, since it can decrease app compatibility due to false positives. However, it is very effective to detect if apps act abnormally and to shut down all probing attacks. 

# Enabling security profiles

Security profiles can be changed at VirtuAndroid runtime.
Profiles can be changed in Settings → Security Settings → VirtuAndroid security profile.

> [!NOTE]
> Apps need to be restarted for all security policies to be applied. For example, the seccomp security policy is only applied on app startup and cannot be removed at runtime.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/ab95f7cf-231b-433e-8acd-4f4ccfa8ec2a" /> 
<img width="200" alt="image" src="https://github.com/user-attachments/assets/ec345653-a30c-4787-90e5-3e25bce88c30" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/0bbbfb34-96b3-4bad-8b9f-4a467827c8fd" />