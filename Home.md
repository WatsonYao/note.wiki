
adb shell dumpsys window windows | grep -E 'mCurrentFocus|mFocusedApp'

po [[[[UIApplication sharedApplication] keyWindow] rootViewController] _printHierarchy]
