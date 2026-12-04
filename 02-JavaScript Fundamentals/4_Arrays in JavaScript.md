# JavaScript 中的陣列（Arrays）

## 建立陣列

### 陣列字面值（Array Literal，推薦使用）

```javascript
const fruits = ["apple", "banana", "cherry"];
const mixed = [1, "hello", true, null, { name: "Alice" }];
const empty = [];
```

### 陣列建構式（Array Constructor）

```javascript
const numbers = new Array(1, 2, 3, 4, 5);
const tenEmptySlots = new Array(10); // [empty × 10]（建立 10 個空槽位）
```

> **優先使用字面值語法** — 它更簡短、清晰，且能避免傳入單一引數給建構式時產生的混淆行為。

---

## 陣列基礎操作

### 存取元素

陣列是**零索引（Zero-indexed）**的：第一個元素位於索引 `0`。

```javascript
const colors = ["red", "green", "blue"];

console.log(colors[0]); // "red"
console.log(colors[1]); // "green"
console.log(colors[2]); // "blue"
console.log(colors[3]); // undefined（索引不存在）
```

### 修改元素

```javascript
const scores = [80, 90, 70];
scores[1] = 95; // 修改第二個元素

console.log(scores); // [80, 95, 70]
```

### 陣列長度

```javascript
const items = ["a", "b", "c"];
console.log(items.length); // 3

// 存取最後一個元素
console.log(items[items.length - 1]); // "c"
```

---

## 新增與移除元素

### `push()` — 從尾端新增

```javascript
const arr = [1, 2];
arr.push(3);
console.log(arr); // [1, 2, 3]

arr.push(4, 5);
console.log(arr); // [1, 2, 3, 4, 5]
```

### `pop()` — 從尾端移除

```javascript
const arr = [1, 2, 3];
const last = arr.pop();

console.log(last);  // 3
console.log(arr);   // [1, 2]
```

### `unshift()` — 從開頭新增

```javascript
const arr = [2, 3];
arr.unshift(1);
console.log(arr); // [1, 2, 3]

arr.unshift(-1, 0);
console.log(arr); // [-1, 0, 1, 2, 3]
```

### `shift()` — 從開頭移除

```javascript
const arr = [1, 2, 3];
const first = arr.shift();

console.log(first); // 1
console.log(arr);   // [2, 3]
```

### 總結：堆疊（Stack）vs 佇列（Queue）操作

| 操作 | 方法 | 位置 | 回傳值 |
| :--- | :--- | :--- | :--- |
| 新增 | `push()` | 尾端 | 新的陣列長度 |
| 移除 | `pop()` | 尾端 | 被移除的元素 |
| 新增 | `unshift()` | 開頭 | 新的陣列長度 |
| 移除 | `shift()` | 開頭 | 被移除的元素 |

---

## 尋找元素

### `indexOf()` — 尋找索引位置

```javascript
const fruits = ["apple", "banana", "cherry", "banana"];

console.log(fruits.indexOf("banana"));      // 1
console.log(fruits.indexOf("grape"));       // -1（找不到）
console.log(fruits.indexOf("banana", 2));   // 3（從索引 2 開始往後找）
```

### `lastIndexOf()` — 從後方尋找最後出現的索引

```javascript
console.log(fruits.lastIndexOf("banana")); // 3
```

### `includes()` — 檢查元素是否存在

```javascript
console.log(fruits.includes("cherry")); // true
console.log(fruits.includes("mango"));  // false
```

### `find()` — 尋找第一個符合條件的元素

```javascript
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
  { id: 3, name: "Charlie" }
];

const user = users.find(u => u.id === 2);
console.log(user); // { id: 2, name: "Bob" }
```

### `findIndex()` — 尋找第一個符合條件的索引

```javascript
const index = users.findIndex(u => u.name === "Charlie");
console.log(index); // 2
```

---

## 轉換陣列

### `map()` — 轉換每一個元素

對陣列中的每個元素套用函式，並回傳一個**全新陣列**。

