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
diff --git a/build.py b/build.py
index 4a4f0981f48..3100a50e1c1 100755
--- a/build.py
+++ b/build.py
@@ -91,11 +91,9 @@ def configure(arch, host, install_dir, src_dir):
 
     if arch == 'arm64':
         configure_args.append('--enable-fix-cortex-a53-835769')
-        configure_args.append('--enable-gold')
-    else:
-        # Gold for aarch64 currently emits broken debug info.
-        # https://issuetracker.google.com/70838247
-        configure_args.append('--enable-gold=default')
+    # Gold for aarch64 currently emits broken debug info.
+    # https://issuetracker.google.com/70838247
+    configure_args.append('--enable-gold=default')
 
     if not is_windows:
         # Multithreaded linking is implemented with pthreads, which we
```

To build our patched version of gold, use the following script:

    toolchain/binutils/build.py --arch arm64 --host linux
    toolchain/binutils/build.py --arch arm --host linux

After building binutils, copy the newly built binutils into the AOSP prebuilts:

    cp -a out/binutils/linux/arm64/install/binutils-arm64-linux/* $AOSP_MAIN/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/
    cp -a out/binutils/linux/arm/install/binutils-arm-linux/* $AOSP_MAIN/prebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9/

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

Disable pagerando for a couple of libraries that hit bugs by applying (`git apply -` reads a diff from stdin) the following patches:

`external/compiler-rt`
```diff
diff --git a/Android.bp b/Android.bp
index 6c03e4b4c..aafd0c4e7 100644
--- a/Android.bp
+++ b/Android.bp
@@ -64,6 +64,13 @@ cc_library_static {
             enabled: true,
         },
     },
+
+    // Hitting https://sourceware.org/bugzilla/show_bug.cgi?id=19976 when
+    // building with LTO. Disable pagerando for now.
+    pagerando: false,
+    // Also need to explicitly disable LTO because this is both a library by
+    // itself and a static dependency.
+    lto: false,
 }
 
 //=====================================================================
```

`external/selinux`
```diff
diff --git a/libselinux/Android.bp b/libselinux/Android.bp
index 65607d1b..7388bb9c 100644
--- a/libselinux/Android.bp
+++ b/libselinux/Android.bp
@@ -189,6 +189,9 @@ cc_library {
     shared: {
         shared_libs: ["libpcre2"],
     },
+
+    // FIXME: libselinux can't compile with LTO?
+    pagerando: false,
 }
 
 cc_binary_host {

```

`external/skia`
```diff
diff --git a/Android.bp b/Android.bp
index a581b0a53..75b466c88 100644
--- a/Android.bp
+++ b/Android.bp
@@ -721,6 +721,9 @@ cc_library {
                 "src/opts/SkBlitRow_opts_arm_neon.cpp",
                 "src/opts/SkOpts_neon.cpp",
             ],
+
+            // libskia has too many segments when pagerando is enabled
+            pagerando: false,
         },
 
         mips: {
```

`external/vixl`
```diff
diff --git a/Android.bp b/Android.bp
index ebf00aba..22970753 100644
--- a/Android.bp
+++ b/Android.bp
@@ -99,6 +99,10 @@ cc_defaults {
         "-DVIXL_INCLUDE_TARGET_A64",
         ],
     srcs: ["src/aarch64/*.cc"],
+
+    // AArch64 libvixl is broken with LTO. See
+    // https://issuetracker.google.com/issues/64359573
+    pagerando: false,
 }
 
 cc_defaults {
```


Build (in `$AOSP_MAIN`):

    make -j8 LLVM_PREBUILTS_VERSION=clang-pagerando PAGERANDO=true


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

Then `git pull` external/llvm and external/clang:

    (cd external/llvm; git pull immunant pagerando)
    (cd external/clang; git pull immunant pagerando)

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