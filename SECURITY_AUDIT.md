# SSH Web Desktop v90 · 原版静态审计

## 审计范围与结论

审计以用户上传的原始 `web_desk.py` 为基准。本次脱敏只清空 `_J6_SSH_KEY_A_B64`、`_J6_SSH_KEY_B_B64`、`J6_SSH_PASSWORD`、`J6_DEFAULT_ROOT_PASSWORD` 的字面量内容；其他源代码、接口、默认配置均不修改。未使用此前加固版。

原版和交付版均为 79,443 行，源码改动仅在上述四个变量的赋值范围内。完整 Python 语法编译通过。无真实 SSH、ADB、串口、相机设备联调，也未完成依赖漏洞扫描、渗透测试及版权核验。因此本报告是静态审查和后续测试建议，不是完整安全认证。

## 静态发现（仅记录，不修改）

| 项目 | 原版行为与风险 | 建议验证或处置 |
| --- | --- | --- |
| 内嵌凭据 | 两段 Base64 RSA 私钥以及两处 SSH/Root 密码赋值 | 已清空；应吊销旧密钥授权和轮换原密码 |
| J6/ADB | 依赖预置凭据的快捷认证路径仍保留；空私钥导致原 loader 无有效 key | 验证空凭据时报错、普通 SSH 功能；在私有环境管理新凭据 |
| Web 访问 | 6697 行监听 `0.0.0.0`，Web API 具有设备操作能力，缺少独立多用户身份隔离 | 防火墙和网络隔离，不直接对公网开放 |
| 端口转发 | 6701 行及转发实现监听全部网卡 | 验证访问范围、端口冲突及关闭清理 |
| SSH 主机验证 | Paramiko AutoAddPolicy 与原生 SSH 部分路径关闭严格主机验证 | 独立验证服务器身份，核查所有跳板路径 |
| 密码保存 | 浏览器及本地 JSON 保留原配置保存能力 | 检查实际写入数据、旧浏览器数据、文件权限和日志 |
| 自动安装 | 模块入口自动安装缺失依赖；版本未锁定 | 独立虚拟环境、依赖锁定和漏洞检查 |
| Windows/单实例 | pythonw 重启、旧实例识别和终止机制保持原样 | 测试正常启动、并发实例、端口冲突和退出 |
| 远端变更 | 原有登录后对时/PAM 修改、联网代理、终端代理逻辑保留 | 在隔离设备验证副作用、权限及清理 |
| HTTP 直传 | 原有额外 HTTP 传输监听与远端 helper 保留 | 检查监听范围、授权、临时服务和失败清理 |
| 插件及终端 | 具有本机或远端命令执行能力，无插件沙箱 | 仅可信脚本和授权账号，测试停止与资源清理 |
| 文件和归档 | SFTP/远端命令具备读写删除能力，归档部分检查不代表所有路径安全 | 验证路径、覆盖、符号链接、归档逃逸、空间及权限 |
| 媒体解析 | 原有 SVG/HTML 等主动内容、RAW/视频解码和缓存路径保留 | 检查同源主动内容、资源上限和恶意/畸形文件 |
| 本地路径与日志 | RAW/YUV 本机路径登记、临时文件、串口日志及配置可能包含敏感信息 | 验证所有权、权限、资源清理和上传排除 |
| 供应链与分发 | 外部 CDN、未锁定依赖、内嵌图片及设备适配 | 核验依赖安全、第三方声明及公开分发权 |

## 功能级审计及验收要求

