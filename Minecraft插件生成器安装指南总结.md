Minecraft插件生成器安装指南总结
 
一、环境准备
 
1. Java环境配置（必要条件）
- 需安装JDK 8及以上版本，涵盖Windows、macOS、Linux系统的安装步骤，包括下载链接、环境变量配置及验证方法。
- 验证方式：在命令提示符中输入 `java -version` 和 `javac -version` ，若显示版本信息则安装成功。
2. Maven安装（提示）
- 用于编译插件代码，提供各系统安装步骤：Windows需下载压缩包并配置环境变量，macOS和Linux可通过包管理器安装。
 
二、安装方法
 
- 本地直接运行：
1. 创建 .env 文件并配置环境变量；
2. 安装Node.js依赖；
3. 启动服务器后，通过 http://localhost:3000 访问。
 
三、配置选项
 
1. 环境变量（.env文件）
变量名 描述 默认值 
> PORT 服务器端口 3000
> DEEPSEEK_API_KEY DeepSeek API密钥（必填） 无 
> MAX_CONCURRENT_GENERATIONS 最大并发生成数量 5 
> GENERATION_TIMEOUT 生成超时时间（毫秒） 300000 
> CLEANUP_INTERVAL 临时文件清理间隔（毫秒） 3600000 
2. 高级自定义：
-  server.js ：调整服务器设置和生成逻辑；
-  public/css/style.css ：自定义UI样式；
-  public/js/main.js 和 public/js/generate-result.js ：修改前端交互逻辑。
 
四、故障排除
 
- 常见问题：
- 服务器启动失败：检查Node.js安装、依赖及端口占用情况；
- 插件生成失败：验证Java和Maven配置、DeepSeek API密钥有效性，查看服务器日志；
- Docker相关问题：确保Docker服务运行、权限正确，尝试重新构建镜像（ `docker build --no-cache -t minecraft-plugin-generator .` ）。
- 日志文件：
- 控制台输出：运行 node server.js 时的终端输出；
- Docker日志： `docker logs <container_id`> 。
 
五、更新指南
 
- 本地部署更新：安装新依赖后重启服务器。