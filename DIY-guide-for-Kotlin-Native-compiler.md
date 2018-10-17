# DIY guide for Kotlin Native compiler
When working with Kotlin Native tools on Multi-Platform Projects, it is important to keep Kotlin comiler, Kotlin Native compiler and libraries your project depends on in sync.  Varios Kotlin libraries, such as serialization, ktor, couroutines, have their own release schedule.  If your project depends on several Kotlin libraries, upgrading to newer Kotlin Native toolchain may fail because the libraries may not be ready yet. This guide attempts to make sure that everything is in sync.

The steps below assume that the main dependency is [Ktor](https://github.com/ktorio/ktor) and the libraries it depends on.  There are many manual changes required, in the future I may look at automating the changes if time permits.

## **DISCLAIMER**
**THIS GUIDE IS PROVIDED "AS IS" AND ANY EXPRESSED OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE REGENTS OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS GUIDE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.**

## Build Kotlin Native compiler
Clone [Kotlin Native project](https://github.com/JetBrains/kotlin-native).  Change folder to where the project was cloned to and run
```
./gradlew dependencies:update
./gradlew bundle
```
If something does not work, refer to [README.md](https://github.com/JetBrains/kotlin-native/blob/master/README.md)  for details and troubleshooting.

Kotlin Native tools produced by the build are located in ```dist``` sub-folder.

## Build kotlin-native-gradle-plugin and publish it locally
Change folder to ```tools/kotlin-native-gradle-plugin``` and run
```
../../gradlew publishToMavenLocal
```

Check the plugin version in ```~/.m2``` folder.  It will look something like ```1.3.0-rc-151-native-1.0-dev```.  That's the version you need to use when applying ```kotlin-native-gradle-plugin```.  This also means the build process used version ```1.3.0-rc-151``` of the ```kotlin-gradle-plugin```, which you'll also be using later.

## For each project...
There are two main things required for each library you are planing to build locally:
- Applying correct kotlin-gradle-plugin
- Using locally built Kotlin Native compiler

All the details will be shown in the sections corresponding to each library below.  Here are the main details.

### Apply correct kotlin-gradle-plugin
In the root kotlin-native folder open ```gradle.properties``` file and locate the value of ```kotlinCompilerRepo``` property.  You will use it to point to Koltin Gradle Plugin repsitory URI.  The URI looks like</a>
```
https://teamcity.jetbrains.com/guestAuth/app/rest/builds/buildType:(id:Kotlin_130_CompilerAllPlugins),number:1.3.0-rc-151,tag:kotlin-native,pinned:true/artifacts/content/maven
```
instead of traditional
```
https://dl.bintray.com/kotlin/kotlin-eap
```
Also in ```gradle.properties``` locate the value of ```kotlinVersion``` property.  This is your new version of the Kotlin compiler and runtime, typically named ```kotlin_version``` in build scripts.

After making these changes, the Kotlin compiler and the Kotlin Native compiler versions are in sync.

### Use locally built Kotlin Native compiler
Open ```gradle.properties``` file of your project and set
```
konan.home=/path/to/kotlin-native/dist
```
where ```/path/to/kotlin-native``` is the folder you cloned Koltin Native project to.

## Build serialization runtime locally
Clone [serialization runtime library](https://github.com/Kotlin/kotlinx.serialization) and checkout ```eap13``` branch.  Make similar changes:
```diff
diff --git a/build.gradle b/build.gradle
index 408a2c8..fe804b2 100644
--- a/build.gradle
+++ b/build.gradle
@@ -28,7 +28,7 @@ buildscript {
         ext.serializationPluginVersion = property('plugin.version')
         ext.serializationCoordinates = "org.jetbrains.kotlin:kotlin-serialization"
     }
-    ext.eapChannel = 'https://dl.bintray.com/kotlin/kotlin-eap'
+    ext.eapChannel = 'https://teamcity.jetbrains.com/guestAuth/app/rest/builds/buildType:(id:Kotlin_130_CompilerAllPlugins),number:1.3.0-rc-151,tag:kotlin-native,pinned:true/artifacts/content/maven'
     ext.serializationRepo = 'https://kotlin.bintray.com/kotlinx'

     repositories {
diff --git a/gradle.properties b/gradle.properties
index 289ebe8..44323df 100644
--- a/gradle.properties
+++ b/gradle.properties
@@ -15,13 +15,15 @@
 #

 library.version=0.8.2-rc13
-kotlin.version=1.3.0-rc-131
+kotlin.version=1.3.0-rc-151
 kotlin.version.snapshot=1.3-SNAPSHOT
-plugin.version=1.3.0-rc-131
+plugin.version=1.3.0-rc-151
 plugin.version.snapshot=1.3-SNAPSHOT
-konan.version=1.3.0-rc-131
+konan.version=1.3.0-rc-151-native-1.0-dev

 native.deploy=false

 org.gradle.parallel=true
 org.gradle.caching=true
+
+konan.home=/path/to/kotlin-native/dist
```

Then run
```
./gradlew publishToMavenLocal -Pnative.deploy=true
```
to build serialization runtime and publish it locally.
## Build atomicFu locally
Clone [atomicFu library](https://github.com/Kotlin/kotlinx.atomicfu) and checkout ```master``` branch.  Make similar changes:
```diff
diff --git a/.gitignore b/.gitignore
index 02b84cf..1c59bfc 100644
--- a/.gitignore
+++ b/.gitignore
@@ -1,4 +1,5 @@
 .idea
 *.iml
 */target/*
-build
\ No newline at end of file
+build
+/.gradle
diff --git a/atomicfu-maven-plugin/build.gradle b/atomicfu-maven-plugin/build.gradle
index e5635ec..075ff03 100644
--- a/atomicfu-maven-plugin/build.gradle
+++ b/atomicfu-maven-plugin/build.gradle
@@ -40,7 +40,7 @@ task generatePomFile(dependsOn: [compileKotlin, ':atomicfu-transformer:publishTo
                     appendNode('repositories').with {
                         appendNode('repository').with {
                             appendNode('id', 'kotlin-eap')
-                            appendNode('url', 'https://kotlin.bintray.com/kotlin-eap')
+                            appendNode('url', 'https://teamcity.jetbrains.com/guestAuth/app/rest/builds/buildType:(id:Kotlin_130_CompilerAllPlugins),number:1.3.0-rc-151,tag:kotlin-native,pinned:true/artifacts/content/maven')
                         }
                     }
                 }
diff --git a/build.gradle b/build.gradle
index a1a579c..10cb081 100644
--- a/build.gradle
+++ b/build.gradle
@@ -1,9 +1,11 @@

 buildscript {
+    ext.kotlinPliginUrl="https://teamcity.jetbrains.com/guestAuth/app/rest/builds/buildType:(id:Kotlin_130_CompilerAllPlugins),number:1.3.0-rc-151,tag:kotlin-native,pinned:true/artifacts/content/maven"
     repositories {
         jcenter()
+        mavenLocal()
         maven { url "https://plugins.gradle.org/m2/" }
-        maven { url 'https://dl.bintray.com/kotlin/kotlin-eap' }
+        maven { url kotlinPliginUrl }
         maven { url 'https://dl.bintray.com/jetbrains/kotlin-native-dependencies' }
     }

@@ -18,7 +20,8 @@ buildscript {
 allprojects {
     repositories {
         jcenter()
-        maven { url 'https://kotlin.bintray.com/kotlin-eap' }
+        mavenLocal()
+        maven { url kotlinPliginUrl }
     }

     def deployVersion = properties['DeployVersion']
diff --git a/gradle.properties b/gradle.properties
index 4826d32..c9aee6b 100644
--- a/gradle.properties
+++ b/gradle.properties
@@ -1,8 +1,8 @@
 version = 0.11.10-SNAPSHOT
 group = org.jetbrains.kotlinx

-kotlin_version=1.3.0-rc-131
-kotlin_native_version=1.3.0-rc-131
+kotlin_version=1.3.0-rc-151
+kotlin_native_version=1.3.0-rc-151-native-1.0-dev
 asm_version=5.2
 slf4j_version=1.8.0-alpha2
 junit_version=4.12
@@ -20,3 +20,5 @@ mocha_headless_chrome_version=1.8.2
 mocha_teamcity_reporter_version=2.2.2
 source_map_support_version=0.5.3
 kotlin.incremental.multiplatform=true
+
+konan.home=/path/to/kotlin-native/dist
```
Then run
```
./gradlew publishToMavenLocal
```
## Build kotlinx-io locally
Clone [kotlinx-io](https://github.com/Kotlin/kotlinx-io) library and checkout ```master``` branch. Make similar changes:
```diff
diff --git a/build.gradle b/build.gradle
index fe15736..65365a1 100644
--- a/build.gradle
+++ b/build.gradle
@@ -1,18 +1,16 @@
 buildscript {
+    ext.kotlinPliginUrl = "https://teamcity.jetbrains.com/guestAuth/app/rest/builds/buildType:(id:Kotlin_130_CompilerAllPlugins),number:1.3.0-rc-151,tag:kotlin-native,pinned:true/artifacts/content/maven"
     repositories {
         if (kotlin_version.contains("eap") || kotlin_version.contains("-rc-") || kotlin_version.contains("-M")) {
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-eap-1.1' }
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-eap-1.2' }
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-eap' }
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-dev' }
+            maven { url kotlinPliginUrl }
         }
         if (kotlin_version.contains("dev")) {
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-dev' }
+            maven { url kotlinPliginUrl }
         }

         mavenLocal()
         mavenCentral()
-        maven { url 'https://dl.bintray.com/kotlin/kotlin-eap' }
+        maven { url "https://dl.bintray.com/kotlin/kotlin-eap" }
         maven { url "https://dl.bintray.com/jetbrains/kotlin-native-dependencies" }
     }
     dependencies {
@@ -46,13 +44,10 @@ static def platformOf(project) {
 allprojects {
     repositories {
         if (kotlin_version.contains("eap") || kotlin_version.contains("-rc-") || kotlin_version.contains("-M")) {
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-eap-1.1' }
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-eap-1.2' }
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-eap' }
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-dev' }
+            maven { url kotlinPliginUrl }
         }
         if (kotlin_version.contains("dev")) {
-            maven { url 'http://dl.bintray.com/kotlin/kotlin-dev' }
+            maven { url kotlinPliginUrl }
         }

         maven { url 'https://kotlin.bintray.com/kotlinx' }
@@ -71,7 +66,7 @@ allprojects {
         sourceSets {
             main {
                 component {
-                    targets = [ 'ios_arm64', 'ios_arm32', 'ios_x64', 'macos_x64', 'linux_x64', 'mingw_x64' ]
+                    targets = ['ios_arm64', 'ios_arm32', 'ios_x64', 'macos_x64', 'linux_x64', 'mingw_x64']
 //                    target 'ios_arm64', 'ios_arm32', 'ios_x64', 'macos_x64', 'linux_x64'
                     outputKinds = [KLIBRARY]
                 }
diff --git a/gradle.properties b/gradle.properties
index 310f23c..8f27b98 100644
--- a/gradle.properties
+++ b/gradle.properties
@@ -1,8 +1,10 @@
 group=org.jetbrains.kotlinx
-version=0.0.1-SNAPSHOT
+version=0.1.0-dev-15-SNAPSHOT

-kotlin_version=1.3.0-rc-131
-kotlin_native_version=1.3.0-rc-131
+kotlin_version=1.3.0-rc-151
+kotlin_native_version=1.3.0-rc-151-native-1.0-dev
 bintray_plugin_version=1.8.2-SNAPSHOT
-kotlinx_coroutines_version=0.30.2-eap13
-atomicFU_version=0.11.10-eap13
+kotlinx_coroutines_version=0.30.2-eap13-SNAPSHOT
+atomicFU_version=0.11.10-SNAPSHOT
+
+konan.home=/path/to/kotlin-native/dist
```
Then run
```
./gradlew publishToMavenLocal
```
## Build couroutines locally
Clone [coroutines libraries](https://github.com/Kotlin/kotlinx.coroutines) and checkout ```eap13``` branch.

Set JDK_16 environment variable before building coroutines library.  I simpl set it to point to the current Java 1.8 installation and it worked.  I'm not sure if Java 1.6 is really required.
```bash
export JDK_16=/Library/Java/JavaVirtualMachines/jdk1.8.0_91.jdk/Contents/Home
```
Make similar changes:
```diff
diff --git a/build.gradle b/build.gradle
index 3911a668..605d570a 100644
--- a/build.gradle
+++ b/build.gradle
@@ -4,6 +4,7 @@

 buildscript {
     ext.useKotlinSnapshot = rootProject.properties['kotlinSnapshot'] != null
+    ext.kotlinPliginUrl = "https://teamcity.jetbrains.com/guestAuth/app/rest/builds/buildType:(id:Kotlin_130_CompilerAllPlugins),number:1.3.0-rc-151,tag:kotlin-native,pinned:true/artifacts/content/maven"
     if (useKotlinSnapshot) {
         ext.kotlin_version = '1.2-SNAPSHOT'
         repositories {
@@ -12,9 +13,10 @@ buildscript {
     }
     repositories {
         jcenter()
+        mavenLocal()
         maven { url "https://kotlin.bintray.com/kotlinx" }
         maven { url "https://kotlin.bintray.com/kotlin-dev" }
-        maven { url "https://kotlin.bintray.com/kotlin-eap" }
+        maven { url kotlinPliginUrl }
         maven { url "https://jetbrains.bintray.com/kotlin-native-dependencies" }
         maven { url "https://plugins.gradle.org/m2/" }
     }
@@ -54,7 +56,8 @@ allprojects {

     repositories {
         jcenter()
-        maven { url "https://kotlin.bintray.com/kotlin-eap" }
+        mavenLocal()
+        maven { url kotlinPliginUrl }
         maven { url "https://kotlin.bintray.com/kotlinx" }
     }
 }
diff --git a/gradle.properties b/gradle.properties
index 2c853de4..900d9650 100644
--- a/gradle.properties
+++ b/gradle.properties
@@ -1,12 +1,12 @@
 # Kotlin
 version=0.30.2-eap13-SNAPSHOT
 group=org.jetbrains.kotlinx
-kotlin_version=1.3.0-rc-131
-kotlin_native_version=1.3.0-rc-131
+kotlin_version=1.3.0-rc-151
+kotlin_native_version=1.3.0-rc-151-native-1.0-dev

 # Dependencies
 junit_version=4.12
-atomicFU_version=0.11.10-eap13
+atomicFU_version=0.11.10-SNAPSHOT
 html_version=0.6.8
 lincheck_version=1.9
 dokka_version=0.9.16-rdev-2-mpp-hacks
@@ -22,3 +22,5 @@ mocha_teamcity_reporter_version=2.2.2
 source_map_support_version=0.5.3

 kotlin.incremental.multiplatform=true
+
+konan.home=/path/to/kotlin-native/dist
```
Then run
```
./gradlew publishToMavenLocal
```
## Build Ktor locally
Clone [Ktor](https://github.com/ktorio/ktor) and checkout ```master``` branch.  Make similar changes:
```diff
diff --git a/build.gradle b/build.gradle
index a3de2654..7f5a7bec 100644
--- a/build.gradle
+++ b/build.gradle
@@ -1,11 +1,12 @@
 buildscript {
     ext.kotlin_repository = {
         if (kotlin_version.endsWith('-SNAPSHOT')) return 'https://oss.sonatype.org/content/repositories/snapshots'
-        return 'http://dl.bintray.com/kotlin/kotlin-eap'
+        return 'https://teamcity.jetbrains.com/guestAuth/app/rest/builds/buildType:(id:Kotlin_130_CompilerAllPlugins),number:1.3.0-rc-151,tag:kotlin-native,pinned:true/artifacts/content/maven'
     }()

     repositories {
         jcenter()
+        mavenLocal()
         maven { url 'https://plugins.gradle.org/m2/' }
         maven { url kotlin_repository }
         maven { url 'https://dl.bintray.com/jetbrains/kotlin-native-dependencies' }
diff --git a/gradle.properties b/gradle.properties
index 8782ca55..0e76d75f 100644
--- a/gradle.properties
+++ b/gradle.properties
@@ -1,16 +1,16 @@
 # sytleguide
 kotlin.code.style=official
 # config
-version=0.9.4-SNAPSHOT
+version=1.0.0-alpha-3-SNAPSHOT
 kotlin.incremental.multiplatform=true
 # kotlin
-kotlin_version=1.3.0-rc-131
-kotlin_native_version=1.3.0-rc-131
+kotlin_version=1.3.0-rc-151
+kotlin_native_version=1.3.0-rc-151-native-1.0-dev
 # kotlin libraries
-kotlinx_io_version=0.1.0-alpha-17-rc13
+kotlinx_io_version=0.1.0-dev-15-SNAPSHOT
 serialization_version=0.8.2-rc13
-coroutines_version=0.30.2-eap13
-atomic_fu_version=0.11.10-eap13
+coroutines_version=0.30.2-eap13-SNAPSHOT
+atomic_fu_version=0.11.10-SNAPSHOT
 # server
 netty_version=4.1.24.Final
 netty_tcnative_version=2.0.8.Final
@@ -27,3 +27,5 @@ bintray_plugin_version=1.8.2-SNAPSHOT
 # third-party
 gson_version=2.8.5
 okhttp_version=3.11.0
+
+konan.home=/path/to/kotlin-native/dist
```
Then run
```
./gradlew publishToMavenLocal
```
