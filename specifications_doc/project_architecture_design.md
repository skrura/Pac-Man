## 架构概述
本项目采用“渲染与逻辑分离”的简单架构，并逐步引入ECS思想。
- `Core/`：渲染器(Renderer)、着色器(Shader)、纹理(Texture)、窗口(Window)等引擎基础。
- `Gameplay/`：实体(Entity)、组件(Transform, Sprite, Collider)、系统(RenderSystem, MovementSystem)。
- `States/`：游戏状态机（菜单、进行中、暂停）。
- 资源使用RAII原则封装，确保无泄漏。