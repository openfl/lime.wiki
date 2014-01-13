Video
=====

 * Update for SDL 2.0.1 support of retina display on Mac
 * Revisit resolution mode switching, see if SDL 2.0.1 can do this reliably (support in 2.0.0 was too unreliable)
 * Support pre-multiplied alpha textures and blending
 * Support user-programmable shaders for managed surfaces (OpenFL)
 * Support full rotation for managed TextField surfaces (OpenFL)
 * Investigate dropped surfaces on Firefox + Emscripten (Chrome works)

Wishlist
--------

 * Investigate ANGLE support for DirectX targets (Windows 8 tablet, Windows Phone 8, Xbox)
 * Support multiple windows

Audio
=====

 * Investigate performance of new OpenAL audio backend
 * Write a new API for advanced (low-level) audio
 * Implement Lime APIs for HTML5 audio
 * Investigate possible audio issues in Emscripten target

Wishlist
--------

 * Consider support for more formats outside of OGG or WAV?
 * Investigate better support for generative (dynamic) audio

Mouse/Touch Input
=================

 * Support mouse locking
 * Support for touch input in Emscripten target

Wishlist
--------

 * Support for automatically handling touch gestures

Keyboard Input
==============

 * Implement support for Unicode text input events
 * Consider support for scan codes

Game Input
==========

 * Support connecting and disconnecting devices while running
 * Allow access to device name
 * Add profiles to handle mapping for common gamepad devices
 * Create a new managed API for more easily polling game input

Wishlist
--------

 * Force feedback support
 * Add gamepad support for iOS and BlackBerry

Sensors
=======

 * Support accelerometer in Tizen target

Wishlist
--------

 * Consider support for more sensor data APIs
 * Allow more control over poll rate and enabling/disabling sensors

Platforms
=========

 * Additional improvements in Emscripten support
 * Development for the Nintendo Wii U target

Wishlist
--------

 * Consider PS4 support
 * Consider Xbox One support

General
=======

 * Continue refactor of native C++ layer, putting classes and headers in their own files
 * Move more functionality (as logical) into the Lime layer from OpenFL
 * Continued improvement of documentation
 * Expansion of unit testing
 * Improvements to continuous integration for faster releases (and development builds)

Wishlist
--------

 * Support more miscellaneous mobile APIs 