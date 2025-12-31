## C++ 编码规范
- **命名**：类型`PascalCase`，变量/函数`camelCase`，常量`UPPER_SNAKE_CASE`。
- **内存**：禁止裸`new`/`delete`，使用`std::unique_ptr`/`std::shared_ptr`。
- **资源**：所有OpenGL对象（VAO, VBO, Texture等）必须封装在RAII类中，在析构函数中自动释放。
- **错误处理**：OpenGL调用后，使用`glGetError()`或调试回调进行系统性检查。自定义宏或函数包装。
- **现代特性**：鼓励使用`auto`、`constexpr`、`std::optional`、`range-based for`等。
- **教学特性**：代码要增加注释，在使用新特性解释使用新特性的必要性