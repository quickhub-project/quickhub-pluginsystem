# Changelog - quickhub-pluginsystem

## [2.0.0] - 2025-10-18

### Major Changes
- **Qt 6 Migration**: Complete migration from Qt 5 to Qt 6
- Updated CMake build system to 3.26+
- C++17 standard compliance

### Fixed
- Added `Q_INVOKABLE` macro to `requires()` method in IPlugin interface
  - Fixes C++20 keyword conflict where `requires` is a reserved keyword
  - Ensures proper MOC (Meta-Object Compiler) processing
  - Prevents parse errors in Qt's meta-object system

### Changed
- Updated all Qt module references to Qt6:: namespace
- Modernized CMake configuration with:
  - Proper target exports
  - Generator expressions for include directories
  - Installation targets for development use

### Technical Details
- Module builds as shared library: `libQHPluginSystem.so` (~370 KB)
- Tracks `upgrade-to-qt6` branch
- Compatible with Qt 6.2+
- Maintains binary compatibility with plugin interface

### Notes
The `requires()` keyword conflict was one of the most critical issues in the Qt 6 migration.
C++20 introduced `requires` as a keyword for concepts, which conflicted with the plugin
interface method name. Adding `Q_INVOKABLE` helps Qt's MOC system properly handle this method
while maintaining C++20 compatibility.

## [1.0.0] - Previous Release

Initial Qt 5 implementation with:
- Basic plugin loading system
- IPlugin interface definition
- Plugin manager singleton
