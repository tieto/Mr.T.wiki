**AOSP Platform Manifest comes out and please use it for ramp-up dev.**<br>
//fetch code<br>
repo init -u git@github.com:boworking/platform_manifest.git -b  rampup_dev_5.0.2.r3 <br>
repo sync -c <br>

//build image<br>
source build/envsetup.sh <br>
lunch aosp_hammerhead-userdebug<br>
make -j12<br>

//sync AFK code<br>
repo sync frameworks/base<br>

//Check remote URL<br>
git remote -v<br>

//Push changes on rampup branch<br>
git push github HEAD:rampup_dev_5.0.2.r3_base<br>


FYI.<br>
rampup_dev_5.0.2.r3 is the branch on platform manifest project for rampup.<br>
rampup_dev_5.0.2.r3_base is the branch on platform frameworks base project for rampup.<br>
github here defined AS https://github.com/boworking/platform_frameworks_base (fetch/Push)<br>

Note: frameworks/base is the current path where to update code and if you should update code on other paths, <br>please following the **[HowTo-setup-ramp-up-Git-Server-Guilde](https://docs.google.com/presentation/d/161PvszSXbaUBBxTQqRVDLd9gCzB3gVcZKASrta-6Lqo/edit#slide=id.g58d39dc01_0_43)** to modify the platform manifest. Feel fee to ask me if any help.<br>