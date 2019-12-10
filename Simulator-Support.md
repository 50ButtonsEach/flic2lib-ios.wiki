![Apple Logo](https://user-images.githubusercontent.com/2717016/70519799-d42e1900-1b3c-11ea-8966-4a6064fcb8e9.png)

# Simulator Support

The `flic2lib.framework` itself does not contain slices (binaries) for x86 and i386 (iOS Simulator). The reason for this is that Apple does not allow frameworks to be submitted to App Store if they contain such slices. This means that if we were to add those slices to the framework then they would have to be removed again before App Store submission by adding a build script to the project's Build Phases.

Instead of forcing all our users to do this, we opted to include a *Simulator Wrapper* that automatically adds a fake flic2lib implementation when Xcode is building for x86 and i386.

So, for those who want to run the framework in the simulator, please follow these steps to use the wrapper:

1. Include the files inside the `simulator-wrapper` folder to your project.
	
2. On all the places in your code where you would otherwise import flic2lib you should now import the wrapper instead. In other words, replace `#import <flic2lib/flic2lib.h>` with `#import "flic2libWrapper.h"`. Of course, the file path will depend on how you have configured your project.
	
	For example, if you have the *flic2lib-ios* repository as a git submodule in your project root then it might look like this `#import "../flic2lib-ios/simulator-wrapper/flic2libWrapper.h"`.
3. Make sure that both `FLICManagerSimulator.m` and `FLICButtonSimulator.m` are added to the *Compile Sources* in your project *Build Phases*.


