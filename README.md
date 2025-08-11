# 模型配置管理器

这是一个用于管理MaiBot模型配置的图形界面工具，支持编辑TOML格式的配置文件。

## 功能特性

- 📂 文件操作：打开、保存、另存为配置文件
- 🏷️ API提供商管理：添加、编辑、删除API提供商
- 🤖 模型管理：添加、编辑、删除模型配置
- 📝 任务配置：编辑模型任务参数
- ✨ 高级功能：
  - 支持模型顺序调整
  - 可视化编辑额外参数(extra_params)
  - TOML语法高亮
  - 配置文件验证

## 使用说明

### 基本操作

1. **打开配置文件**：通过菜单栏"文件"→"打开"选择TOML配置文件
2. **编辑配置**：
   - 在对应标签页(API提供商/模型/任务)中点击"添加"或"编辑"按钮
   - 双击列表项可直接编辑
3. **保存配置**：通过菜单栏"文件"→"保存"或"另存为"

### 模型任务配置

1. 在"模型任务"标签页选择任务
2. 点击"编辑任务"按钮
3. 在弹出窗口中：
   - 从左侧"可用模型"列表选择模型，点击"添加→"按钮
   - 使用"↑上移"和"↓下移"调整模型优先级
   - 设置温度(temperature)和最大Token数(max_tokens)参数

### 额外参数编辑

在模型编辑对话框中：
1. 在"额外参数"区域输入TOML格式的配置
2. 可使用功能按钮：
   - "格式化"：自动整理TOML格式
   - "清空"：清除所有内容
   - "示例"：插入示例配置

## 配置文件结构

配置文件应包含以下部分：

```toml
[inner]
version = "1.1.1"

[[api_providers]]
name = "提供商名称"
base_url = "API基础URL"
api_key = "API密钥"
client_type = "openai"  # 或 "gemini"
max_retry = 2
timeout = 30
retry_interval = 10

[[models]]
name = "模型名称"
model_identifier = "模型标识符"
api_provider = "提供商名称"
price_in = 0.0  # 输入价格
price_out = 0.0 # 输出价格

[models.extra_params]  # 可选额外参数
enable_thinking = false

[model_task_config.任务名称]
model_list = ["模型1", "模型2"]
temperature = 0.7
max_tokens = 800
```

## 运行要求

- Python 3.8+
- 依赖库：
  - `tkinter` (通常随Python安装)
  - `tomli` (用于TOML解析)
  - `tomli-w` (用于TOML写入)

安装依赖：
```bash
pip install tomli tomli-w
```

## 运行程序

```bash
python config_manager.py
```

## 注意事项

1. 编辑额外参数时请确保使用合法的TOML语法
2. 模型任务中的模型顺序会影响实际使用时的优先级
3. 保存前会验证配置文件结构完整性
4. 状态栏会显示当前文件修改状态

## 截图示例

(此处可添加程序界面截图)

## 许可证

MIT License
