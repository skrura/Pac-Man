## 技术规范
- **语言标准**：C++17（兼顾现代特性与广泛支持）
- **核心图形API**：OpenGL 4.3 Core Profile（支持计算着色器等现代特性）
- **窗口/输入管理**：GLFW
- **OpenGL函数加载**：Glad
- **数学库**：GLM
- **图像加载**：stb_image.h (单头文件库)
- **构建系统**：CMake (最低版本 3.20)
- **包管理**：优先使用CMake的FetchContent，其次考虑vcpkg