| 功能 | 静态检查重点 | 实机验收 |
| --- | --- | --- |
| 启动/退出 | 自动安装、Windows 窗口、端口及实例清理 | Windows/Linux 安装、启动、冲突与退出 |
| SSH/跳板 | 认证、主机密钥、连接池、重连、权限 | 密码/私钥、跳板、错误认证、断开、超时 |
| J6/ADB | 原有设备探测、专用认证与空凭据异常 | 公开版空凭据错误；合法私有环境联调 |
| 目录及文件 | SFTP、文本读写、路径、覆盖及回收站 | 创建、编辑、复制移动、重名、恢复、权限 |
| 压缩解压 | 归档路径、命令构造、空间与链接 | ZIP/TAR、损坏文件、异常和路径边界 |
| 上传下载 | 普通/分片/流式/HTTP 直传、校验、进度、回退及临时数据 | 大小文件、目录、断线、乱序、取消、哈希一致 |
| SSH 终端 | WebSocket、PTY、tmux、代理、状态清理 | 输入输出、resize、Unicode、重连和停止 |
| 串口 | 端口枚举、波特率、代理、数据读写、日志及传输 | 回环设备、占用、权限、校验、断线和取消 |
| RAW/YUV/图片 | 参数识别、尺寸、像素格式、解析器及文件缓存 | 已知样本、错误参数、资源消耗、缓存清理 |
| 视频/相机 | 元数据、Range、流、帧率、目标硬件及解码能力 | 常见格式、进度跳转、断开、坏文件 |
| 系统监控 | 系统命令、硬件相关指标、权限 | 指标准确性、采样频率、无权限/无设备 |
| 端口转发/联网代理 | 监听范围、路由、代理、恢复及释放 | 合法映射、访问范围、重复端口、断开、网络副作用 |
| 插件 | 执行用户权限、输出和任务生命周期 | 可信脚本、运行、停止和日志 |
| 配置 | 浏览器/JSON、运行时凭据与状态 | 保存、读取、并发、文件权限和旧数据清理 |

## 接口级静态清单

下表使用交付源码的 AST 枚举全部显式 FastAPI HTTP/WebSocket 路由。源码行号与原版一致。这里只记录用途及接口组风险，不宣称接口实机测试通过。

