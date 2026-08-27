# Xiaohongshu Scheduler Skill

用于 Codex 的小红书内容策划、创作、审核、排期和安全发布协作 Skill。

## 能做什么

- 建立账号定位与内容栏目
- 生成标题、正文、封面文字、标签和素材清单
- 维护内容日历与发布队列
- 在具备已登录的官方发布页面或获准发布工具时，协助设置定时发布
- 记录发布结果并根据数据复盘

## 安全边界

Skill 不保存账号密码、Cookie 或验证码。生成草稿和排期不等于公开发布；真正点击发布或定时发布前，必须让用户确认最终内容、账号、时间和时区。遇到验证码或平台风控会停止并让用户接管。

## 安装

1. 从 GitHub Releases 下载 `xiaohongshu-scheduler.zip`。
2. 将 ZIP 解压到 Codex Skills 目录。
3. 确认最终文件路径为：

   `~/.codex/skills/xiaohongshu-scheduler/SKILL.md`

   Windows 通常为：

   `C:\Users\你的用户名\.codex\skills\xiaohongshu-scheduler\SKILL.md`

4. 重启 Codex 或开始一个新任务。

## 使用示例

- `用 $xiaohongshu-scheduler 给我的读书账号做未来两周的内容排期。`
- `用 $xiaohongshu-scheduler 把这个选题写成一篇待审核的小红书笔记。`
- `用 $xiaohongshu-scheduler 检查队列中已批准的内容，并协助设置定时发布。`

首次使用时会创建账号档案和内容队列。先填写定位、受众、频率与审核人，再开始批量策划。

## 发布 GitHub Release

1. 建立公开 GitHub 仓库，并上传本目录中的源码文件。
2. 创建标签，例如 `v0.1.0`。
3. 创建 Release，并上传 `xiaohongshu-scheduler.zip`。
4. 固定下载地址格式：

   `https://github.com/yinyangcat12/xiaohongshu-scheduler/releases/latest/download/xiaohongshu-scheduler-v0.1.0.zip`

## License

MIT

