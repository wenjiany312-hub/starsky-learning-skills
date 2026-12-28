# StarSky 学完就用

把一篇文章变成一次能验证、能复用的小实验。这里分享我自己写的中文学习 Skill 和空白记录卡。

[学习专区](https://starskyai.cc/learn) · [我从土豆姐的 pstack 学到了什么](https://starskyai.cc/learn/pstack) · [阅读 Skill](skills/learn-to-apply/SKILL.md) · [复用卡](learning-card.md)

## 这个 Skill 会交付什么

给它几篇材料和一个你想改善的场景，它会合并重复说法、追到原作、区分原意和推断，选一个小实验，最后留下一张复用卡。需要对外分享时，可以再加一句“把这次学习写成第一人称笔记，先给我草稿”。它不会自行发布，也无法替你访问没有权限的内容。

## 先试一次

把下面的话连同一篇文章和一份脱敏样例发给 AI。

> 学完就用。请找出我今天可以试的一个方法，核对原始出处。拿同一份样本比较前后效果，故意放一个错误进去，看检查会不会失败。最后把下次能复用的步骤给我。

例如，把“防泼水”的产品资料和写成“可长时间浸水”的商品文案交给 AI。成功的标准是指出无依据的承诺，并且在改回“防泼水”后不再误报。

## 在 Codex 里复用

[下载 ZIP](https://github.com/wenjiany312-hub/starsky-learning-skills/archive/refs/heads/main.zip) 并解压，把 `skills/learn-to-apply` 整个文件夹复制到你的项目目录下的 `.agents/skills/`，最终路径为 `.agents/skills/learn-to-apply/SKILL.md`，如有同名目录先比较内容。新会话中输入 `$learn-to-apply`，附上材料与要改善的场景。也可以让 AI 直接阅读 SKILL.md。无需安装脚本或额外插件。读取链接需要对应工具支持，模型调用可能有费用。

只分享你有权使用的材料。请先移除客户信息、账号、密钥和内部路径。学习实验用样例或隔离副本，发布前单独审核。

本项目受 [Lauren Tan 的 pstack](https://github.com/cursor/plugins/tree/main/pstack) 启发，独立编写，未包含其插件代码或任何业务项目源码。

## 许可

本仓库原创内容采用 [MIT 许可](LICENSE)。允许使用、修改、再分发和商用，须保留版权与许可声明。外部链接所指内容遵循各自许可。
