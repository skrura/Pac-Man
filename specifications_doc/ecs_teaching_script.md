ECS 教学脚本（工作坊式 —— Pac‑Man 2D）
日期：2025-12-31

教学目标
理解 ECS（实体-组件-系统）核心概念及其相较于 OOP 的设计动机。
能将 Pac‑Man 的要素映射为实体与组件并设计合理组件边界。
设计并评估关键系统（Input、Movement、Collision、Render、AI）的职责与数据访问模式。
在 C++/OpenGL 环境下理解资源管理（RAII、句柄）与性能考量（数据布局、批渲染）。
结构与时间（建议总时长约 90 分钟）
环节 1（15 分）：ECS 基本概念与动机
环节 2（20 分）：实体与组件映射（以 Pac‑Man 为例）
环节 3（20 分）：系统设计与执行顺序（Movement/Collision/Render/AI/Input）
环节 4（20 分）：C++ 实现要点与资源管理（RAII、组件内含资源限制）
环节 5（15 分）：性能评估、扩展点与延伸任务
环节细则（主持问题与预期要点）
环节 1：ECS 基本概念（15 分）
主持问题：实体、组件、系统 各自是什么？ECS 比 OOP 有何优势？
预期要点：实体 = ID；组件 = 纯数据；系统 = 操作组件的逻辑。优势：低耦合、数据导向、缓存友好、易并行。
环节 2：实体与组件映射（20 分）
主持问题：把吃豆人、幽灵、豆子、墙分别映射成哪些组件？每个组件应包含哪些字段？
预期要点（示例）：
Transform { vec2 position; float rotation; vec2 scale; }
Sprite { TextureHandle tex; Rect uv; vec4 color; int z; }
Velocity { float vx; float vy; }
Collider { enum type; vec2 extents; vec2 offset; }
AIState { enum state; float timer; }
教学提示：组件应尽量为 POD，避免在组件中直接持有复杂资源生命周期。
环节 3：系统设计与执行顺序（20 分）
主持问题：描述 InputSystem、MovementSystem、CollisionSystem、AISystem、RenderSystem 的职责与执行顺序。
预期要点：
主循环顺序示例：Input → AI → Movement → Collision → Render。
Movement 只修改 Transform/Velocity 数据；Collision 负责修正位置、触发事件；Render 从 Transform+Sprite 生成 RenderCommand 并提交给 Core::Renderer（集中管理 GL 状态与批处理）。
环节 4：C++ 实现要点（20 分）
主持问题：如何在 C++ 中保证 OpenGL 资源安全？组件中应如何引用纹理/着色器？
预期要点：使用 RAII 封装 OpenGL 对象；组件内保存轻量句柄或索引（不直接管理 GPU 生命周期）；在 Debug 模式打开运行时验证（实体有效性、并发访问断言）。
环节 5：性能评估与延伸任务（15 分）
主持问题：实体数量增加导致掉帧，优先排查哪些问题？有哪些优化策略？
预期要点：检查数据布局（稠密数组 vs 链表）、批量渲染（合并相同材质）、减少状态切换、系统分帧或分组执行、维护热点组件的紧凑存储。