| 方法 / 接口 | 实现及行号 | 功能用途 | 审计重点 |
| --- | --- | --- | --- |
| `GET /` | `index` 16022–16024 | 返回内嵌桌面 HTML | 入口：页面资源、CDN及公开访问范围 |
| `GET /favicon.ico` | `favicon` 16028–16030 | 返回网站图标 | 入口：页面资源、CDN及公开访问范围 |
| `GET /api/wallpaper` | `wallpaper` 16034–16040 | 返回内嵌 JPEG 壁纸 | 入口：页面资源、CDN及公开访问范围 |
| `POST /api/serial/baud-detect` | `serial_baud_detect` 18243–18248 | 探测串口波特率 | 串口：真实设备 I/O、权限、任务及日志 |
| `GET /api/serial/ports` | `list_serial_ports` 18252–18280 | 列举本机串口 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/remote-ports` | `serial_remote_ports` 18293–18351 | 枚举 SSH 远端串口 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/connect` | `serial_connect` 18355–18405 | 建立本机/远端串口会话 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/disconnect` | `serial_disconnect` 18409–18415 | 断开串口连接 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/agent_install` | `serial_agent_install` 18419–18479 | 安装串口辅助代理 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/upload_file` | `serial_upload_file` 18483–18507 | 串口上传文件 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/download_begin` | `serial_download_begin` 18511–18518 | 发起串口下载 | 串口：真实设备 I/O、权限、任务及日志 |
| `GET /api/serial/download_poll` | `serial_download_poll` 18522–18527 | 查询串口下载 | 串口：真实设备 I/O、权限、任务及日志 |
| `GET /api/serial/download_fetch` | `serial_download_fetch` 18531–18552 | 取回串口下载文件 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/upload_multipart` | `serial_upload_multipart` 18556–18597 | 多段串口上传 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/download_cancel` | `serial_download_cancel` 18601–18614 | 取消串口下载 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/upload_progress` | `serial_upload_progress` 18618–18635 | 查询串口上传进度 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/upload_cancel` | `serial_upload_cancel` 18639–18646 | 取消串口上传 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/write` | `serial_write` 18650–18662 | 写串口数据 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/log/download` | `serial_log_download` 18666–18674 | 下载串口日志 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/log/save` | `serial_log_save` 18678–18692 | 保存串口日志到本机 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/serial/log/clear` | `serial_log_clear` 18696–18702 | 清空串口日志 | 串口：真实设备 I/O、权限、任务及日志 |
| `WEBSOCKET /ws/serial/{session_id}` | `serial_websocket` 18706–18755 | 串口 WebSocket 数据流 | 串口：真实设备 I/O、权限、任务及日志 |
| `POST /api/ssh_reachable` | `ssh_reachable` 18876–18899 | 探测目标 SSH 可达性 | SSH：目标身份、凭据、连接及会话 |
| `POST /api/connect` | `connect` 18903–18974 | 创建通用 SSH 会话 | SSH：目标身份、凭据、连接及会话 |
| `GET /api/session_info` | `session_info` 18980–19013 | 查询/探测已有 SSH 会话 | SSH：目标身份、凭据、连接及会话 |
| `GET /api/local_config` | `get_local_config` 19070–19072 | 读取本机配置 | 配置：原保存行为、敏感数据及权限 |
| `POST /api/local_config` | `save_local_config` 19076–19084 | 合并并保存本机配置 | 配置：原保存行为、敏感数据及权限 |
| `GET /api/local_plugins` | `local_plugins` 19090–19092 | 列举 plus 脚本 | 插件：命令执行权限、输出及停止清理 |
| `POST /api/local_plugins/run` | `local_plugin_run` 19096–19252 | 执行本机/远端插件 | 插件：命令执行权限、输出及停止清理 |
| `GET /api/local_plugins/output` | `local_plugin_output` 19279–19333 | 读取插件输出 | 插件：命令执行权限、输出及停止清理 |
| `POST /api/local_plugins/stop` | `local_plugin_stop` 19337–19375 | 停止插件任务 | 插件：命令执行权限、输出及停止清理 |
| `GET /api/system_stats` | `system_stats` 20939–21022 | 读取远端系统状态 | 监控：目标权限、硬件兼容、负载及隐私 |
| `GET /api/monitor` | `monitor_combined` 21032–21162 | 联合读取系统/设备监控 | 监控：目标权限、硬件兼容、负载及隐私 |
| `GET /api/flow_fps` | `flow_fps` 21641–21849 | 读取特定设备流/FPS | 监控：目标权限、硬件兼容、负载及隐私 |
| `POST /api/disconnect` | `disconnect` 21857–21955 | 断开 SSH 会话 | SSH：目标身份、凭据、连接及会话 |
| `GET /api/list` | `list_dir` 22145–22405 | 列举远端目录 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `GET /api/path_info` | `path_info` 22413–22465 | 远端路径属性 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `GET /api/read` | `read_file` 22473–22520 | 读取远端文本 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `GET /api/read_meta` | `read_file_meta` 22528–22560 | 读取文件元数据 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `GET /api/read_stream` | `read_file_stream` 22568–22643 | 远端文件流读取 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/local_binary_warmup` | `local_binary_warmup` 24466–24468 | 本机二进制解析预热 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/binary_preview` | `binary_preview` 26337–26718 | 远端 RAW/YUV 预览 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/binary_info` | `binary_info` 26726–26882 | 远端原始二进制信息 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `POST /api/local_binary_upload` | `local_binary_upload` 26956–27040 | 上传本机 RAW/YUV 暂存 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/local_binary_client_mode` | `local_binary_client_mode` 27130–27144 | 探测本机二进制模式 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `POST /api/local_binary_register_path` | `local_binary_register_path` 27197–27205 | 登记本机 .raw/.yuv 路径 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/local_binary_upload/{token}` | `get_local_binary_upload_info` 27213–27225 | 查询本机二进制缓存条目 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `DELETE /api/local_binary_upload/{token}` | `delete_local_binary_upload` 27233–27265 | 删除本机二进制条目 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/local_binary_preview` | `local_binary_preview` 27273–27540 | 本机 RAW/YUV 解码预览 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/raw_guess` | `raw_guess` 27548–27562 | 猜测 RAW 格式参数 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/raw_diag` | `raw_diag` 27570–27868 | RAW 参数诊断 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/image` | `read_image` 28020–28513 | 远端图片/RAW 流与缓存 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/video_meta` | `read_video_meta` 29087–29167 | 视频元数据 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `GET /api/video` | `read_video` 29175–29413 | 视频 Range/流播放 | 媒体：解析、文件范围、缓存、主动内容及资源 |
| `POST /api/write` | `write_file` 29423–29526 | 写远端文件 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/mkdir` | `mkdir` 29536–29548 | 创建远端目录 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/create_folder` | `create_folder` 29558–29572 | 创建远端新文件夹 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/create_text_file` | `create_text_file` 29582–29600 | 新建远端文本文件 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/rename` | `rename` 29610–29642 | 远端重命名 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/delete` | `delete` 29650–29670 | 删除/移至远端回收站 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/delete_permanent` | `delete_permanent` 29678–29694 | 远端永久删除 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/restore_trash` | `restore_trash` 29704–29738 | 恢复回收站项 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/empty_trash` | `empty_trash` 29831–29889 | 清空回收站 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/connect-j6` | `connect_j6` 29899–30046 | 专用板卡快捷登录 | 专用认证：预置凭据已清空；其他逻辑保留 |
| `POST /api/connect-adb-j6` | `connect_adb_j6` 30054–30207 | 专用 ADB 隧道快捷登录 | 专用认证：预置凭据已清空；其他逻辑保留 |
| `POST /api/compress` | `compress` 30215–30265 | 远端归档压缩 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/extract` | `extract_archive` 30277–30320 | 远端归档解压 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/paste` | `paste` 30328–30430 | 远端复制/移动 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/resolve_unique_path` | `resolve_unique_path` 30442–30472 | 计算不冲突路径 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `POST /api/check_conflicts` | `check_conflicts` 30482–30500 | 检查路径冲突 | 文件：路径、权限、覆盖、数据完整性及清理 |
| `GET /api/image_dl_progress` | `image_dl_progress` 34992–35000 | 查询图片传输进度 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `GET /api/upload_progress` | `upload_progress` 35008–35018 | 查询上传进度 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/upload_restore_check` | `upload_restore_check` 35028–35171 | 上传恢复检查 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `GET /api/transfers` | `list_transfers` 35179–35237 | 列出传输任务 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/upload_verify` | `upload_verify` 35247–35297 | 校验上传文件 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/upload_cancel` | `upload_cancel` 35305–35349 | 取消上传 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `GET /api/transfer_profile` | `transfer_profile` 42290–42292 | 读取传输能力/配置 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/direct_upload_prepare` | `direct_upload_prepare` 42302–42431 | 准备 HTTP 直传 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/direct_upload_stop` | `direct_upload_stop` 42439–42473 | 停止直传服务 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/upload_stream` | `upload_stream` 42481–42737 | 流式上传 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/upload_chunk` | `upload_chunk` 42991–43411 | 分片上传 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/upload` | `upload` 43925–44204 | 普通文件上传 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `GET /api/download_prepare` | `download_prepare` 44230–44387 | 准备文件/文件夹下载 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/download_prepare_multi` | `download_prepare_multi` 44407–44535 | 准备多文件下载 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `GET /api/download_status` | `download_status` 44668–44696 | 查询下载状态 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `GET /api/download_chunk` | `download_chunk` 44704–44981 | 分片下载 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/download_finish` | `download_finish` 44993–45072 | 结束下载并清理 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `GET /api/download` | `download` 45206–45591 | 直接 SSH/SFTP 流下载 | 传输：文件权限、校验、任务竞态、监听及暂存 |
| `POST /api/terminal/close` | `close_terminal` 45646–45670 | 关闭 SSH 终端 | 终端：命令执行、WebSocket、会话及代理 |
| `WEBSOCKET /ws/terminal` | `terminal_ws` 45678–46307 | SSH 终端 WebSocket | 终端：命令执行、WebSocket、会话及代理 |
| `WEBSOCKET /ws/camera_stream` | `camera_stream_ws` 46457–47022 | 相机 WebSocket 流 | 监控：目标权限、硬件兼容、负载及隐私 |
| `POST /api/port_forward/add` | `api_port_forward_add` 47695–47845 | 创建 TCP 转发 | 网络：监听范围、SSH 目标授权、系统网络变更 |
| `POST /api/port_forward/remove` | `api_port_forward_remove` 47853–47865 | 删除端口转发 | 网络：监听范围、SSH 目标授权、系统网络变更 |
| `POST /api/port_forward/restore` | `api_port_forward_restore` 47873–47919 | 恢复转发规则 | 网络：监听范围、SSH 目标授权、系统网络变更 |
| `GET /api/port_forward/list` | `api_port_forward_list` 47927–47973 | 列举转发 | 网络：监听范围、SSH 目标授权、系统网络变更 |
| `GET /api/internet_proxy/status` | `api_internet_proxy_status` 47989–48013 | 查询自动联网代理状态 | 网络：监听范围、SSH 目标授权、系统网络变更 |
| `GET /api/internet_proxy/list` | `api_internet_proxy_list` 48021–48045 | 列举代理状态 | 网络：监听范围、SSH 目标授权、系统网络变更 |
| `POST /api/internet_proxy/disable` | `api_internet_proxy_disable` 48053–48060 | 关闭/清理代理 | 网络：监听范围、SSH 目标授权、系统网络变更 |
| `POST /api/port_forward/cleanup_orphans` | `api_port_forward_cleanup_orphans` 48064–48108 | 清理孤立转发 | 网络：监听范围、SSH 目标授权、系统网络变更 |

