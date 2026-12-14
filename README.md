# test-lab-course

C++17 软件工程与 Gitlet 实验课程的教师管理总仓库，通过 Git Submodule 组织学生端公开仓库与教师端私有评测仓库：

- `test-lab`（Public）：面向学生的课程仓库，包含讲义、Starter 代码、构建配置与本地公开自测。
- `test-lab-private`（必须设为 Private）：面向教师/助教的私有评测仓库，包含参考解答、私有验收测试集与临时目录独立评测脚本 `scripts/grade.py`。

## 克隆本仓库（含子模块）

```bash
git clone --recurse-submodules git@github.com:shadow-opt/test-lab-course.git
```

如果此前只克隆了外层仓库、子模块目录为空，可运行：

```bash
git submodule update --init --recursive
```

## 本地验证全部参考解答

> Windows 提示：请在 `MSYS2 UCRT64` 终端中运行以下命令，避免普通 PowerShell 命中 `system32\bash.exe`。

```bash
python3 test-lab-private/scripts/grade.py --use-solutions --lab all
```

## 学生交卷与助教收件

只向学生分发 `test-lab`。学生按[交卷指南](test-lab/docs/05-submit.md)把实现和 Lab 0 的 Git 历史文件推送到自己的 GitHub 仓库。助教取回指定提交后按[教师端说明](test-lab-private/README.md)在受限环境内运行评测。发布前可执行 `python3 test-lab-private/scripts/test_submission.py -v` 验证离线交卷流程。

## 推送到 GitHub（建好三个远端空仓库后）

```bash
git -C test-lab push -u origin main
git -C test-lab-private push -u origin main
git push -u origin main
```
