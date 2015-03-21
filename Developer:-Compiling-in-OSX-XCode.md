# What you'll need

* OSX 10.5+ (Intel-based)
* [Xcode](https://developer.apple.com/xcode/downloads/)
* [SDL 1.2](https://www.libsdl.org/release/SDL-1.2.15.dmg)
* [SDL image 1.2](http://www.libsdl.org/projects/SDL_image/release/SDL_image-1.2.12.dmg)
* [SDL mixer 1.2](https://www.libsdl.org/projects/SDL_mixer/release/SDL_mixer-1.2.12.dmg)
* [SDL ttf 2.0](http://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-2.0.12.dmg)

The SDL frameworks belong in `/Library/Frameworks` or `<YourHome>/Library/Frameworks`

# Xcode configuration

**Build Phase > Link Binary With Libraries**
```
Cocoa.framework
SDL.framework
SDL_image.framework
SDL_mixer.framework
SDL_ttf.framework
```

**Build Phase > Copy Bundle Resources**
```
images .. in <your-git-checkout>
fonts .. in <your-git-checkout>
music .. in <your-git-checkout>
levels .. in <your-git-checkout>
```
**Apple LLVM 6.0 - Language - C++**
```
C++ Language Dialect: GNU++11
C++ Standard Library: libc++ 
```
**Apple LLVM 6.0 - Language - Objective-C**
```
Objective-C Automatic Reference Counting: NO
```

# Help, something's not working!
Most of the set up required is not specific to our game. If you get stuck, there are many guides online to step you through the process of setting up SDL and Xcode.

* [Lazyfoo Productions: Setting up SDL in Xcode](http://lazyfoo.net/SDL_tutorials/lesson01/mac/xcode/index.php)
* [No Quarter Arcade: Xcode SDL setup](http://www.noquarterarcade.com/xcode-sdl-development-setup)