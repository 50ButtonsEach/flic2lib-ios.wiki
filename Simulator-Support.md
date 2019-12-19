![Apple Logo](https://user-images.githubusercontent.com/2717016/70519799-d42e1900-1b3c-11ea-8966-4a6064fcb8e9.png)

# Simulator Support

The `flic2lib.framework` itself does not contain slices (binaries) for x86 and i386 (iOS Simulator). The reason for this is that Apple does not allow frameworks to be submitted to App Store if they contain such slices (so called Fat Binaries). This means that if we were to include those slices to the framework then they would have to be removed again before App Store submission by adding a build script to the project's Build Phases.

Instead of forcing all our users to do this, we opted to include a *Simulator Wrapper* that automatically adds a fake flic2lib implementation when Xcode is building for x86 and i386.

All this does is that it adds dummy implementations of the FLICManager and FLICButton interfaces so that the compiler will not complain about missing interface implementations.

So, for those who want to run the framework in the simulator, all you need to do is to import the files inside the `simulator` folder to your project. This would be `FLICManagerSimulator.m` and `FLICButtonSimulator.m`.

The implementations within those files are wrapped within `#if TARGET_OS_SIMULATOR` macros so there is no risk of accidentally adding duplicate implementations.

Please note that you will get a warning while building for the simulator that lets you know that the flic2lib.framework will be ignored:

![Ignoring flic2lib in simulator](https://user-images.githubusercontent.com/2717016/71010533-4b8b1c00-20ec-11ea-8eba-39ef1240670b.png)

**Note:** If you are importing these files into a Swift application then you should not create a bridging header since all the headers are already contained within the framework.

***