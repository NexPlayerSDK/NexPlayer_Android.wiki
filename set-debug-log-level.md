for general log setting
```java
int logLevel = 1;
mNexALFactory.init(this, android.os.Build.MODEL, NexPlayer.NEX_DEVICE_USE_AUTO, logLevel, 1);
mNexPlayer.init(this, logLevel);
```

for dump contents
```java
int logLevel = 4;
mNexALFactory.init(this, android.os.Build.MODEL, NexPlayer.NEX_DEVICE_USE_AUTO, logLevel, 1);
mNexPlayer.init(this, logLevel);
mNexPlayer.setDebugLogs( -1, -1, 11 );
mNexPlayer.setProperties(36, 0x12);
mNexPlayer.setProperties(37, /*Please put DumpPath here*/ "/sdcard/framedump/"); 
```