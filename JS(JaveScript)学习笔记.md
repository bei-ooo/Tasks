# JS(JaveScript)学习
## 1. 基础语法
1. 变量
- let age = 18;      （会变的用 let）
- const name = "Tom"; （不会变的用 const）
2. 数据类型
- "文字"        （ string 字符串）
- 123          （number 数字）
- true / false  （boolean 布尔）
- null         （空）
- undefined    （未定义）
- { name: "Tom" } （object 对象）
- [1, 2, 3]    （数组也是 object）
3. 运算符
+ - * / %      ( 加减乘除取余)
===  !==       (等于、不等于)
>  <  >=  <=    (比较)
&&  ||  !      (与、或、非)
4. 条件
- if (age >= 18) {
-  console.log("成年");
- } else {
-  console.log("未成年");
- }
5. 循环（常用)
- for (let i = 0; i < 3; i++) {
-  console.log(i); // 0 1 2
- }

- const arr = ["a", "b", "c"];
- for (const item of arr) {
-  console.log(item);
- }
6. 模板字符串
- const name = "Tom";
- console.log(`你好，${name}`); //你好，Tom(用反引号  ` ，${} 里放变量。)

## 2. 函数
1. 普通函数
- function add(a, b) {
-  return a + b;
- }
- add(1, 2); // 3
2. 箭头函数
- const add = (a, b) => a + b;
- const sayHi = () => console.log("hi");
3. 参数和返回值
- function greet(name = "游客") {
- return `你好，${name}`;
- }
- 没写return的函数返回undefined
4.作用域
- let a = 1;
- function test() {
-  let b = 2;
-  console.log(a); // 能访问外面
- }
- console.log(b); // 报错，外面访问不到里面
- 函数内部能访问外部变量，外部不能访问函数内部变量

## 3. 数组和对象
1. 数组常用方法
- const arr = [1, 2, 3];
- arr.push(4);       // 末尾添加 → [1,2,3,4]
- arr.pop();         // 删除末尾 → [1,2,3]
- arr.length;        // 长度 → 3
- arr.includes(2);   // 是否包含 → true
2. 四个必回方法
- const nums = [1, 2, 3, 4];
- nums.forEach(n => console.log(n));       // 遍历，无返回值
- nums.map(n => n * 2);                    // 每个变成新值 → [2,4,6,8]
- nums.filter(n => n % 2 === 0);           // 筛选 → [2,4]
- nums.find(n => n > 2);                   // 找第一个满足的 → 3
- 总结：map改数据，filter筛数据，find找一个，forEach只遍历
3. 对象
- const user = {
- name: "Tom",
- age: 18
- };
- console.log(user.name);      // 读
- user.age = 20;               // 改
- user.city = "北京";          // 加
- delete user.city;            // 删
4. 解构
- const user = { name: "Tom", age: 18 };
- const { name, age } = user;
- const arr = [1, 2];
- const [a, b] = arr;
5. 展开运算符
- const arr1 = [1, 2];
- const arr2 = [...arr1, 3]; // [1,2,3]
- const user = { name: "Tom" };
- const newUser = { ...user, age: 18 }; // 复制并加属性

## 4. DOM操作
1. 元素 
- const title = document.querySelector("h1");        // 第一个
- const items = document.querySelectorAll(".item");  // 所有
2. 改内容
- title.textContent = "新标题";   // 只放文字，推荐
- title.innerHTML = "<b>加粗</b>"; // 能解析 HTML，小心使用
3. 改样式
- title.style.color = "red";
- title.classList.add("active");     // 加类
- title.classList.remove("active");  // 删类
- title.classList.toggle("active");  // 有就删，没有就加
4. 创建和插入元素
- const li = document.createElement("li");
- li.textContent = "新项目";
- list.appendChild(li);
5. 删除元素
- li.remove();
6. 读输入框
- const value = input.value;

## 5. 事件
1. 绑定事件
- const btn = document.querySelector("button");
- btn.addEventListener("click", () => {
-  console.log("点击了");
- });
2. 常用事件
- "click"   // 点击
- "input"   // 输入时
- "submit"  // 表单提交
- "change"  // 值改变
- "keydown" // 按键
3. 事件对象
- btn.addEventListener("click", (event) => {
-   console.log(event.target); // 触发事件的元素
- });
4. 表单提交
- form.addEventListener("submit", (e) => {
-  e.preventDefault(); // 阻止刷新
-  console.log(input.value);
- });
- 表单提交一定要preventDefault（）。
5. 简单事件委托
- list.addEventListener("click", (e) => {
- if (e.target.tagName === "LI") {
-  e.target.remove();
-  }
- });(给父元素绑一次，处理所有子元素，适合动态列表）

## 6. 异步基础
1. 定时器
- setTimeout(() => {
-  console.log("1 秒后执行");
- }, 1000);
- const timer = setInterval(() => {
-  console.log("每秒执行");
- }, 1000);
- clearInterval(timer); // 停止
2. Promise简单理解
- fetch("https://api.example.com/data")
- .then(res => res.json())
- .then(data => console.log(data))
-  .catch(err => console.error(err));
3. async/await
- async function getData() {
-  try {
-   const res = await fetch("https://api.example.com/data");
-    const data = await res.json();
-    console.log(data);
-  } catch (err) {
-    console.error("请求失败", err);
-  }
- }
- await等结果，写在async函数里，用try/catch接错误
4. 简单渲染流程
- async function loadUsers() {
-  const res = await fetch("https://jsonplaceholder.typicode.com/users");
-  const users = await res.json();
- const list = document.querySelector("#list");
-  list.innerHTML = users
-   .map(u => `<li>${u.name}</li>`)
-    .join("");
- }

## 7. ES6常用
1. let / const
- const name = "Tom";
2. 箭头函数
- const add = (a, b) => a + b;
3. 模板字符串
- console.log(`你好 ${name}`);
4. 解构
- const { age } = user;
- const [first] = arr;
5. 展开
- const newArr = [...arr, 4];
- const newObj = { ...obj, age: 18 };
6. 模块
- import { add } from "./math.js";
- export function add(a, b) { return a + b; }