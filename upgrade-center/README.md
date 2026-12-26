# 升级中心

统一查看五个组件的更新与日志。`--startup` 仅开面板，普通无参启动会申请管理员权限并检查版本。自动更新频率界面只读取或调整已登记的 `UpgradeCenter-DailyUpdate` 任务；新装不会自动创建该任务，没有受信任的同名任务时控件会禁用并显示原因。

如需在新部署中使用无人值守更新，可在任务计划程序手工创建同名任务：触发器设为每天（之后再从界面选择更细的间隔）；操作程序为 `D:\APP\upgrade-center\bin\UpgradeCenter.exe`，参数 `--daily`，起始位置 `D:\APP\upgrade-center`；选择“仅当用户登录时运行”，**不要**勾选“使用最高权限运行”。保存后先核对控制页识别到正确任务；未完成部署或不希望自动更新时不要创建。

## 构建与启动

从仓库根目录执行：

```powershell
.\upgrade-center\build.cmd
```

核对依赖与本机配置后，在仓库根目录启动：

```powershell
.\upgrade-center\bin\UpgradeCenter.exe --startup
```

## 使用前请确认

需要 PowerShell、npm、WinGet 以及相应软件。部署目录默认 D:\APP\upgrade-center。核对各 worker 的安装路径和可选代理，确认版本与备份后再执行升级。自动计划与登录打开窗口是独立操作。
