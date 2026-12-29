# 我的 Apex Legends 设置

| 分辨率 | 视野（FOV） | 帧率上限 | 准星颜色（RGB） |
| --- | --- | --- | --- |
| 2560 × 1920（4:3） | 116 | 278 FPS | `28 234 255` |

下面的配置文件都在 `%USERPROFILE%\Saved Games\Respawn\Apex` 目录下。修改前建议先备份。

## 键鼠

| 鼠标 DPI | 游戏内灵敏度 | 开镜灵敏度（ADS） |
| --- | --- | --- |
| 1600 | 1.01 | 1.0 |

我把疾跑键 <kbd>左 Alt</kbd> 改成了静步，对应的是 `local\settings.cfg` 里的这一行。

```text
bind_US_standard "LALT" "+walk;+speed" 0
```

## 手柄

| 项目 | 设置 |
| --- | --- |
| 灵敏度方案 | `41bug3.1` |
| 各项数值（按顺序） | `3.1 3.1 3.1 3.1 4.0 4.0 4.0 4.0` |
| Steam 控制器高级设置 → 死区 | 3600 |

## Steam 启动项

Steam 的启动项有字数限制，我只保留了下面这些参数。

```text
+reticle_color "28 234 255" +gfx_nvnUseLowLatency 1 +fps_max 278 -noforcemaccel -noforcemspd -noforcemparms +mat_letterbox_aspect_min 1.0 +cl_showpos 1 -novid +cl_is_softened_locale 1 -no_render_on_input_thread +cl_ragdoll_collide 0 +r_drawparticles 0
```

## 画面设置

### 分辨率

我用的是最低画质配置文件，在 `local\videoconfig.txt` 里把分辨率设为 **2560 × 1920**。

```text
"setting.last_display_width"    "2560"
"setting.last_display_height"   "1920"
"setting.defaultres"            "2560"
"setting.defaultresheight"      "1920"
```

### 视野（FOV）

我在 `profile\profile.cfg` 里把 FOV 设为 **116**。按我的体验，再往上调只会影响开镜时的视野。

```text
cl_fovScale "1.66"
```

## Windows 注册表

> [!CAUTION]
> 这里的设置看个人喜好，更改前建议备份。

- **`Win32PrioritySeparation`** 为 `41`（十进制）<br>
  `计算机\HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Control\PriorityControl`
- **`MouseSpeed`** 记为 `-`<br>
  `计算机\HKEY_CURRENT_USER\Control Panel\Mouse`
