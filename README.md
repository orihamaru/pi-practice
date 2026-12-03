# pi-practice

Pi Agent 系列实践作业的个人仓库：报告、截图与后续的本地开发都放在这里。

- **仓库地址（提交作业用）**：https://github.com/orihamaru/pi-practice
- **小组 Organization**：`sys-analysis-design-team`
- **小组仓库（Pi02 任务一，组长创建）**：https://github.com/sys-analysis-design-team/pi-hunnu-2026

## 作业索引

| 作业 | 内容 | 报告 | 状态 |
| --- | --- | --- | --- |
| 实践课1（Pi01） | Pi Agent 安装与使用（S1–S8） | [report/practice_1Pi/README.md](report/practice_1Pi/README.md) | 已完成 |
| 实践课2（Pi02） | 小组建仓与 Pi Agent 源码阅读 | [report/practice_2Pi/README.md](report/practice_2Pi/README.md) | 任务二、任务三已完成（待提交 Issue） |
| 实践课3（Pi03） | 源码获取、依赖安装与本地编译 | [report/practice_3Pi/README.md](report/practice_3Pi/README.md) | 已完成 |
| 实践课4（Pi04） | 模型调用与运行流程（加日志、对比两次会话） | [report/practice_4Pi/practice-04.md](report/practice_4Pi/practice-04.md) | 已完成 |
| 实践课5（Pi05） | 源码泛读与功能定位（时序图、恢复会话对照） | [report/practice_5Pi/practice-05.md](report/practice_5Pi/practice-05.md) | 已完成 |

## 目录结构

```text
pi-practice/
├── README.md
└── report/
    ├── practice_1Pi/
    │   ├── README.md                      # Pi 安装与使用报告
    │   └── images/                        # S1–S8 截图与测试原图（13 张）
    └── practice_2Pi/
        ├── README.md                      # 任务二、任务三报告
        └── images/
            ├── s1-source-info.png         # S1：当前目录、远端、分支、提交编号
            └── module-deps.png            # 模块层级与依赖关系图
    └── practice_3Pi/
        ├── README.md                      # 源码获取、依赖安装与本地编译报告
        └── images/                        # S1、S3、S4、S5、S6 截图（7 张）
    └── practice_4Pi/
        ├── practice-04.md                 # 模型调用与运行流程报告
        └── images/                        # S1—S6 截图与模块调用简图（10 张）
    └── practice_5Pi/
        ├── practice-05.md                 # 源码泛读与功能定位报告
        └── images/                        # 图1 时序图、图2 对照图与三次运行截图（5 张）
```

## 约定

- 报告与截图都放在 `report/<作业名>/` 下，图片用相对路径引用，保证在 GitHub 网页上可直接显示。
- 依赖关系图以图片形式提供，保证在 GitHub 网页上可直接查看。
- 每份报告的结论都标注依据文件或代码位置，便于核对。
