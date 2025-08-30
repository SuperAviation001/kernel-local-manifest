repo sync common-android14-6.1 branch of kernel/manifest in a repo

Copy the local manifest to .repo/local_manifests/local_manifest.xml
Repo sync again to get all of the Tetris repo synced (or just sync it with local manifest the first time)

and then just run:
``
 kernel_device_modules-6.1/build.sh
``
