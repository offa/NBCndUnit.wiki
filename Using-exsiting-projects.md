Enabling Test Support for NetBeans projects created from existing C / C++ projects (eg. Makefile, CMake, …).

# 1. Project requirements

The project requires two defined make targets: 

 - `build-tests` – builds the tests, executed before running the tests (can be empty)
 - `test` – **runs** the tests _(using verbose output)_

_**Note:** `test` is a reserved target on Cmake – please see [A. Workaround for CMake](#a-workaround-for-cmake)._


# 2. Enable Test Support

In addition, the Netbeans Project configuration must contain a Test Files Folder. The project can be upgraded using the New File Wizzard for Unit Test / Test Main files.

1. Go to _**`New Files → Unit Tests → <select any>`**_
1. **Enable** _"Configure custom Project"_

#### New Unit Test:

![Unit Test](http://fs5.directupload.net/images/160724/4hjgp84x.png)

#### New Test Main:

![Test Main](http://fs5.directupload.net/images/160724/zzc44etu.png)


A Test Files folder is added to the NetBeans project – not visible at file level.

This step is needed only once per project, though doing this more than once has no effect.

***

# A. Workaround for CMake

To workaround the reserved `test`-Target:

1. _**Don't**_ call **`enable_testing()`**
1. Set Policy for [CMP0037](https://cmake.org/cmake/help/v3.0/policy/CMP0037.html) to `OLD`: **`cmake_policy(SET CMP0037 OLD)`** (related: [CMake #12960](https://cmake.org/Bug/view.php?id=12960))
