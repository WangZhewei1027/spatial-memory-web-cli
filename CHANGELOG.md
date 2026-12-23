# Changelog

## 0.3.2 — 2026-12-23

- 更新共享校验包至 scene-authoring 0.3.1，`scenes validate`、`apply` 和 `save` 接受 `content.lighting` 场景灯光，并在发送前指出无效的灯光参数。0.3.1 会以「未知字段 lighting」拒绝这类场景。

## 0.3.1 — 2026-12-23

- 更新场景渲染器至 0.2.1，`scenes render` 与 `assets inspect` 的光照、反射和文字材质与当前场景编辑器、小程序一致。
- 使用文档增加 VPS 地图的创建、上传、导入和绑定命令。Agent 流程增加按真实空间摆放和用实拍照片核对的方法。
- 补齐 Web 服务全部业务 API 命令：`members`、`invitations`、`activities`、`activity-placements`、`activity-records`、`admin`、`miniapp`、`uploads` 与 `content duplicate`，以及 `orgs placements/map-scan-model/pin/unpin`、`placements content`、`assets by-hash`、`users update-me/role/search/by-ids`、`logs report`。
- 资源命令目录支持可选路径、位置参数映射为查询参数和多 ID 列表；新命令在发送请求前校验参数，已有命令路由不变。
- 新增 `auth login --provider google`：本机浏览器登录、一次性 PKCE 授权码交换、验证后保存本站会话；支持手动打开、整体登录超时与 Ctrl+C 取消。
- 浏览器授权失败或被取消时保留原有会话；密码登录方式保持可用。需要配套部署 Web CLI 授权页面和交换接口。

## 0.3.0

- 移除媒体倍速功能，音视频固定原速播放；时间拉伸只调整编排时间和关键帧。
- 接入共享 scene-authoring 与 scene-renderer 包，移除独立 schema 6 校验副本，支持完整空间与时间参数编排。
- 新增素材分页搜索、文件/URL 导入、元信息与预览检查；导入记录回执、幂等请求与来源缓存。模型原文件上限调整为 5 MiB。
- 新增本地 run 草稿、原子 revision、历史恢复、编排/检查/采样/diff、服务端只读预检与版本锁保存。
- 渲染支持多时刻、多镜头、自定义相机和自动边界/中点取样；图片与 manifest 记录到 run 历史。
- 安装包包含共享运行依赖，图片渲染需要本机 Chrome 或 Playwright Chromium。

## 0.2.1 — 2026-11-01

- 对齐当前团队内容 API：Scene 独立读写 schema 6 document，以 expectedLockVersion 防止覆盖冲突；支持分组、媒体、空间文字、参数动画和空间音频。
- 素材按团队创建，上传结果通过 receiptId 引用；查询、归档、复制使用当前路由。地图合集与放置点改用 collections 和 placements 命令。
- anchor 上传以 reference 角色引用识别图回执，预览与实际请求保持一致。
- 移除已删除的 workspaces、assets move/copy 路由和旧场景 schema 1/2、text_content、scene_revision 命令路径。
- 更新离线 HTTP 契约测试和独立安装包验证，保留手机号新域登录及会话隔离。

## 0.2.0 — 2026-11-01

- 品牌改为 Spatial Memory，独立安装包为 `spatial-memory-web-cli`，命令为 `spatial-memory`。
- 环境变量统一使用 `SPATIAL_MEMORY_*`，默认会话目录改为 `~/.config/spatial-memory`。
- 更新帮助、使用说明、安装验证和离线 HTTP 测试，按新名称生成安装包。
- 手机号虚拟邮箱统一为 `phone.spatialmemory.local`，与服务端账号迁移同步发布。
- 保留既有 HTTP 和场景协议；本次不升级场景编排能力。

## 0.1.0 — 2026-10-14

- 从 Web 项目分离为可独立安装的命令（当时名为 `sanlin`），无运行时依赖。
- 支持邮箱/手机号登录、按服务隔离会话、JSON 输出和请求预览。
- 提供组织、工作区、素材、上传、场景、用户、标签、日志和通用 API 命令。
- 内置场景协议 v1/v2 校验，场景保存带版本检查。
- 安装包仅包含编译后的 CLI、协议校验和文档；包含离线安装与 HTTP 工作流测试。
