# CSS学习笔记
## 1. CSS怎么写
1. 新建style.css,在HTML的<head>里引入
- <link rel="stylesheet" href="style.css">
2. CSS基本格式
- 选择器 {
- 属性: 值;
- }

## 2. 三种常用选择器
- (标签选择器：选中所有 p)
- p {
- color: #333;
- }
- (类选择器：最常用，HTML 里写 class="card")
- .card {
- background: #fff;
- }
- (ID 选择器：HTML 里写 id="header"，一个页面尽量唯一)
- #header {
- height: 60px;
- }
- (后代选择器：选中 .card 里面的 h3)
- .card h3 {
-  margin-top: 0;
- }
- 伪类：常用hover
- .button:hover {
- background: #0958d9;
- }(表示鼠标移上去时改变样式）
- 优先级：ID>类>标签

## 3. 盒模型
- 每个元素都是一个盒子
- 内容 content
- 内边距 padding
- 边框 border
- 外边距 margin
- 示例：
- .box {
- width: 200px;
- height: 100px;
- padding: 16px;
- border: 1px solid #ccc;
- margin: 20px;
- }
- box-sizing
- * {
- box-sizing: border-box;
- }(这样width:200px就包含padding和border,更好算尺寸）
- margin和padding区别
- .card {
- padding: 16px; (盒子内部留白)
- margin: 20px;  (盒子外部间距)
- }
- padding:内容和边框之间的距离
- margin：元素和其他元素之间的距离

## 4. 颜色、字体、背景
1. 颜色
- color: red;
- color: #333333;
- color: rgb(51, 51, 51);
- color: rgba(0, 0, 0, 0.1); (最后是透明度)
- color控制文字颜色 background控制背景
2. 字体和文字
- body {
- font-family: Arial, "Microsoft YaHei", sans-serif;
- font-size: 16px;
- line-height: 1.6;
- color: #333;
- }
- h1 {
- font-size: 28px;
- font-weight: bold;
- text-align: center;
- }
- 常用属性：
- font-family：字体
- font-size:字号
- font-height:粗细
- line-height:行高
- text-align:文字对齐
3. 背景
- .card {
- background-color: #fff;
- border-radius: 8px;
- }

- .banner {
- background-image: url("bg.jpg");
- background-size: cover;
- background-position: center;
- background-repeat: no-repeat;
- }
- 最基础的
- background-color
- border-radius
- box-shadow

## 5. display和Flex：控制排例方式
1. display常见值
- .box1 {
- display: block; (块级：独占一行，宽高有效)
- }

- .box2 {
- display: inline; (行内：不换行，宽高通常无效)
- }

- .box3 {
- display: inline-block; (行内块：不换行，宽高有效)
- }

- .box4 {
- display: none; (隐藏，不占位置)
- }
2. Flex最常用
- 给父元素加
- .container {
- display: flex;
- gap: 16px;
- justify-content: center;
- align-items: center;
- }
- 含义
- display: flex：开启弹性布局
- gap：子元素间距
- justify-content：主轴对齐
- align-items：交叉轴对齐
- 默认主轴是水平方向，所以：
- justify-content: center; (水平居中)
- align-items: center;     (垂直居中)
3. 常见Flex属性
- .container {
- display: flex;
- flex-direction: row;      （水平排列，默认）
- flex-wrap: wrap;          （放不下就换行）
- justify-content: space-between;
- align-items: center;
- gap: 16px;
- }
- 常用对齐值
- justify-content: flex-start;
- justify-content: center;
- justify-content: space-between;
- justify-content: space-around;

## 6. 定位
1. position常见值
- .relative {
-  position: relative;
- }

- .absolute {
-  position: absolute;
-  top: 10px;
-  right: 10px;
- }

- .fixed {
-  position: fixed;
-  top: 0;
-  left: 0;
- }

- .sticky {
-  position: sticky;
-  top: 0;
- }
- relative：相对自己原来的位置偏移，不脱离文档流
- absolute：绝对定位，相对最近的定位祖先元素定位
- fixed：相对浏览器窗口固定
- sticky：滚动到某个位置后吸附
- 最常用组合：父元素 relative，子元素 absolute。
- 注：absolute 要配合 top、right、bottom、left 使用。
如果父元素没有定位，它会继续往上找定位祖先。

## 7. 媒体查询：做简单响应式
1. 先确保HTML有<meta name="viewport" content="width=device-width, initial-scale=1.0">
2. 然后写
- @media (max-width: 600px) {
- .container {
-  flex-direction: column;
- }

- .card {
-  width: 100%;
-  }
- }(屏幕宽度小于等于600px时，应用里面的样式）
3. 常见写法
- 桌面默认样式 
- .container {
- display: flex;
- gap: 16px;
- }
- 手机样式
- @media (max-width: 600px) {
- .container {
- flex-direction: column;
- padding: 12px;
-   }
- }