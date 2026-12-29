# 1Click Ecommerce Listing · 跨境电商上架助手

**简体中文** · [English](./README.en.md)　|　[看完整样例](./examples/cable-box.md) · [下载工具包](https://github.com/EchoTrails/1click-ecommerce-listing/archive/refs/heads/main.zip) · [查看 Skill](./skills/ecom-listing/SKILL.md)

把一份商品规格卡交给 AI，拿回英文标题、五点描述、商品详情、搜索词候选和七张图的拍摄脚本。每条卖点都能回到原始资料，缺少证据的说法单独留给运营复核。

**举个例子：外长 30 cm 的理线盒，能写“适配 30 cm 插排”吗？**

![理线盒示意图：已知外尺寸 30 × 12 × 11 cm，尚未确认内部能放下多长的插排](./assets/cable-box.svg)

不能只看外长。盒壁会占用空间，插头伸出多少、线缆怎么弯也会影响适配。下面这两句话看似只差几个单词，给买家的承诺却完全不同。

| 可写进草稿 | 先留在复核表 |
| --- | --- |
| The box measures 30 cm long **on the outside**. | Fits a 30 cm power strip. |
| An opening at each short end lets cables run in either direction. | Fits all plugs. |

[查看这个 SKU 的完整交付稿 →](./examples/cable-box.md) 包括三个标题备选、五点描述、七条图片提示词，以及三条被删掉的宣传语和原因。

## 三种用法，选一种就够了

### 1. 不装插件：填一张离线资料卡

[下载 ZIP](https://github.com/EchoTrails/1click-ecommerce-listing/archive/refs/heads/main.zip) → 解压 → 双击 **`brief.html`** → 选择「填入理线盒示例」或输入自己的商品 → 复制指令给 AI 助手。

[资料卡源码](./brief.html)是一个独立 HTML 文件，无需服务器、账号或 API 密钥。它在本地整理提示词，**不会调用模型或上传资料**。生成文案需要你自己的 AI 助手。关闭页面前可保存 TXT；交给外部服务前，请先移除敏感信息。

### 2. 直接复制这段话

```text
请为 Amazon 美国站的居家办公用户写一套美式英语 Listing，复核备注用中文。
店铺别名 Studio-A，SKU CB-30-IV。两者只用于内部交接。

已知：象牙白 ABS 理线盒一件，含可拆卸盒盖，不含线材和插排；
外尺寸长 30 × 宽 12 × 高 11 cm，两个短边各有一个出线口。
未知：内尺寸、开口宽度、插排适配和阻燃性能。

给出 3 个不同角度的标题、5 条不重复的卖点、一段详情、按意图分组的搜索词，
再写 1 张主图和 6 张辅图的拍摄脚本。每张图回答一个购买问题。
单独列出每条文案的事实依据、缺证据而删掉的说法和需要补充的资料。
不要杜撰参数、评价、销量或认证。只交付草稿，不登录或发布。
```

### 3. 重复使用：加载 `ecom-listing` Skill

把整个 [`skills/ecom-listing`](./skills/ecom-listing/) 目录复制到支持 `SKILL.md` 的助手所使用的技能目录，保留文件夹名。加载后，可以这样提问：

```text
用 $ecom-listing 处理这两份规格卡。A 店美国站用美式英语，B 店德国站用德语。
把两个 SKU 分开写。只有 A 款提供了内尺寸，别把它沿用到 B 款。
每份草稿附一张中文版交接单，标出还不能对外承诺的内容。
```

只需要标题或主图脚本时，直接指定范围即可。Skill 使用助手本身的语言能力，不附带模型，也不生成成品图片。

## 从文案到上架：多店铺团队怎么交接？

假设 A 店卖 30 cm 象牙白款，B 店卖 40 cm 灰色款。复制 A 店的文案、把数字改成 40，最容易漏掉的是图二的尺寸箭头、图七的装箱清单，或另一款才有的配件。可以按 **店铺别名 × 站点 × SKU** 拆开交接：

| 店铺 / 站点 | SKU | 文案与图片 | 发布前要解决的问题 |
| --- | --- | --- | --- |
| Studio-A / US | CB-30-IV | 标题 1 待选定，图稿 v1 | 尺寸图标清外沿；未证实的适配说法不发布 |
| Studio-B / DE | CB-40-GR | 单独建稿，未配图 | 等灰色款实拍和规格卡，不复用 A 店图包 |

交接单解决「哪一套稿件」，打开店铺后台时还要确认「谁在操作哪一家店」。如果团队已经在用 ERP 或店铺管理工具，可以沿用现有流程。

需要集中管理跨境店铺的团队，也可以了解[飞跨浏览器](https://www.feikua.net/)。例如，按[店铺独立环境](https://www.feikua.net/cores/storesafe.html)区分工作入口，按[团队协同管理](https://www.feikua.net/cores/teamwork.html)为运营同事分配相应权限，发生错版时结合[操作记录](https://www.feikua.net/cores/operationtraceability.html)和内部版本单排查。**操作日志不能替代稿件审批**，最后仍要人工对照后台店铺、SKU 和图片版本。

以上为可选的协作示例，功能说明来自飞跨官网。本项目未接入飞跨或任何电商后台，不读取店铺凭据，也不会代你发布。

## 常见问题

**可以用来写 TikTok Shop、Shopee 或独立站文案吗？**

可以在资料卡里更换平台、市场与语言，指定短标题、卖点卡或详情段落。示例的「五点、七张图」是编辑模板，不是所有平台的固定要求。上架前请按目标站点和类目复核。

**搜索词是热门词吗？**

不是。它们来自产品特征和购买意图，不代表搜索量、排名或投放效果。

**手头只有图片怎么办？**

先写看得见的颜色、外观和结构。没有比例尺，不从图片估尺寸；没有材质或检测资料，不补写性能。把缺的字段留在复核表里。

---

灵感来自 [coolqoo / 1click-ecom-detailpage](https://github.com/coolqoo/1click-ecom-detailpage) 的电商图包工作流。这里侧重商品事实、英文 Listing 和发布前交接，可以独立使用。示例商品和店铺均为虚构。
