# harbor中如何使用docker

## 1. 构建一个docker

```python
# 1. 构建 docker exec 命令
    full_command = [
        "docker", "compose",
        "--project-name", self.session_id,
        "-f", *self._docker_compose_paths,
        "exec",
        "-T",  # 不分配 TTY
        "-w", cwd or "/workspace",  # 指定工作目录
        "--user", user or self.default_user,  # 执行用户
        "main",  # 服务名
        "bash", "-c", command  # 待执行命令
    ]
```

 

- 每个 Trial 对应一个独立的 Docker 容器，网络可选关闭
- 



## 2  执行测试流程

```python
# 启动环境
...
        await asyncio.wait_for(
            self.environment.start(force_build=self._force_build)
...
```



## 3 安装agent（以claude code为例）

```python
async def install(self, environment: BaseEnvironment) -> None:
    # 1. 安装依赖（root）
    await self.exec_as_root(environment, """
        if command -v apt-get &> /dev/null; then
            apt-get update && apt-get install -y curl bash nodejs npm;
        elif command -v yum &> /dev/null; then
            yum install -y curl;
        fi
    """)

    # 2. 安装 claude-code CLI（作为普通用户）
    await self.exec_as_agent(environment, """
        curl -fsSL https://claude.ai/install.sh | bash &&
        echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc &&
        claude --version
    """)
```





## 4 执行测试（以claude code为例）

```python
async def run(self, instruction: str, environment: BaseEnvironment, context: AgentContext) -> None:
    # 1. 构建 CLI 命令，加入配置的 flags
    flags = self.build_cli_flags()  # --model xxx --max-turns 10 等
    env = self.resolve_env_vars()  # ANTHROPIC_API_KEY 等环境变量

    # 2. 将 instruction 写入临时文件
    await environment.upload_file(
        source_content=instruction,
        target_path="/tmp/instruction.md",
    )

    # 3. 执行 claude run 命令
    await self.exec_as_agent(environment, f"""
        export PATH="$HOME/.local/bin:$PATH" &&
        claude run --file /tmp/instruction.md {flags}
    """, env=env)
```



# docker Image 的来源

镜像获取的方式有2种，是由task.toml中的配置决定  

```python
# task.toml 中的配置
[environment]
docker_image = "ubuntu:24.04"  # 可选，设置则使用预构建镜像，未设置则从本地 Dockerfile 构建
```

- 1 预构建镜像
  
     镜像来源：公共registry、私有registry和本地镜像

- 2 从本地dockerfile构建





# 完整执行流程

1. 启动前检查：是否有 docker_image 配置、是否强制构建
2. 拉取/构建：拉取预构建镜像，或从 Dockerfile 构建本地镜像
3. 验证 OS：检查镜像操作系统与 Task 要求是否匹配
4. 启动容器：基于镜像启动独立的隔离容器
5. 执行测试：Agent 安装、执行、验证流程