```javascript
const numbers = [1, 2, 3, 4];
const doubled = numbers.map(n => n * 2);

console.log(doubled); // [2, 4, 6, 8]
console.log(numbers); // [1, 2, 3, 4] — 原陣列未被修改！
```

### `filter()` — 保留符合條件的元素

回傳一個只包含通過測試條件元素的新陣列。

```javascript
const numbers = [1, 2, 3, 4, 5, 6];
const evens = numbers.filter(n => n % 2 === 0);

console.log(evens); // [2, 4, 6]
```

### `reduce()` — 歸納成單一值
就是std::accumulate(numbers.begin(), numbers.end(), 0) 完全一致

```javascript
numbers.reduce((acc, curr) => acc + curr, 0);
//              │    │        │          └─ 初始值 (Initial Value)，對應 std::accumulate 的第 3 個參數
//              │    │        └─ 回呼函式本體：把這輪算完的值回傳，成為下一輪的 acc
//              │    └─ curr (Current Value)：目前走訪到的陣列元素
//              └─ acc (Accumulator)：累加器，用來存放上一輪回傳的結果
```
```javascript
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((acc, curr) => acc + curr, 0);

console.log(sum); // 15

// 運作過程：
// acc=0, curr=1 → acc=1
// acc=1, curr=2 → acc=3
// acc=3, curr=3 → acc=6
// acc=6, curr=4 → acc=10
// acc=10, curr=5 → acc=15
```

### `reduce()` 的進階應用

```javascript
// 尋找最大值
const nums = [3, 1, 4, 1, 5, 9];
const max = nums.reduce((max, n) => n > max ? n : max, nums[0]);
console.log(max); // 9

// 計算出現次數
const words = ["apple", "banana", "apple", "cherry", "banana", "apple"];
const count = words.reduce((acc, word) => {
  acc[word] = (acc[word] || 0) + 1;
  return acc;
}, {});// ◄── 1. 初始值為空物件 {}

console.log(count); // { apple: 3, banana: 2, cherry: 1 }
```

---

## 遍歷陣列（Iterating Over Arrays）

### `for` 迴圈

```javascript
const arr = ["a", "b", "c"];
for (let i = 0; i < arr.length; i++) {
  console.log(`${i}: ${arr[i]}`);
}
```

### `for...of` 迴圈

```javascript
for (const item of arr) {
  console.log(item);
}
```

### `forEach()` 方法

```javascript
arr.forEach((item, index) => {
  console.log(`${index}: ${item}`);
});
```

> **注意**：`forEach` 無法使用 `break` 中途跳出迴圈。如果需要提早結束遍歷，請改用 `for...of` 或傳統的 `for` 迴圈。

---

## 切片（Slice）與拼接（Splice）

### `slice()` — 複製部分區段

回傳一個新陣列，**不會**修改原始陣列。

```javascript
const arr = ["a", "b", "c", "d", "e"];

console.log(arr.slice(1, 4));  // ["b", "c", "d"]（索引 1 到 3）
console.log(arr.slice(2));     // ["c", "d", "e"]（從索引 2 到結尾）
console.log(arr.slice(-2));    // ["d", "e"]（最後 2 個元素）
console.log(arr);              // ["a", "b", "c", "d", "e"] — 原陣列不變！
```

### `splice()` — 原地修改（Modify in Place）

直接在原陣列中新增、移除或替換元素。

```javascript
const arr = ["a", "b", "c", "d"];

// 從索引 1 開始移除 2 個元素
const removed = arr.splice(1, 2);
console.log(removed); // ["b", "c"]
console.log(arr);     // ["a", "d"]

// 插入元素（移除 0 個，插入 "x", "y"）
arr.splice(1, 0, "x", "y");
console.log(arr); // ["a", "x", "y", "d"]

// 替換元素（從索引 1 移除 2 個，並插入 "z"）
arr.splice(1, 2, "z");
console.log(arr); // ["a", "z", "d"]
```

---

## 排序與反轉

### `sort()` — 排序元素

⚠️ **警告**：`sort()` 預設會將元素轉成**字串**來進行字典序排序！

