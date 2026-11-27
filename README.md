# Benchmark Software

A Windows desktop benchmark written in C# and WPF. It reads hardware information for the CPU, RAM, GPU and disks, runs two tests for each component, and turns the results into a score relative to a reference machine.

## Tests

| Component | Test 1 | Test 2 |
|---|---|---|
| CPU | Floating point operations per second (5 runs, averaged) | 1000 × 1000 matrix multiplication, single-threaded and multi-threaded |
| RAM | Random-access latency | Sequential read and write bandwidth |
| GPU | Rendering 2D shapes | Rendering a 3D shape (OpenGL through GLFW/GLEW) |
| Disk | Read/write bandwidth | Read/write IOPS |

The tests are written in C++ and compiled to native DLLs (in `Tests/`). The C# side calls them through P/Invoke, so the timing loops run without .NET overhead. Each view shows progress bars while its tests run and the score once they finish.

Hardware details come from WMI (`System.Management`), [Hardware.Info](https://github.com/Jinjinov/Hardware.Info) and [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor).

## Tech

C#, .NET 8, WPF, C++ (native test DLLs), OpenGL.

## Building

Open `benchmark-sofware.sln` in Visual Studio 2022 or Rider and run it. It only works on Windows. The DLLs are loaded from `..\..\..\Tests\` relative to the build output, so start the app from the default `bin/<Config>/net8.0-windows` folder.

## Layout

```
Models/     hardware info (CPUInfo, RAMInfo, GPUInfo, DiskInfo)
Score/      test runners and score calculation, one class per component
Views/      one WPF view per component
Resources/  styles (cards, buttons, progress bars) and the Roboto Mono font
Tests/      native benchmark DLLs
```
