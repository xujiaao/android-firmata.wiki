1. [Download](https://www.vysor.io) and Install Vysor on your Computer

1. Power up the Android Things and Connect it:

    ````bash
    $ adb connect Android.local
    ````

1. Open Vysor, Click the "View" Button in the devices list:

    ![](images/Vysor.png)

1. [Download](https://github.com/xujiaao/android-firmata/releases/latest) and Install the Sample Application:

    ````bash
    $ adb install android-firmata-sample-release.apk
    ````

1. Start the Sample Application:

    ````bash
    $ adb shell am start -n com.xujiaao.android.firmata.sample/.SampleListActivity
    ````

1. Back to Vysor:

    ![](images/Vysor-Sample.png)

   

