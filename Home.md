# Welcome to the SPB-Revamped Wiki! 
![image](https://github.com/SpacePotatoee/SPBackrooms-Revamped/blob/master/MinecraftFoundFootage.png)
**Thank you to Squidkiller for writing this**

## Release Information:
**Current Version:** 1.1.0 \
This wiki is dedicated to the details and documentation of the SPB-Revamped mod for version 1.0.2. Be sure to check for updates and new features in future releases

## Pages:
[[Commands]] \
[[Entities]] \
[[Items]] \
[[Levels]] \
[[Mod Info|Mod-Info]]

## Introduction:
Before playing the mod, make sure to check out the [Mod Info](https://github.com/SpacePotatoee/SPBackrooms-Revamped/wiki/Mod-Info) page for details on dependencies and incompatibilities.

### Entering the Backrooms
To access the Backrooms, you must **suffocate in a block**. The easiest way to do this is:
1. Dig a hole.
2. Enclose yourself inside.
3. Fill the space with **sand or gravel** to trigger suffocation.

You'll know it's working when:
* **Static sounds** begin playing.
* Your **screen goes black**.
* A **cutscene** plays, showing you falling from the sky into the ceiling of **Level 0**.

**Tip**: Pay attention to the ceiling lights! Their orientation helps you understand your surroundings when you spawn. After falling through the ceiling, a **title sequence** appears, marking the start of your playthrough.

## General Mechanics
### Movement Restriction
* Jumping is **disabled** in the Backrooms
* This prevents excessive hunger loss and slows down progression.

### Flashlight
* **Press 'R'** (default keybind) to turn on your **flashlight**.
* The flashlight is **essential** for navigation and survival.
* **Exception:** The flashlight becomes **unusable** in **The Poolrooms**.

## Multiplayer
Multiplayer support is available through several methods:

### Essential Mod (Recommended)
The [[Essential Mod|Mod-Info#essential-mod]] is the recommended method for multiplayer as it requires **no manual configuration**. Simply install it alongside the mod and start playing with friends instantly. If you are encountering issues using Simple Voice Chat, please see below at the **[Aternos Configuration Note](https://github.com/mporter012/SPB-Revamped_Wiki/wiki#aternos-configuration-note)**.

### Known Simple Voice Chat Issue
When using Simple Voice Chat, you can come across an issue where no matter what, but all players (except the host) will not be able to connect to the in-game voice chat. To fix this issue, downgrade your version of Simple Voice Chat. This [version](https://cdn.modrinth.com/data/9eGKb6K1/versions/8vW48Tnj/voicechat-fabric-1.20.1-2.5.36.jar) is the only tested version that actually works.
### Dedicated Servers & Aternos Support
We also provide **official support for dedicated servers and Aternos** via our Discord server. Join the community for help with setup and troubleshooting.

#### Aternos Configuration Note
On Aternos servers, the **default UDP port** used by Simple Voice Chat (`24454`) may not be open—even if the server console claims otherwise. To fix this:
1. Navigate to the **Simple Voice Chat** configuration file.
2. Change the port value from `24454` to `-1`.  
   This tells the mod to use the server’s **current active port** instead.

Once this change is made, **voice chat and multiplayer functionality** should work as intended. However, if it ends up not working, there is not much more that can be done our end. You will have to contact Simple Voice Chat's support team and ask about it there. If you end up getting a solution that works, please contact us so we may post it for others to see.
