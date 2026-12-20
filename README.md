# 伊辛云帮助中心 · 现代版

[打开在线演示](https://hypho.github.io/isingq-help-modern/)　·　[讨论现代版](https://github.com/Hypho/isingq-help-modern/discussions)　·　[对比优化版](https://hypho.github.io/isingq-help-classic/)

本原型用于评审伊辛云帮助中心。五个栏目共 27 个页面，支持电脑和手机浏览。下载本仓库的 `index.html` 后也能离线打开。入口页按任务选路，教程按步骤操作，实验区可以改输入和核对结果，参考页支持定位字段。

## 怎样浏览

[认识伊辛云](https://hypho.github.io/isingq-help-modern/#intro) 把三类起点和两个实验集中放在同一张内容卡片中。点整列即可进入工具。长文档在右侧自然向下阅读，左侧目录保持可见。

- 顶部五个栏目分别记住当前标签页的阅读位置。再次点已选栏目，或使用目录题头的房子图标，返回该栏目首页。Ctrl K 搜索，按 ? 打开使用帮助。
- [三分钟入门](https://hypho.github.io/isingq-help-modern/#intro?guide=1)显示当前步骤。[点钞与称重](https://hypho.github.io/isingq-help-modern/#intro?lab=counting)、[配送路线优化](https://hypho.github.io/isingq-help-modern/#intro?lab=route)、[基站分频](https://hypho.github.io/isingq-help-modern/#intro?lab=cut)也可以从“交互实验”单独打开。
- 技术参考用 GET 和 POST 标出请求方式。案例中心默认收起场景目录。更新日志按组件筛选后，左侧只列出有记录的月份。
- 手机点左上角打开目录，顶部五个栏目会留在原位，下面的文章列表可以独立滚动。

## 阅读与实验

- 首页的“更多入口”保留接入方式、Agent、基站实验和规模演示。入门第三步可以播放、回看或直接跳到五幅图解中的任意一幅。
- 教程可按步骤跳转，页面向下滚动后保留紧凑步骤栏。窄屏可先展开准备清单，再按步骤阅读。
- [提交计算任务](https://hypho.github.io/isingq-help-modern/#api) 支持直接复制接口地址和筛选字段。通过顶栏暂时切到其他栏目再回来，页面在本次打开期间保留筛选条件、示例语言与阅读位置。
- [特征选择](https://hypho.github.io/isingq-help-modern/#case3) 和 [离线沙盒](https://hypho.github.io/isingq-help-modern/#sandbox) 支持全屏。Esc 先退出全屏，再关闭弹窗。

## 建议试用

- [快速开始](https://hypho.github.io/isingq-help-modern/#intro?guide=1)　用点钞和称重理解两种计算思路，再看四个配送点如何建模。
- [使用指南](https://hypho.github.io/isingq-help-modern/#methods)　从业务问题、已有模型或矩阵中选择起点，再按环境选择网页端、HTTP、Python 或 MCP。
- [第一个 API 任务](https://hypho.github.io/isingq-help-modern/#first)　按步骤在本地验证，使用步骤条直接跳到“核验结果”。
- [技术参考](https://hypho.github.io/isingq-help-modern/#api)　查找 `questionType`，切到 [SDK 方法](https://hypho.github.io/isingq-help-modern/#api:sdk) 搜索 `use_credit`。
- [案例中心](https://hypho.github.io/isingq-help-modern/#cases)　搜索“旅行商 QUBO”，进入[配送实验](https://hypho.github.io/isingq-help-modern/#delivery)，核对调整前后的里程。
- [更新日志](https://hypho.github.io/isingq-help-modern/#log)　筛选硬件或优解助手，查看对应版本的影响和来源。

## 怎样反馈

请在 [Discussions](https://github.com/Hypho/isingq-help-modern/discussions) 中描述设备、页面、想完成的任务、实际体验和期望。欢迎附上已脱敏的截图。讨论区公开可见，请勿粘贴任何密钥、个人信息、客户数据或内部材料。

页面演示在浏览器本地运行，无需登录，不会自动创建云端计算任务。演示数据用于理解操作流程。标注“待确认”的能力和实测指标尚未定稿。外部控制台、联网安装及自行执行的云端命令不属于本地演示，真实提交前请核对权限与费用。

## 本地查看

下载 index.html 后用近期版本的 Chrome 或 Edge 打开即可。网页所需图片、脚本和样式均已内嵌。