```javascript
const nums = [10, 2, 30, 1];
nums.sort();
console.log(nums); // [1, 10, 2, 30] — 不是數字大小順序！

// ✅ 正確做法：提供比較函式（compare function）
nums.sort((a, b) => a - b);
console.log(nums); // [1, 2, 10, 30]

// 降冪排列（由大到小）
nums.sort((a, b) => b - a);
console.log(nums); // [30, 10, 2, 1]
```

### 字串排序

```javascript
const words = ["banana", "Apple", "cherry"];
words.sort((a, b) => a.localeCompare(b));
console.log(words); // ["Apple", "banana", "cherry"]
```

### `reverse()` — 反轉順序

```javascript
const arr = [1, 2, 3];
arr.reverse();
console.log(arr); // [3, 2, 1]
```

---

## 合併與分割字串

### `join()` — 陣列轉字串

```javascript
const words = ["Hello", "world"];
console.log(words.join(" "));  // "Hello world"
console.log(words.join(", ")); // "Hello, world"
console.log(words.join(""));    // "Helloworld"
```

### `split()` — 字串轉陣列

```javascript
const sentence = "The quick brown fox";
const words = sentence.split(" ");
console.log(words); // ["The", "quick", "brown", "fox"]

const chars = "hello".split("");
console.log(chars); // ["h", "e", "l", "l", "o"]
```

---

## 其他實用方法

### `concat()` — 合併陣列

```javascript
const arr1 = [1, 2];
const arr2 = [3, 4];
const combined = arr1.concat(arr2);

console.log(combined); // [1, 2, 3, 4]
console.log(arr1);     // [1, 2] — 原陣列不變！
```

### `flat()` — 攤平巢狀陣列

```javascript
const nested = [1, [2, 3], [4, [5, 6]]];
console.log(nested.flat());     // [1, 2, 3, 4, [5, 6]]
console.log(nested.flat(2));    // [1, 2, 3, 4, 5, 6]
```

### `fill()` — 填滿指定值

```javascript
const arr = new Array(5).fill(0);
console.log(arr); // [0, 0, 0, 0, 0]

arr.fill("x", 1, 3);
console.log(arr); // [0, "x", "x", 0, 0]
```

### `every()` — 是否全部符合條件？

```javascript
const nums = [2, 4, 6, 8];
console.log(nums.every(n => n % 2 === 0)); // true
```

### `some()` — 是否至少有一個符合條件？

```javascript
const nums = [1, 3, 5, 8];
console.log(nums.some(n => n % 2 === 0)); // true
```

---

## 多維陣列（Multidimensional Arrays）

包含其他陣列的陣列（二維矩陣）：

```javascript
const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

console.log(matrix[0][0]); // 1
console.log(matrix[1][2]); // 6
console.log(matrix[2][1]); // 8

// 遍歷二維陣列
for (let i = 0; i < matrix.length; i++) {
  for (let j = 0; j < matrix[i].length; j++) {
    console.log(matrix[i][j]);
  }
}
```

---

## 陣列解構（Array Destructuring）

快速將陣列中的值提取到變數中：

```javascript
const [first, second, third] = ["apple", "banana", "cherry"];
console.log(first);  // "apple"
console.log(second); // "banana"

// 跳過特定元素
const [a, , c] = [1, 2, 3];
console.log(c); // 3

// 其餘模式（Rest pattern）
const [head, ...tail] = [1, 2, 3, 4];
console.log(head); // 1
console.log(tail); // [2, 3, 4]

// 交換變數值
let x = 5, y = 10;
[x, y] = [y, x];
console.log(x, y); // 10, 5
```

---

## 展開運算子（Spread Operator）與陣列

```javascript
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

// 複製陣列（淺拷貝）
const copy = [...arr1];

// 合併陣列
const combined = [...arr1, ...arr2];

// 在前後新增元素
const extended = [0, ...arr1, 4];

console.log(extended); // [0, 1, 2, 3, 4]
```

---

## 常見錯誤

### 錯誤 1：誤解 `const` 的作用

