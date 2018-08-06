1、Eventbus在系统4.x版本上出现 java.lang.NoClassDefFoundError: android/os/PersistableBundle的问题？
A: 在Activity页面，重写OnCreate和onSaveInstanceState方法的时候，重写protected修饰的方法，而不是public。具体原因还不清楚。