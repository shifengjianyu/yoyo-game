# 聊天总结

这个文件用来给另一台电脑上的 Codex 阅读，让它知道这个项目之前发生过什么。

## 项目位置

本机项目文件夹：

```text
/Users/fengshi/Documents/yoyo
```

当前主要入口文件：

```text
index.html
```

## 当前版本

当前 `index.html` 是《城市开车模拟器》。

玩法大概是：

- 方向键开车。
- `↑` 往前开。
- `↓` 往后倒车。
- `←` 往左转。
- `→` 往右转。
- `空格` 使用车辆特殊能力。
- `R` 重新开始。
- 白天和夜晚循环。
- 白天可以接普通乘客赚钱。
- 晚上可能接到危险乘客。
- 撞到路人会增加警戒值并引来警车。
- 警车会追玩家。
- 车辆可以升级成救护车、消防车。
- 消防车可以喷水枪。

## 之前做过的版本

这个项目之前在聊天里尝试过很多小游戏方向，包括：

1. 手机触屏版 2D 矿洞冒险游戏。
2. 双人单机类 Minecraft 平面生存。
3. 队友、Boss、怪物波次、武器升级版本。
4. 飞机驾驶和航空母舰题材版本。
5. 基地随机匹配战。
6. 五人小队怪兽追逐战。
7. 后室五人小队。
8. 后室三阶段逃生，带脑子值、杏仁水、枪、刀、伪人和实体。
9. 后室 3D 感追逐。
10. 当前的城市开车模拟器。

注意：这些旧版本当时没有及时保存到 Git，也没有提交历史，所以不能自动恢复完整旧代码。现在仓库里主要保存的是当前版本和以后手动保存的版本。

## 已保存的版本文件

目前 `versions/` 里有：

```text
versions/driving-simulator.html
```

它是当前开车模拟器的备份版本。

以后每做一个新游戏，建议复制一份到 `versions/`，例如：

```text
versions/backrooms-game.html
versions/chase-game.html
versions/base-battle.html
versions/mine-adventure.html
```

## GitHub 同步规则

GitHub 只能同步项目文件，不能同步 Codex 的聊天界面。

如果想让另一台电脑知道聊天内容，需要把重要内容写进项目文件，比如这个：

```text
docs/chat-summary.md
```

另一台电脑同步后，可以让 Codex 先阅读：

```text
请先阅读 README.md 和 docs/chat-summary.md，然后继续开发这个项目。
```

## 每次开发前后怎么同步

开始开发前：

```bash
git pull
```

改完以后：

```bash
git add .
git commit -m "更新游戏"
git push
```

另一台电脑继续开发前，也先运行：

```bash
git pull
```

## 给之后 Codex 的提示

如果在另一台电脑继续开发，请先做这些事：

1. 阅读 `README.md`。
2. 阅读 `docs/chat-summary.md`。
3. 阅读当前 `index.html`。
4. 不要以为聊天记录会自动同步。
5. 如果用户要保留旧版本，请先复制当前 `index.html` 到 `versions/`。
6. 继续保持单文件小游戏风格，主要代码都写在 `index.html` 里，除非用户明确要求拆分。

## 用户偏好

用户喜欢快速试玩小游戏，经常会临时换题材。

常见要求：

- 直接修改 `index.html`。
- 做完以后告诉改了什么。
- 检查 JavaScript 有没有报错。
- 游戏要能直接在浏览器打开玩。
- 旧版本最好保存到 `versions/`。