```javascript
// ✅ const 防止的是「變數被重新賦值」，而不是阻止陣列內容被修改
const arr = [1, 2, 3];
arr.push(4);        // ✅ 正常運作！
arr[0] = 10;        // ✅ 正常運作！
// arr = [5, 6];    // ❌ 錯誤！Assignment to constant variable
```

### 錯誤 2：混淆參考（Reference）與複製（Copy）

```javascript
const original = [1, 2, 3];
const reference = original; // 指向記憶體中的同一個陣列！
const copy = [...original]; // 建立一個全新的陣列

reference.push(4);
console.log(original); // [1, 2, 3, 4] — 連帶被修改了！
console.log(copy);     // [1, 2, 3] — 保持不變
```

### 錯誤 3：在遍歷陣列的同時修改陣列長度

```javascript
const nums = [1, 2, 3, 4, 5];

// ❌ 會導致索引錯位、跳過元素，引發 Bug
for (let i = 0; i < nums.length; i++) {
  if (nums[i] % 2 === 0) {
    nums.splice(i, 1);
  }
}

// ✅ 使用 filter 建立新陣列更安全
const filtered = nums.filter(n => n % 2 !== 0);
```

### 錯誤 4：忽略 `sort()` 的預設字串排序行為

```javascript
const nums = [10, 2, 5];
nums.sort();
console.log(nums); // [10, 2, 5] — 變成字串字典序排序了！

// ✅ 排序數字時務必提供比較函式
nums.sort((a, b) => a - b);
```

---

## 實作練習

### 練習 1：反轉陣列

撰寫一個函式，在**不使用** `.reverse()` 的情況下反轉陣列。

```javascript
function reverseArray(arr) {
  // 回傳一個反轉後的新陣列
}

console.log(reverseArray([1, 2, 3, 4])); // [4, 3, 2, 1]
```

### 練習 2：移除重複值

撰寫一個函式，移除陣列中的重複元素。

```javascript
function removeDuplicates(arr) {
  // 回傳只包含唯一值的新陣列
}

console.log(removeDuplicates([1, 2, 2, 3, 3, 3])); // [1, 2, 3]
```

### 練習 3：攤平陣列

撰寫一個函式，將巢狀陣列攤平一層深度。

```javascript
function flatten(arr) {
  // 攤平一層深度
}

console.log(flatten([1, [2, 3], [4, [5]]])); // [1, 2, 3, 4, [5]]
```

### 練習 4：分割區塊（Chunk Array）

將陣列分割成指定大小的數個子陣列區塊。

```javascript
function chunk(arr, size) {
  // 回傳包含多個區塊的二維陣列
}

console.log(chunk([1, 2, 3, 4, 5, 6], 2)); // [[1, 2], [3, 4], [5, 6]]
```

### 練習 5：陣列向右旋轉（Array Rotation）

將陣列元素向右旋轉 $k$ 個位置。

```javascript
function rotateRight(arr, k) {
  // 向右旋轉 k 個位置
}

console.log(rotateRight([1, 2, 3, 4, 5], 2)); // [4, 5, 1, 2, 3]
```

---

## 重點整理

* 陣列用來儲存有序的值集合
* 使用**零索引（zero-based）**存取元素：`arr[0]`
* `push()` / `pop()` 操作陣列尾端；`unshift()` / `shift()` 操作陣列開頭
* `map()`、`filter()`、`reduce()` 是最強大的陣列資料轉換方法
* `find()`、`findIndex()`、`includes()` 用於搜尋與定位元素
* `slice()` 負責複製區段；`splice()` 負責原地增刪替換
* 排序數字時，`sort()` 必須傳入比較函式 `(a, b) => a - b`
* 使用**展開運算子** `...` 來複製與合併陣列
* 務必小心**參考傳遞（Reference）**——在 JavaScript 中，陣列本質上就是物件！

---

## 下一步

既然你已經掌握了陣列，接下來可以繼續探索：
* **物件（Objects）** — 鍵值對（Key-value）資料結構
* **高階函式（Higher-Order Functions）** — 進階陣列操作方法
* **問題解決（Problem Solving）** — 將陣列應用於實際演算法問題

祝寫 Code 愉快！🚀