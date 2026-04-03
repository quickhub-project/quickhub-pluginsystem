# quickhub-pluginsystem

The plugin loader and management system for QuickHub framework.

## Overview

QuickHub-pluginsystem provides the plugin infrastructure for the QuickHub framework. It handles plugin discovery, loading, initialization, and lifecycle management, enabling a modular architecture for QuickHub-based applications.

## Features

- Dynamic plugin loading from directories
- Plugin lifecycle management (init, shutdown)
- Plugin dependency resolution via `requires()` interface
- Plugin metadata via Qt plugin system
- Thread-safe plugin management
- Plugin interface definition (`IPlugin`)

## Plugin Interface

All QuickHub plugins must implement the `IPlugin` interface:

```cpp
class IPlugin : public QObject
{
    Q_OBJECT
public:
    virtual bool init(QVariantMap parameters) = 0;
    virtual bool shutdown() = 0;
    virtual QString getPluginName() = 0;
    Q_INVOKABLE virtual QSet<QString> requires() { return QSet<QString>(); }
};
```

## Requirements

- Qt 6.2 or later
- CMake 3.26 or later
- C++17 compatible compiler

## Building

This module is part of the 2log.io project and is built as a submodule:

```bash
# From the main 2log.io directory
mkdir build && cd build
cmake ..
cmake --build . --target QHPluginSystem
```

## Qt 6 Migration

As of version 2.0, this module has been migrated to Qt 6:
- Updated to Qt6:: module namespace
- Added `Q_INVOKABLE` to `requires()` method to fix C++20 keyword conflict
- Modernized CMake configuration
- Updated plugin metadata handling

## Usage

### Loading Plugins

```cpp
PluginManager::getInstance()->loadPlugins(parameters);
```

### Plugin Directory Structure

```
plugins/
├── libQHCore.so
├── libQHRest.so
├── lib2log-core.so
└── lib2log-services.so
```

## Dependencies

### Qt Modules
- Qt6::Core

## Outputs

- **libQHPluginSystem.so** (~370 KB) - Plugin system library

## Technical Details

- Plugins are loaded from the `plugins/` directory relative to the application
- Plugin initialization order respects dependencies defined in `requires()`
- Each plugin receives configuration parameters during initialization
- Plugins can be shut down gracefully via the `shutdown()` method

## License

This Source Code Form is subject to the terms of the Mozilla Public License, v. 2.0.
If a copy of the MPL was not distributed with this file, You can obtain one at https://mozilla.org/MPL/2.0/.

Copyright (C) 2021 by Friedemann Metzger - mail@friedemann-metzger.de
