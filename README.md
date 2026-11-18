# 事务管理系统

一个用 C++ 和 Qt Widgets 编写的桌面任务管理原型。每项任务有标题、详情、类别和起止日期。主窗口按收集箱、今天、明天、日程和已完成等视图整理任务，控制器负责在分类之间移动记录。

## 从哪里读起

| 想了解的功能 | 对应源码 |
| --- | --- |
| 启动与日期切换 | [main.cpp](main.cpp) 启动时依次调用 `resetData()` 和 `prepare()`。[controller.cpp](controller.cpp) 负责首次初始化及跨日整理。 |
| 录入与编辑任务 | [adddialog.cpp](adddialog.cpp) 从窗口读取标题、类型和日期，检查后交给控制器。[data.h](data.h) 定义了任务记录和索引。 |
| 浏览、完成和保存任务 | [mainwindow.cpp](mainwindow.cpp) 和 [task.cpp](task.cpp) 处理界面交互。[model.cpp](model.cpp) 读写本地文件，控制器将不同类别存入 `today.dat`、`finished.dat` 等文件。 |

## 构建所需文件

当前分支保留了 C++ 源文件和头文件。若要重建 GUI，需要补齐 Qt Designer 的窗口、任务项和编辑对话框表单，或提供对应的 `ui_mainwindow.h`、`ui_task.h` 和 `ui_adddialog.h`，并配置 Qt Widgets 构建工程。源码还用到了 MSVC 的 `strcpy_s` 和 `_msize`。在恢复工程后，可选择独立工作目录运行，以便查看初始化生成的任务文件。
