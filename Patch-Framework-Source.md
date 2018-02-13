#### Note that all these patches are already added into the github source

## 1. Use HAL_PIXEL_FORMAT_BGRA_8888
Currently mesa3d vc4 (OpenGL library) build is supporting only HAL_PIXEL_FORMAT_BGRA_8888.
Hence, apply the following patch under frameworks/native.
```
--- a/opengl/libs/EGL/eglApi.cpp
opengl/libs/EGL/eglApi.cpp
@@ line 499 @@ EGLSurface eglCreateWindowSurface(  EGLDisplay dpy, EGLConfig config,
         cnx->egl.eglGetConfigAttrib(iDpy, config, EGL_ALPHA_SIZE, &a);
         if (a > 0) {
             // alpha-channel requested, there's really only one suitable format
-            format = HAL_PIXEL_FORMAT_RGBA_8888;
+            format = HAL_PIXEL_FORMAT_BGRA_8888;
         } else {
@@ line 1863 @@ EGLClientBuffer eglCreateNativeClientBufferANDROID(const EGLint *attrib_list)
     // Validate format.
     if (red_size == 8 && green_size == 8 && blue_size == 8) {
         if (alpha_size == 8) {
-            format = HAL_PIXEL_FORMAT_RGBA_8888;
+            format = HAL_PIXEL_FORMAT_BGRA_8888;
         } else {

```
It is a simplified version of android-x86 patch : https://sourceforge.net/p/android-x86/frameworks_native/ci/ea788ff0c6ca445fc8e7f634cd19ec9bca738830

## 2. Enable GLSurfaceView
Currently mesa3d vc4 build is supporting only following formats.
- RGB 565, Alpha 0, Depth 24 or 0, Stencil 8 or 0
- RGB 888, Alpha 8, Depth 24 or 0, Stencil 8 or 0
- Hence, apply the following patch under frameworks/base, to modify default EGL config.
```
opengl/java/android/opengl/GLSurfaceView.java
@@ line 995 @@ public class GLSurfaceView extends SurfaceView implements SurfaceHolder.Callback
         public SimpleEGLConfigChooser(boolean withDepthBuffer) {
-            super(8, 8, 8, 0, withDepthBuffer ? 16 : 0, 0);
+            super(8, 8, 8, 8, withDepthBuffer ? 24 : 0, 0);
         }

```
## 3. Enable SW video decoder
HW Video Decoder is not ready yet. SW mode could be used by applying the following patch under frameworks/av - with limited size & performance.
```
media/libstagefright/colorconversion/SoftwareRenderer.cpp
@@ line 113 @@ void SoftwareRenderer::resetFormatIfChanged(const sp<AMessage> &format) {
     case OMX_TI_COLOR_FormatYUV420PackedSemiPlanar:
     {
-            halFormat = HAL_PIXEL_FORMAT_YV12;
-            bufWidth = (mCropWidth + 1) & ~1;
-            bufHeight = (mCropHeight + 1) & ~1;
         break;
     }

```
## 4. Avoid screen flashing
On eng build, Strict mode behavior - flash screen when apps do long operations on main thread - is enabled by default. We can avoid it by applying following patch under frameworks/base. This option could be turned on via Settings -> Developer options -> Strict mode enabled.
```
core/java/android/os/StrictMode.java
@@ line 1080 @@ public final class StrictMode {
     if (IS_ENG_BUILD) {
-            doFlashes = true;
     }

```
## 5. Runtime Error - Settings Crash
Try applying the following patch under frameworks/base.
```
packages/SettingsLib/src/com/android/settingslib/drawer/SettingsDrawerActivity.java
@@ line 265 @@
    public void showMenuIcon() {
+       if (getActionBar() == null) return;
        mShowingMenu = true;
@@ line 324 @@
    for (int i = userHandles.size() - 1; i >= 0; i--) {
-       if (mUserManager.getUserInfo(userHandles.get(i).getIdentifier()) == null) {
+       if (mUserManager != null && mUserManager.getUserInfo(userHandles.get(i).getIdentifier()) == null) {
            if (DEBUG) {

```
## 6. Bluetooth HCI time-out error
Try applying the following patch under hardware/broadcom/
```
libbt/src/hardware.c
@@ Line 232 @@
 static const fw_settlement_entry_t fw_settlement_table[] = {
     {"BCM43241", 200},
     {"BCM43341", 100},
+    {"BCM43430A1", 1000},
     {(const char *) NULL, 100}  // Giving the generic fw settlement delay setting.
 };

```
From https://github.com/android-rpi/device_brcm_rpi3/issues/36