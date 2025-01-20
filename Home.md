<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/mozahzah/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-Alt-NoBg.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/mozahzah/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-NoBg.png">
  <img alt="IELogo" src="https://github.com/mozahzah/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-NoBg.png" width="256">
  </picture>
</div>

# Welcome to the IEConcurrency Wiki!

**IEConcurrency** is IE's high-performance concurrency library providing modern concurrent data structures and other primitives.

***

## Getting Started

Launch your preferred terminal and navigate to a empty working directory.  
Clone IEConcurrency to the working directory. 
```bat   
git clone https://github.com/mozahzah/IEConcurrency.git
cd IEConcurrency
```
IEConcurrency uses CMake as its build system. To get started, ensure you have CMake installed and follow these steps:

1. **Generate Build Files:**  
    ```bat
    cmake -S . -B ./build
    ```
    This command creates a `./build` directory where all the CMake-generated files will be placed.

2. **Build IEConcurrency:**  
    ```bat
    cmake --build ./build
    ```
    After building, you can find the library in the `./build/bin` directory named `IEConcurrency.dll`.

4. **Run the Demo:**  
    Locate and double-click `IEConcurrencyDemo.exe` in the `./build/bin/` or `./build/bin/<config>` directory or run 
    ```bat
    ./build/bin/IEConcurrencyDemo.exe
    :: ./build/bin/Debug/IEConcurrencyDemo.exe
    :: ./build/bin/Release/IEConcurrencyDemo.exe
    ``` 

## Integrating IEConcurrency

To integrate the built IEConcurrency library into your application:

1. **Include IEConcurrency in Your Project:**  
    Add the IEConcurrency directory to your application's project directory or if your application is using Git simply call:
    ```bat
    git submodule add https://github.com/mozahzah/IEConcurrency.git ThirdParty/IEConcurrency
    git submodule init .
    ```

2. **Update `CMakeLists.txt`:**  
    In your application's `CMakeLists.txt`, include IEConcurrency by adding:
    ```cmake
    add_subdirectory(<path_to_IEConcurrency>)
    # Example: add_subdirectory(ThirdParty/IEConcurrency)
    target_link_libraries(<your-target> PUBLIC IEConcurrency)
    ```

3. **Build IEConcurrency:**  
    IEConcurrency is a header-only library that integrates directly into your project during the build process.

3. **Verify Integration:**  
    Add IEConcurrency directory to your includes.  
    Include the `IEConcurrency.h` file in your application and verify the integration.