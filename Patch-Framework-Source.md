## 1. Use HAL_PIXEL_FORMAT_BGRA_8888
Currently mesa3d vc4 (OpenGL library) build is supporting only HAL_PIXEL_FORMAT_BGRA_8888.
Hence, apply following patch under frameworks/native.
```
--- a/opengl/libs/EGL/eglApi.cpp
opengl/libs/EGL/eglApi.cpp
@@ line 496 @@ EGLSurface eglCreateWindowSurface(  EGLDisplay dpy, EGLConfig config,
         cnx->egl.eglGetConfigAttrib(iDpy, config, EGL_ALPHA_SIZE, &a);
         if (a > 0) {
             // alpha-channel requested, there's really only one suitable format
-            format = HAL_PIXEL_FORMAT_RGBA_8888;
+            format = HAL_PIXEL_FORMAT_BGRA_8888;
         } else {
@@ line 1860 @@ EGLClientBuffer eglCreateNativeClientBufferANDROID(const EGLint *attrib_list)
     // Validate format.
     if (red_size == 8 && green_size == 8 && blue_size == 8) {
         if (alpha_size == 8) {
-            format = HAL_PIXEL_FORMAT_RGBA_8888;
+            format = HAL_PIXEL_FORMAT_BGRA_8888;
         } else {

```