共 99 个显式路由（HTTP 96、WebSocket 3）。

## 本次实际验收

- 四个预置凭据变量清空：通过。
- 原始凭据值全文复查：通过。
- 原始与交付源码行数一致，差异仅在凭据赋值行：通过。
- Python 完整语法编译：通过。
- 其他原有功能及默认配置未作修改。
- 全量业务运行、真实设备回归、依赖漏洞扫描、独立安全测试：尚未执行。

交付源码 SHA-256：`c54cc527869f7022e2bf25aefe599ca410b964a88dd24b4155ce305c047d9b56`。

建议维护者在发布之前完成凭据轮换、旧 Git 历史检查、实际设备测试及版权/许可确认。由于用户明确要求不修改其他代码，上述风险只记录，未进行修复。

## 补充审计：局域网协作与串口双向文件传输

### 局域网协作

- `WEB_DESKTOP_BIND_HOST` 与 `PORT_FORWARD_BIND_HOST` 均为 `0.0.0.0`；程序枚举本机地址，控制窗口可以点击复制局域网访问地址（6697–6701、78755–78769、79135–79149）。
- 保存连接由浏览器存储和共享服务端 JSON 组成，加载时服务端同 ID 条目优先；普通活动会话也可能恢复到空浏览器配置（52910–52954、57170–57246）。这不是独立用户认证或权限隔离，可能共享运行时认证材料。
- 同一服务可以供多浏览器访问，但没有证据表明提供独立团队账号、成员邀请、细粒度共享授权、多人实时终端同步或协作编辑冲突合并。任务、会话、串口、远端文件及映射的并发行为需要实际验证。
- 本机串口、插件、本地缓存和映射端口在 WebDesk 运行机，而非访问者电脑。仅在可信隔离网络提供访问，不直接开放公网。
- 建议验收：两台获准客户端访问同一服务，分别核查连接资料共享、会话恢复、独立 SSH 登录、串口归属、访客 RAW/YUV 上传、端口映射连通性与关闭影响，以及外部访问限制。

### 串口双向文件传输

- `_serial_remote_target`（16067–16139）直连时选择 SSH 目标，有跳板时选择最后一级跳板；本机模式使用运行机的物理串口。
- `serial_agent_install`（18419–18478）通过空闲串口 Shell 注入传输函数；上传由浏览器按钮和目标路径表单发起，下载由板端 `wdcat` 命令触发。浏览器自动识别、轮询进度、接收文件并发起下载（69938–70038、70175–70298）。
- 协议包含分块压缩/编码、校验及缺块补传。需验证 Shell 工具兼容性、目录写权限、同名覆盖、取消后的暂存数据、物理串口占用处理及并发操作。
- 建议验收：本机串口、直连远端串口、最后一级跳板串口；在没有 IP 网络的授权测试目标上登录 Shell，安装底座，上传并通过 `wdcat` 下载已知样本，核对大小及校验值；测试上传/下载取消、断线、空间不足、缺块和重复操作。
- 状态：以上为基于源码的操作路径复核和验收建议，不是实机测试通过记录。未修改任何 Python 代码。
