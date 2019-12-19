![Apple Logo](https://user-images.githubusercontent.com/2717016/70519799-d42e1900-1b3c-11ea-8966-4a6064fcb8e9.png)

# OS Compatibility

The flic2lib.framework's Deployment Target (minimum OS version) is iOS 12.0.

If you intend to use this framework within an application that supports an older version of iOS then you will need to set the framework as `Optional` under the `Link Binary With Libraries` section of your project's **Build Phases**.

After that you should make sure to wrap any call to the framework within an `if (@available(iOS 12, *))` statement.

***