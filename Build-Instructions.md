AOSP uses a prebuilt version of Clang to build, so we first need to build pagerando-capable Clang, then use that to build the rest of AOSP.

Note: many commands below (`repo sync` and `make` in particular) take a `-jN` parameter. I've omitted these, so don't forget to add them back in.

# LLVM Build

We recommend using a completely separate checkout of the AOSP tree for working on LLVM so that you don't have to switch the main tree back and forth. Checking out just the `llvm` branch results in a much smaller source tree (< 20G) so it's not a huge disk sink. In the following, I'll distinguish the path to the llvm AOSP checkout as `$AOSP_LLVM` and the main (master) checkout as `$AOSP_MAIN`.

Checkout the `llvm` branch of Android:

    cd $AOSP_LLVM
    repo init -u https://android.googlesource.com/platform/manifest -b llvm-toolchain
    repo sync

Add the immunant github repos as remotes for the relevant repos (this step should be rolled into a custom manifest xml at some point).

    cd toolchain/llvm
    git remote add immunant git@github.com:immunant/android_llvm.git
    git fetch immunant
    git checkout -b pagerando immunant/pagerando
    cd ../../toolchain/clang
    git remote add immunant git@github.com:immunant/android_clang.git
    git fetch immunant
    git checkout -b pagerando immunant/pagerando
    cd ../../toolchain/binutils
    git remote add immunant git@github.com:immunant/android_binutils.git
    git fetch immunant
    git checkout -b pagerando immunant/pagerando

At this point `repo status` in `$AOSP_LLVM` should return the following:

    $ repo status
    project toolchain/clang/                        branch pagerando
    project toolchain/llvm/                         branch pagerando
    project toolchain/binutils/                     branch pagerando

Android includes a python script that automatically builds a release version of LLVM/Clang:

    toolchain/llvm_android/build.py

Adding `--no-build-windows` is recommended to save time.

The entire `out/stage2-install` directory should be copied to prebuilts of the main AOSP checkout:

    mkdir $AOSP_MAIN/prebuilts/clang/host/linux-x86/clang-pagerando/
    cp -a out/stage2-install/* $AOSP_MAIN/prebuilts/clang/host/linux-x86/clang-pagerando/

You should enable gold on arm64 by default using the following patch in `toolchain/binutils`:

```patch
--- a/build.py
+++ b/build.py
@@ -98,11 +98,10 @@ def configure(arch, host, install_dir, src_dir):
 
     if arch == 'arm64':
         configure_args.append('--enable-fix-cortex-a53-835769')
-        configure_args.append('--enable-gold')
-    else:
-        # Gold for aarch64 currently emits broken debug info.
-        # https://issuetracker.google.com/70838247
-        configure_args.append('--enable-gold=default')
+
+    # Gold for aarch64 currently emits broken debug info.
+    # https://issuetracker.google.com/70838247
+    configure_args.append('--enable-gold=default')
 
     env = {}
```

This should also be added to `$ASOP_LLVM/.repo/manifests/default.xml`:
```patch
diff --git a/default.xml b/default.xml
index 403a63f..60fee42 100644
--- a/default.xml
+++ b/default.xml
@@ -10,6 +10,7 @@
 
   <!-- Core LLVM toolchain components -->
   <project path="bionic" name="platform/bionic" />
+  <project path="ndk" name="platform/ndk" />
   <project path="toolchain/binutils" name="toolchain/binutils" />
   <project path="toolchain/llvm" name="toolchain/llvm" />
   <project path="toolchain/llvm_android" name="toolchain/llvm_android" />

```


To build our patched version of gold, use the following script:

    toolchain/binutils/build.py --arch arm64 --host linux
    toolchain/binutils/build.py --arch arm --host linux

After building binutils, copy the newly built binutils into the AOSP prebuilts:

    rsync -r out/binutils/linux/arm64/install/binutils-arm64-linux/* $AOSP_MAIN/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/
    rsync -r out/binutils/linux/arm/install/binutils-arm-linux/* $AOSP_MAIN/prebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9/

### Debug version of Clang ###

The following build script invocation builds a debug version of Clang and the LLVM LTO plugin into the `out-debug/` output directory, if you need it for debugging:

    OUT_DIR=out-debug toolchain/llvm/android/build.py --no-build-windows --skip-package --debug

# AOSP Build

Initialize a checkout of the master branch of AOSP:

    cd $AOSP_MAIN
    repo init -u https://android.googlesource.com/platform/manifest -b master
    repo sync

Add the immunant github repos as remotes for the relevant repos (this step should be rolled into a custom manifest xml at some point).

    cd $AOSP_MAIN/bionic
    git remote add immunant git@github.com:immunant/android_bionic.git
    git fetch immunant
    git checkout -b pagerando immunant/pagerando
    cd $AOSP_MAIN/build/make
    git remote add immunant git@github.com:immunant/android_build_make.git
    git fetch immunant
    git checkout -b pagerando immunant/pagerando
    cd $AOSP_MAIN/build/soong
    git remote add immunant git@github.com:immunant/android_build_soong.git
    git fetch immunant
    git checkout -b pagerando immunant/pagerando

Various bits of AOSP need to be patched for compatibility with pagerando. Rather than keeping separate repos for each of these changes, we have a temporary patch repo containing git patches for these various repos at https://github.com/immunant/android_patches. Generating and applying these patches should probably be scripted at some point. Apply these patches (probably with `git am`).

Build (in `$AOSP_MAIN`):

    make -j8 LLVM_PREBUILTS_VERSION=clang-pagerando LLVM_RELEASE_VERSION=7.0.2 PAGERANDO=true USE_CLANG_LLD=false


# Updating (repo sync)

## TL;DR

Please read the warnings below at least once...

Make sure all local changes are committed to a new temp branch. `repo sync -d` will reset to aosp/master and you will need to check out pagerando branches

    repo sync -d
    repo checkout pagerando
    (cd build/soong; git fetch immunant; git reset --hard immunant/pagerando)
    (cd build/make; git fetch immunant; git reset --hard immunant/pagerando)
    (cd bionic; git fetch immunant; git reset --hard immunant/pagerando)

Same for LLVM dev checkout, except need to reset binutils:

    (cd toolchain/binutils; git fetch immunant; git reset --hard immunant/pagerando)

Then `git pull` toolchain/llvm and toolchain/clang:

    (cd toolchain/llvm; git pull immunant pagerando)
    (cd toolchain/clang; git pull immunant pagerando)

## Vendor Binaries
Remember those proprietary device binaries that you had to download and extract when setting up AOSP?  
After a `repo sync` check if there are new versions available. Delete the old binaries (`rm -r vendor/`) before extracting the new ones.  
https://developers.google.com/android/blobs-preview

## Details

We try to keep these repos synced with upstream, but this means that the `pagerando` branches of our AOSP repos will be repeatedly rebased against master. To update the following repos, make sure to use git fetch+reset instead of git fetch+merge (pull) because they will be force pushed to github. :warning: Do not reset with any changes or commits that are not upstream. Be sure to create a new temp branch to save these changes before updating! :warning:

- android_build_soong
- android_build_make
- android_bionic
- android_binutils

For example:

    cd bionic
    git checkout pagerando
    # CHECK FOR CHANGES and create a temp branch to save any unpushed changes.
    git fetch immunant
    git reset --hard immunant/pagerando

Rather than rebasing the LLVM/Clang repos, we merge in upstream AOSP changes. The LLVM repos have too many changes to rebase each time we resync. These repos can be pulled down normally from github and will be kept in sync with the other Immunant AOSP repos.