## MediaCenter 同步（实验功能）

将浏览器中缓存的视频元数据同步到 [MediaCenter](https://github.com/dawn-lc/MediaCenter)，方便在本地媒体库中检索视频信息。

### 开启实验功能

在脚本设置中开启 **实验功能** 后，配置面板会显示 MediaCenter 相关配置项。

### 配置

1. **MediaCenter API 地址**：填写 MediaCenter 服务地址，如 `http://localhost:3000`
2. **API 密钥**：填写 MediaCenter 的 Bearer Token

### 同步流程

同步分两个阶段：

1. **建立映射**：从 MediaCenter 拉取全部媒体列表，通过 fileHash / title 与本地缓存的视频 ID 建立映射（增量保存映射缓存）
2. **更新元数据**：遍历已映射的视频，读取或解析完整元数据并推送到 MediaCenter

### 触发方式

* 通过脚本菜单 / 调试入口手动触发 `syncCachedToMediaCenter`
* Aria2 任务自动追踪（实验功能）开启时，任务下载完成后也会自动推送视频元数据到 MediaCenter

### 说明

* 需要本地已缓存过视频数据（IndexedDB 中无数据时无法同步）
* 首次同步会遍历大量数据，耗时取决于视频数量，界面会显示实时进度
