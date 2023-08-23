# Fresh/New copy
If this is your first time installing PF-vMenu, then this is for you!
* Before installing vMenu, make sure your [FXServer artifacts](https://runtime.fivem.net/artifacts/fivem/) are up to date. This is how you keep your server updated, and working fine. And make sure it's not the recommended. Always go for the latest artifact. As of the time of this writing (19/06/2023), the latest artifact is 6514.
![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/53cb55f7-d69f-4dd1-aad1-9d9745f98c16)


1. Go to the [releases page](https://github.com/ProjectFairnessLabs/PF-vMenu/releases) and download the 7Z file. DO NOT DOWNLOAD THE SOURCE CODE. THIS IS NOT HOW YOU INSTALL vMenu.

![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/30325cd9-eb64-469b-9d7e-ebb64f79fd1f)


2. Once you're done downloading your PF-vMenu, go to your server-data folder, resources, and make a folder called PF-vMenu.

![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/f273b135-a771-4ff4-9ff0-29802cf769a0)


3. Once the folder is made, extract all the files to your folder. The first part of installation is done.

![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/69c40d6a-8637-4830-be38-3af90f0bee23) 
![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/88d76cda-a1d0-436a-a576-7e4047799a64)

4. Go and open your server.cfg with a text editor (can be Notepad++, Sublime Text or VSCode)

![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/e7333308-4ba2-4293-ab03-8f296f5efa0a)

You're going to add the exec lines in the very beginning.

`# exec Lines 
exec resources/vMenu/config/permissions.cfg`

This is how it should look.

![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/6d0456d8-d1b7-40f6-b8f3-82496ec4d913)

Once done, insert `ensure PF-vMenu` into your server.cfg where the ensure lines are at.

![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/6ac1e656-8276-4f0e-9583-c9082549bf4c)

5. Once done, boot up your server, go in game, and that's it! You're now utilizing PF-vMenu.

***


# Migrating from Vespura's vMenu
Want to migrate from Vespura's vMenu into PF-vMenu? No problem.

1. Go to the [releases page](https://github.com/ProjectFairnessLabs/PF-vMenu/releases/tag/v3.5.1-PF-0.1.2) and download the 7Z file of PF-vMenu 3.5.1-PF 0.1.2. DO NOT DOWNLOAD THE SOURCE CODE. THIS IS NOT HOW YOU INSTALL vMenu.
![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/30325cd9-eb64-469b-9d7e-ebb64f79fd1f)

2. Select the vMenuClient.net.dll, vMenuServer.net.dll and fxmanifest.lua files and extract them.
![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/9de73e39-2c90-43b0-ab43-28141b0d1811)
![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/e96ae04b-6825-48f9-bb17-706e921cb160)

3. Open your addons.json, and you should see this. (for example, this is stock vMenu)
![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/d0f7fc14-d974-4af9-a265-0541c1c7ac1c)

4. Highlight this from your PF-vMenu addons.json and add them to your current addons.json file. Then save.

![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/f4afcfe4-a4ab-4ef7-85b6-ed93b40833d1)

5. Open your permissions.cfg file, underneath `# add_ace builtin.everyone "vMenu.WeaponOptions.CombatShotgun" allow # xmas 2020 dlc (2189)` add these lines from the downloaded PF-vMenu.cfg

![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/88a65472-99d9-4a1d-ac6c-bf3ec6dc1d31)

In that same file, go to line 529 "VOICE CHAT OPTIONS MENU". Make sure it's setup like this.
![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/85511c9a-40e2-41a7-9ef2-b04aeb20157d)

Lastly, make a new line with these entries underneath the voice chat options.
![image](https://github.com/ProjectFairnessLabs/PF-vMenu/assets/95391751/f53732b9-35d7-4c68-b30f-e370b16b4c85)

And that's it! You finally updated your legacy vMenu into the PF-vMenu!

***

# Updating PF-vMenu
Updating PF-vMenu is a breeze. Just insert new lines as shown per new builds, and done.

While PF-vMenu v1.1.3 is still being worked on, it is HEAVILY required for you to upgrade to the latest vMenu v3.5.1-PF 0.1.2 version as it is the base of the menus. If you're on vMenu v3.5.1-PF 0.1.2, there is no need to upgrade to the same version. However, when PF-vMenu v1.1.3 is released, there will be an added/optional .txt file so you can add them to your permissions.cfg file. 

The plan is to include a previous version to the current version upgrade, in the form of a text file. This is still not finalized. 

Updated vMenu here: (if it comes out, goofy)