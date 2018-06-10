*. [Download](https://www.vysor.io) and Install Vysor on your Computer

*. Power up the Android Things and Connect it:

    ````bash
    $ adb connect Android.local
    ````

3. Open Vysor, Click the "View" Button in the devices list:

  ![](images/Vysor.png)

4. [Download](https://github.com/xujiaao/android-firmata/releases/latest) and Install the Sample Application:

  ````bash
  $ adb install android-firmata-sample-release.apk
  ````

5. Start the Sample Application:

  ````bash
  $ adb shell am start -n com.xujiaao.android.firmata.sample/.SampleListActivity
  ````

6. Back to Vysor:

  ![](images/Vysor-Sample.png)

   

