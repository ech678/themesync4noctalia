# themesync4noctalia

一个用于 [Noctalia Shell v5](https://noctalia.dev) 的主题/深色模式自动同步脚本。它可以让外部软件（如 Firefox, Chromium, VS Code 等）以及系统的 GTK3/GTK4 应用与 Noctalia Shell 的亮/暗模式自动保持同步。

## 功能特性

- **现代应用同步**：通过更新 `gsettings` 的 `color-scheme` 属性，通知 Firefox, VS Code, Chrome 等兼容现代桌面 Portal 的应用自动切换。
- **GTK 主题同步**：自动切换 `gtk-theme` 属性（支持 `adw-gtk3-dark` 和 `adw-gtk3`）。
- **GTK3 & GTK4 配置文件同步**：修改 `~/.config/gtk-3.0/settings.ini` 和 `~/.config/gtk-4.0/settings.ini`，以确保老旧应用在渲染时也能完美匹配深/浅色。

## 安装与配置

### 1. 克隆本项目
您可以将此仓库克隆至本地，例如：
```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/themesync4noctalia.git ~/项目/themesync4noctalia
```

### 2. 赋予脚本执行权限
```bash
chmod +x ~/项目/themesync4noctalia/theme-sync.sh
```

### 3. 配置 Noctalia Shell Hook
编辑您的 Noctalia 配置文件 `~/.config/noctalia/config.toml`，在 `[hooks]` 节点下添加 `theme_mode_changed` 配置，将脚本的绝对路径指向此脚本：

```toml
[hooks]
theme_mode_changed = ["/home/ray/项目/themesync4noctalia/theme-sync.sh"]
```

> **注意**：请将上面的 `/home/ray/项目/themesync4noctalia/theme-sync.sh` 替换为您本地脚本的真实绝对路径。

### 4. 验证配置
运行以下命令验证配置文件语法是否正确：
```bash
noctalia config validate
```

若提示 `✓ Config is valid`，即可在 Noctalia 界面或使用 CLI 命令行触发主题切换进行测试：
```bash
# 切换为暗色模式
noctalia msg theme-mode-set dark

# 切换为亮色模式
noctalia msg theme-mode-set light
```

## 注意事项
1. **Firefox 主题设置**：请在 Firefox 的 `about:addons` -> **Themes** 中，确保启用了 **"System theme - automatic"**。
2. **依赖包**：脚本中使用了通用的 `adw-gtk3` 和 `adw-gtk3-dark` 主题，如果您系统中未使用此主题，可以根据需要编辑 `theme-sync.sh` 脚本中的主题名称（例如更改为 `Breeze` 和 `Breeze-Dark`）。
