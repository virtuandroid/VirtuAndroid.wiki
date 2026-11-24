# Reproducible attacks 

We designed our attacks to be easily reproducible on the latest VirtuAndroid version. However, you need to disable the hardening in VirtuAndroid to reproduce the attacks. 

## Background  

Our attacks are distributed as Xposed module apps, or as standalone apps.
These attack apps can be found in our [Module-attacks](https://github.com/virtuandroid/Module-Attacks) repository.  
All of our attacks target the benign "Victim app", which can be found in the [Victim-app](https://github.com/virtuandroid/Victim-app) repository.

Compilation and installation instructions can be found within the repositories.
In general the compilation and installation ought to be straight-forward since these apps are based on the standard Android Studio 
template and require no special tools or configuration.

## Prerequisites 

To test the virtualization attacks you need:

1. To have VirtuAndroid installed
2. To have the Victim app installed within VirtuAndroid.  
3. To have the selected testing apps installed within VirtuAndroid.

> [!NOTE]
> If you run the guest-attack benchmarks, we recommend using a x86_64 emulator (this can be found in Android Studio). The ptrace attack is only written to support x86_64.

## Instructions

### 1. Disable hardening.
You need to disable hardening in VirtuAndroid to successfully execute all attacks. To do this go to Settings → Security settings → VirtuAndroid security profile → None.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/ab95f7cf-231b-433e-8acd-4f4ccfa8ec2a" /> 
<img width="200" alt="image" src="https://github.com/user-attachments/assets/ec345653-a30c-4787-90e5-3e25bce88c30" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/0bbbfb34-96b3-4bad-8b9f-4a467827c8fd" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/5ad9c857-c73b-4961-b8bb-9bcf70ca4686" />

### 2. Enable the Xposed modules you want to test. 
**Skip this step if only testing the guest attacker.**

Enable and allow the modules to load in the Victim app. To do this go to Settings → Manage Xposed module → *Select module to test* then enable the module, return value rewriting and add the Victim app to the App scopes. We will use the Dynamic code loader in this example.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/5df858bc-263b-47ba-a148-8bff225700a6" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/024a7acf-0520-4eda-bc08-725f36deb277" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/aed7cc5e-68ba-44d7-b86f-584f39e68f9e" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/659c46ae-47b0-4c9b-8dac-34436e4da988" />


### 3. Start the Victim app.  
**If you test the module attacks this is the final step.**

You should see a Toast, or altered data if the module loaded successfully. In this example the dynamic code module displays a toast indicating success.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/0b72467f-0616-4f05-af68-047caf2327e7" />

### 4. Execute the guest attacks.

Open the guest attacker and click "Execute" on the attacks you want to test. The guest attacker will show a green check mark if the attack was successful. On the storage attacks it will also show a Toast with the received private data from the victim app. 

<img width="200" alt="image" src="https://github.com/user-attachments/assets/20f3b69a-799b-4238-932a-22252d269861" />

> [!NOTE]
> If you want to try the attacks with hardening enabled you need to fully restart the app to apply all hardening techniques. This can be done by clicking "Reboot" in Settings and re-launching the guest attacker.
