Check the following video for running CastScreen on Mazda infotainment system, the latency is very very low.  
https://www.youtube.com/watch?v=gGv_QgLWhd0&feature=youtu.be

Here is the binary of castscreen receiver and APP.
* [castscreen_mazda_20160206.tgz](https://mega.nz/#!iEpkDChI!cUqoYEsITqlPyPGWvbROOrM-49t0IXPY_6zBwthpA_4)
* [CastScreen Android APP](https://mega.nz/#!bAwVxDLJ!xm7b_7SPsH_lKfM4k-YvZYK23ue-_nzxuUcdXMmx3-M)

Steps to try CastScreen on your infotainment system.

1. Download and decompress the file "castscreen_mazda_20160206.tgz.tgz"
2. Install the CastScreen(castscreen-1.0.apk) Android APP on your Android device and enable debug mode on your device
3. Put the "adb", "cs_receiver_conn_arm", "wait_adb_arm.sh" into your Mazda infotainment system
4. Change mode of these files "# chmod 755 adb wait_adb_arm.sh cs_receiver_conn_arm"
4. Execute "# ./wait_adb_arm.sh"
5. Connect your Android device with USB cable
6. On Android, launch CastScreen, change setting to H264, 800x600@160, and 1 Mbps, then select server mode then tap Start on right-up corner
7. Wait about 3 seconds
8. Here you go