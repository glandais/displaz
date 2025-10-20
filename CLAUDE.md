# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Displaz is a cross-platform, high-performance viewer for geospatial point cloud data (lidar visualization). It's a C++/Qt/OpenGL application with language bindings for Python, Matlab, Julia, and C++.

## Build Commands

### First-time setup (build external dependencies):
```bash
mkdir build_external
cd build_external
cmake ../thirdparty/external
make -j4
cd ..
```

### Build displaz:
```bash
mkdir build
cd build
cmake ..
make -j4
sudo make install  # Linux/macOS
```

### Common CMake options:
```bash
cmake -DDISPLAZ_USE_LAS=TRUE ..          # Enable LAS/LAZ support (default)
cmake -DDISPLAZ_USE_TESTS=TRUE ..        # Build tests (default)
cmake -DCMAKE_BUILD_TYPE=Release ..      # Release build
cmake -DDISPLAZ_BUILD_NUMBER="dev" ..    # Version suffix
```

### Run tests:
```bash
cd build
ctest                    # Run all tests
./bin/unit_tests         # Run test suite directly
```

## Architecture Overview

Displaz uses a layered architecture with IPC-based client-server design:

```
┌─────────────────────────────────────────────────────┐
│  Client Bindings (Python/Matlab/Julia/C++)         │
├─────────────────────────────────────────────────────┤
│  IPC Server (Socket Communication)                 │
│  - IpcChannel: Bidirectional socket communication  │
│  - InterProcessLock: File-based synchronization    │
│  - HookManager: External command callbacks         │
├─────────────────────────────────────────────────────┤
│  GUI Layer (Qt)                                     │
│  - PointViewerMainWindow: Main window              │
│  - ShaderEditor: Real-time GLSL editing            │
│  - DataSetUI: Dataset controls                     │
├─────────────────────────────────────────────────────┤
│  Rendering Pipeline (OpenGL)                       │
│  - View3D: OpenGL viewport                         │
│  - PointArray: GPU point rendering with LOD        │
│  - TriMesh: Triangle mesh rendering                │
│  - Shader: GLSL program management                 │
├─────────────────────────────────────────────────────┤
│  Data Management                                    │
│  - GeometryCollection: Multi-dataset management    │
│  - PointDB: In-memory point cloud database         │
│  - OctreeBuilder: Hierarchical spatial indexing    │
│  - StreamPageCache: Memory-efficient streaming     │
├─────────────────────────────────────────────────────┤
│  File I/O Layer                                     │
│  - las_io.cpp: LAS/LAZ format (12.3K lines)        │
│  - ply_io.cpp: PLY format (16.6K lines)            │
│  - TypeSpec: Generic attribute type system         │
└─────────────────────────────────────────────────────┘
```

### Key Architectural Patterns

**IPC Architecture**: The application runs as a persistent GUI server (`displaz-gui`) that accepts commands via socket IPC from CLI clients (`displaz`) or language bindings. This allows scripting tools to send point clouds to a running viewer without restarting the application.

**Shader System**: Displaz has a unique real-time shader editing system. Shaders in `shaders/` can be edited while the application is running and will automatically recompile. Shaders use a special comment syntax for GUI parameter annotations:
```glsl
//@shader_param uniform float pointRadius 1 0 100  // Creates GUI slider
```

**File Loading Pipeline**: File loading is asynchronous:
1. `main.cpp` receives file path via IPC or CLI
2. `GeometryCollection` creates async loader
3. `las_io.cpp` or `ply_io.cpp` reads file in background thread
4. Data streams into `PointDB` or geometry objects
5. `View3D` renders when data becomes available

**Memory Management**: Large point clouds use hierarchical loading:
- `OctreeBuilder` creates spatial index during file load
- `HCloudView` manages level-of-detail (LOD) rendering
- `StreamPageCache` pages data in/out for datasets larger than RAM
- `DrawCostModel` estimates rendering cost to balance quality/performance

## Code Layout

**src/**: Main application code
- Core: `pointdb.cpp`, `geometrycollection.cpp`, `fileloader.h`
- File I/O: `las_io.cpp`, `ply_io.cpp`, `typespec.cpp`, `geomfield.cpp`
- IPC: `IpcChannel.cpp`, `InterProcessLock.cpp`, `HookManager.cpp`
- GUI: `gui/PointViewerMainWindow.cpp`, `gui/ShaderEditor.cpp`
- Rendering: `render/View3D.cpp`, `render/PointArray.cpp`, `render/Shader.cpp`
- Utils: `util.cpp`, `logger.cpp`, `octreebuilder.h`, `voxelizer.cpp`

**shaders/**: GLSL shader programs (16 files)
- Point rendering: `generic_points.glsl`, `las_points.glsl`, `las_points_lod.glsl`
- Mesh rendering: `meshface.glsl`, `meshedge.glsl`
- UI elements: `cursor.glsl`, `selection_sphere.glsl`, `axes_*.glsl`

**bindings/**: Language bindings (Python, Matlab, Julia, C++)

**thirdparty/**: Bundled dependencies
- `external/CMakeLists.txt`: Downloads and builds IlmBase, LASlib

**test/**: Test data (PLY files, textures)

## Working with Specific Components

### Adding a new file format:
1. Create reader in `src/` (follow pattern from `ply_io.cpp`)
2. Implement async loading interface compatible with `GeometryCollection`
3. Use `TypeSpec` for attribute mapping
4. Add loader registration in `main.cpp`

### Modifying shaders:
- Edit `.glsl` files in `shaders/`
- Use annotation syntax for parameters: `//@shader_param`
- Shader recompiles automatically in running application
- Check `doc/userguide.rst` for shader parameter annotation syntax

### IPC protocol changes:
- Protocol defined in `IpcChannel.cpp` and `HookFormatter.cpp`
- Update all language bindings when changing protocol
- Test with `bindings/python/example.py` and `bindings/cpp/example.cpp`

### Adding GUI features:
- Main window: `src/gui/PointViewerMainWindow.cpp`
- Use Qt5 signals/slots for event handling
- Rendering updates go through `View3D::updateGL()`

## Dependencies

**Required**:
- Qt >= 5.0 (QtCore, QtGui, QtNetwork, QtOpenGL, QtWidgets)
- OpenGL >= 3.2
- C++11 compiler (GCC, Clang, MSVC)
- CMake >= 2.8

**Auto-built by thirdparty/external**:
- IlmBase >= 1.0.1 (half-precision float)
- LASlib (for LAS/LAZ support)

**Bundled**:
- GLEW (OpenGL extensions)
- rply (PLY reader)
- Catch (unit tests)

## Testing

Tests use Catch framework. Test files:
- `src/util_test.cpp` - Utility functions
- `src/streampagecache_test.cpp` - Memory streaming
- `src/InterProcessLock_test.cpp` - IPC synchronization
- `src/test_main.cpp` - Test runner

Run individual test sections:
```bash
./bin/unit_tests "[section name]"
```
