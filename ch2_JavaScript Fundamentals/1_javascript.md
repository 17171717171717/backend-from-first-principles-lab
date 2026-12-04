2. JavaScript Fundamentals


## [Introduction to Programming with JavaScript](https://github.com/xoraus/Backend-From-First-Principles/blob/main/02-JavaScript-Fundamentals/Introduction-to-Programming-with-JavaScript.md)
# JavaScript 程式設計入門

## 變數：儲存資料

變數是用來儲存資料值的容器。

### 宣告變數


```javascript
// var - 舊式寫法，函式作用域（現代程式碼應避免使用）
var name = "Alice";

// let - 現代寫法，區塊作用域，可以重新賦值
let age = 25;
age = 26; // ✅ 正常運作

// const - 現代寫法，區塊作用域，不能重新賦值
const PI = 3.14159;
PI = 3.14; // ❌ 錯誤：試圖對常數變數重新賦值
```

現在都用let, 跟C++一樣, var會被重複宣告蓋掉


### 變數命名規則

- 必須以英文字母、底線（`_`）或錢字號（`$`）開頭
- 可以包含字母、數字、底線與錢字號
- 不能使用保留字（如 `let`、`const`、`if`、`for` 等）
- 區分大小寫：`name` 和 `Name` 是不同的變數

```javascript
let userName;      // ✅ 駝峰式命名 camelCase（推薦）
let _private;      // ✅
let $element;      // ✅
let firstName1;    // ✅
let 1stPlace;      // ❌ 不能以數字開頭
let my-name;       // ❌ 不能使用連字號
```

### 命名慣例

變數與函式請使用**小駝峰命名法（camelCase）**：
```javascript
let firstName = "John";
let totalScore = 95;
let isActive = true;
```

---

## 資料型別

JavaScript 是 **動態型別（Dynamically typed）** 語言——你不需要手動宣告變數的型別，JavaScript 會自動判斷。

### 原始型別（Primitive Types）

#### 1. String（字串）

**單引號也是string**

```javascript
let firstName = "Alice";
let lastName = 'Smith';
let greeting = `Hello, ${firstName}!`; // 樣板字面值（Template literal）

console.log(greeting); // Hello, Alice!
```

#### 2. Number（數字）
包含整數與浮點數。

```javascript
let age = 25;               // 整數
let price = 19.99;          // 浮點數
let negative = -10;         // 負數
let infinity = 1 / 0;       // Infinity（無限大）
let notANumber = "abc" / 2; // NaN（Not a Number，非數字）
```

#### 3. Boolean（布林值）
邏輯值：`true` 或 `false`。

```javascript
let isLoggedIn = true;
let hasPermission = false;
```

#### 4. Undefined（未定義）
已宣告但尚未賦值的變數。

```javascript
let score;
console.log(score); // undefined
```

#### 5. Null（空值）
刻意表示「沒有值」或「空」。

```javascript
let user = null; // 「我刻意讓這裡保持為空」
```

#### 6. Symbol
獨一無二的識別符（進階用途，較少使用）。

```javascript
const id = Symbol("id");
```

#### 7. BigInt
整數後面直接加上小寫 n, 理論上可以表示任意大小的整數，沒有固定的數值上限，實際上限取決於 JVM 可用的記憶體（Heap） 與陣列長度限制

```javascript
const hugeNumber = 123456789012345678901234567890n;
```

### typeof 運算子

用來檢查某個值的資料型別：

```javascript
console.log(typeof "Hello");    // "string"
console.log(typeof 42);         // "number"
console.log(typeof true);       // "boolean"
console.log(typeof undefined);  // "undefined"
console.log(typeof null);       // "object"（JS 歷史遺留的 Bug）
console.log(typeof {});         // "object"
```

---

## 運算子（Operators）

### 算術運算子

```javascript
let a = 10;
let b = 3;

console.log(a + b);  // 13 - 加法
console.log(a - b);  // 7  - 減法
console.log(a * b);  // 30 - 乘法
console.log(a / b);  // 3.333... - 除法
console.log(a % b);  // 1  - 取餘數（Modulo）
console.log(a ** b); // 1000 - 次方（10^3）
```

### 指派運算子

```javascript
let x = 10;

x += 5;  // x = x + 5  → 15
x -= 3;  // x = x - 3  → 12
x *= 2;  // x = x * 2  → 24
x /= 4;  // x = x / 4  → 6
x %= 4;  // x = x % 4  → 2
```

### 比較運算子

```javascript
console.log(5 == "5");   // true  - 寬鬆相等（會自動轉型）
console.log(5 === "5");  // false - 嚴格相等（型別與值都必須相同）
console.log(5 != "5");   // false - 寬鬆不相等
console.log(5 !== "5");  // true  - 嚴格不相等
console.log(10 > 5);     // true  - 大於
console.log(10 < 5);     // false - 小於
console.log(5 >= 5);     // true  - 大於等於
console.log(5 <= 4);     // false - 小於等於
```

> **最佳實踐**：永遠使用 `===` 與 `!==` 來取代 `==` 與 `!=`，避免發生意料之外的自動轉型。

### 邏輯運算子

