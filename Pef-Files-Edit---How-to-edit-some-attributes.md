You gonna need 3 archives:
1. [Notepad++ 32Bits](https://notepad-plus-plus.org/download/v7.5.8.html) 
1. [Hex Editor Extension](https://sourceforge.net/projects/npp-plugins/files/Hex%20Editor/Hex%20Editor%20Plugin%20v0.9.5/HexEditor_0_9_5_UNI_dll.zip/download)
1. [Pef Decryptor](https://github.com/Dareqaaaaa/PointBlankTools/releases/download/PEFDecryptor/PEFDecryptor.7z)
1. Some Hex Calculator.

1. How to add this plugin to notepad++:
1. Go to notepad++ folder.
1. Extract the DLL into plugins folder.

# Pef Files Edit

+  Extract the file Weapon.pef from Script.i3pack.
+  Decrypt this PEF using PEF Decryptor.
+  After this, you can see a new file (Weapon.pef.dec). Open this using Notepad++.
+  Now click on Plugins > HEX-Editor > View in Hex. 
+  ![zt5vfkf](https://user-images.githubusercontent.com/112254333/187078292-e65603fd-3b97-4034-abea-19638f39522e.png)
+  Now you need to find the weapon you want to edit, lets edit K-1. You need to put `TRN3` on the name, so lets search for `K-1TRN3`.
+  ![ddazMYj](https://user-images.githubusercontent.com/112254333/187078599-5cf48d25-1567-4822-9439-2132f48d3aa6.png)
+  Now lets look for something to edit, lets suppose you wanna edit the Vertical Recoil. Let's go up the page a bit and look for anything that has to do with vertical recoil.
+  ![Vertical Recoil](https://user-images.githubusercontent.com/112254333/187078661-ed6b0db7-520a-4937-977e-55820f7ef788.png)
+  We found this, RecoilVertMax. We need to edit this values:
+  ![RecoilVertMax](https://user-images.githubusercontent.com/112254333/187078769-311271b6-dd65-4e2e-a915-0ae55c0aac31.png)
+  *My file is already edited, your file gonna show more values before this, but is the same value.
+  We have only 4 Hex values `00 00 e8 40`, it's is `7.25`. This is the factor used in the math of the game. When we change it to 0, the recoil stay at 0 too.
+  Lets change it to 0, you just need to replace this `00 00 e8 40` for `00 00 00 00`.
+  After this, you can save the file and open the pef decryptor. But now change the option to (Encrypt).
+  Rename the file (Weapon.pef-) to (Weapon.pef) and replace into Script.i3pack.
+  Do the same process to add a pack into PB. 

## What you can Edit:

+  Ext_RecoilVertFactor - Extension vertical recoil change to `00 00 00 00`
+  Ext_RecoilHorzFactor - Extension horizontal recoil change to `00 00 00 00`
+  RecoilVertMax - Maximum vertical recoil change to `00 00 00 00`
+  RecoilVertAngle - Vertical recoil angle change to `00 00 00 00`
+  RecoilHorzMax - Maximum horizontal Recoil change to `00 00 00 00`
+  RecoilHorzAngle - Vertical horizontal angle change to `00 00 00 00`
+  Deviation - Deviation change to `00 00 00 00`
+  FireBulletCount - Number of bullets per shot. Change to `0A`, more than this can crash your game
+  Range - Bullet distance.
+  Explosion_Range - If you increase the grenade, it raises the range of damage