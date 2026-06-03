# Tandaikun Design Extract Kit

一个面向品牌官网、竞品页面、落地页优化的设计提取与质检工具包。

这个仓库基于 MIT 开源项目 `design-extract / designlang` 改造。它可以从一个网站里提取颜色、字体、间距、组件结构、Tailwind 配置、Figma 变量、可访问性问题和设计评分。

## 能用来做什么

- 提取竞品官网设计系统
- 检查自己的官网是否有设计问题
- 给 Codex / Claude 提供页面设计参考
- 生成品牌视觉规范
- 做官网改版前后的设计对比

## 适合你的业务场景

- 品牌官网升级
- 医美 / 美业门店官网设计
- 招商落地页设计复盘
- 客户方案页面视觉质检
- 把优秀网站风格提取后改成自己的模板

## 快速使用

```bash
npm install
npx designlang https://example.com
```

输出会进入：

```text
design-extract-output/
```

## 推荐工作流

1. 找一个你觉得高级的官网。
2. 用本工具提取设计系统。
3. 把输出的 Markdown、tokens、Tailwind 配置交给 Codex。
4. 让 Codex 按你的行业和品牌重新设计页面。
5. 再用本工具复查新版页面。

## 上游来源

本项目基于以下 MIT 开源项目改造：

- https://github.com/Manavarya09/design-extract

原始 README 保留在：

- `UPSTREAM_README.md`

## License

MIT. See `LICENSE`.