```javascript
let hasID = true;
let isAdult = true;

console.log(hasID && isAdult); // true - AND（兩者皆須為 true）
console.log(hasID || isAdult); // true - OR（至少一個為 true）
console.log(!hasID);           // false - NOT（反轉布林值）
```

### 字串串接

```javascript
let firstName = "John";
let lastName = "Doe";

// 使用 + 運算子
let fullName = firstName + " " + lastName;
console.log(fullName); // "John Doe"

// 使用樣板字面值（推薦）
let greeting = `Hello, ${firstName} ${lastName}!`;
console.log(greeting); // "Hello, John Doe!"
```

---

## 輸入與輸出

### 輸出

```javascript
console.log("一般輸出");
console.error("錯誤訊息");   // 在主控台顯示紅色文字
console.warn("警告訊息");    // 顯示黃色文字
console.table([{name: "Alice", age: 25}, {name: "Bob", age: 30}]);
```

### 輸入（在 Node.js 中）

```javascript
// 使用 readline 模組
const readline = require('readline');

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.question('你叫什麼名字？ ', (name) => {
  console.log(`你好，${name}！`);
  rl.close();
});
```

### 輸入（在瀏覽器中）

```javascript
let name = prompt("你叫什麼名字？");
console.log("你好，" + name);
```

---

## 型別轉換

### 明確轉換（Explicit Conversion）

```javascript
// 字串轉數字
let str = "42";
let num = Number(str);        // 42
let num2 = parseInt("42");    // 42
let num3 = parseFloat("3.14"); // 3.14

// 數字轉字串
let count = 100;
let strCount = String(count);     // "100"
let strCount2 = count.toString(); // "100"

// 轉布林值
console.log(Boolean(1));    // true
console.log(Boolean(0));    // false
console.log(Boolean(""));   // false
console.log(Boolean("hi")); // true
```

### 隱含轉換（Implicit Conversion / 自動轉型）

JavaScript 有時會自動轉換型別：

```javascript
console.log("5" + 3);    // "53"（數字被轉成字串）
console.log("5" - 3);    // 2（字串被轉成數字）
console.log("5" * "2");  // 10（兩個字串都被轉成數字）
console.log(true + 1);   // 2（true 變成 1）
console.log(false + 1);  // 1（false 變成 0）
```

> 使用時要特別小心隱含轉型——它很容易造成 Bug！

---

## 你的第一個完整程式

來寫一個計算長方形面積的程式：

```javascript
// 長方形面積計算機

// 步驟 1：定義長寬
let length = 10;
let width = 5;

// 步驟 2：計算面積
let area = length * width;

// 步驟 3：顯示結果
console.log(`長度：${length}`);
console.log(`寬度：${width}`);
console.log(`長方形面積：${area}`);
```

**輸出：**
```text
長度：10
寬度：5
長方形面積：50
```

---

## 常見錯誤與避免方式

| 常見錯誤 | 發生原因 | 解決方式 |
| :--- | :--- | :--- |
| `console.log(x)` 印出 `undefined` | 變數尚未宣告或未賦值 | 使用變數前務必先初始化 |
| `if (x = 5)` 而非 `if (x === 5)` | 誤把指派運算子 `=` 當成比較運算子 `===` | 比較時一律使用 `===` |
| `"5" + 3 = "53"` | 發生了非預期的字串串接 | 運算前先用 `Number()` 轉換型別 |
| 字串忘記加引號 | JavaScript 會誤以為那是一個變數 | 文字務必用引號包起來 |
| 大小寫拼錯 | `myVariable` $\neq$ `myvariable` | 保持命名大小寫一致 |

---

## 實作練習

### 練習 1：個人問候語
寫一個程式，將你的名字與年齡存進變數，然後印出：  
`Hello! My name is [name] and I am [age] years old.`

### 練習 2：交換兩個變數的值
在不直接重新指定數值的情況下，交換變數 `a` 與 `b` 的值。

```javascript
let a = 5;
let b = 10;
// 在這裡寫下你的程式碼
console.log(a); // 應印出 10
console.log(b); // 應印出 5
```

### 練習 3：溫度轉換器
使用公式 $F = (C \times 9/5) + 32$ 將攝氏轉換為華氏。

### 練習 4：簡易計算機
建立兩個數字變數與一個運算子變數（`+`, `-`, `*`, `/`），計算並顯示結果。

### 練習 5：BMI 計算機
計算 BMI 使用公式：$\text{BMI} = \frac{\text{weight}(\text{kg})}{\text{height}(\text{m})^2}$

---

## 重點整理

- **JavaScript** 是一種用途廣泛且對新手友善的程式語言
- **變數**使用 `let`（可變動）與 `const`（固定）宣告來儲存資料
- **原始資料型別**包含 string、number、boolean、undefined、null、symbol 與 bigint
- **運算子**可用於執行算術、指派、比較與邏輯運算
- 比較時永遠優先使用 `===` 而非 `==`
- 使用 `console.log()` 輸出資料，觀察程式碼的執行狀況

---

## 下一步

既然你已經掌握了基礎，接下來可以準備學習：
- 條件判斷式（if/else, switch）
- 迴圈（for, while）
- 函式（Functions）
- 陣列與物件（Arrays and Objects）

祝寫 Code 愉快！🚀