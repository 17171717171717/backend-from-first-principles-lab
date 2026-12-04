# JavaScript 綜合基礎概念

## 概述

除了變數、運算子、條件判斷、迴圈與函式之外，JavaScript 還有幾個每位開發者都應該及早掌握的基礎概念。本教學涵蓋樣板字面值（Template Literals）、型別轉換、`Math` 物件、`Date` 物件以及基礎錯誤處理等核心主題——這些都是你日常開發中每天都會用到的工具。

---

## 樣板字面值（Template Literals, ES6+）

樣板字面值使用反引號（`` ` ``），提供了一種更強大且易讀的字串處理方式。

### 基本字串插值

```javascript
const name = "Alice";
const age = 25;

// 舊式寫法（字串串接）
const oldGreeting = "Hello, " + name + ". You are " + age + " years old.";

// 樣板字面值
const newGreeting = `Hello, ${name}. You are ${age} years old.`;

console.log(newGreeting);
// "Hello, Alice. You are 25 years old."
```

### 運算式求值

```javascript
const a = 10;
const b = 20;

console.log(`總和為：${a + b}`);         // "總和為：30"
console.log(`a > b 嗎？${a > b}`);       // "a > b 嗎？false"
console.log(`兩倍：${a * 2}`);           // "兩倍：20"

// 在樣板中呼叫函式
function capitalize(str) {
  return str.charAt(0).toUpperCase() + str.slice(1);
}

console.log(`${capitalize("hello")} World!`); // "Hello World!"
```

### 多行字串

```javascript
// 舊式寫法（使用 \n 或字串串接）
const oldPoem = "Roses are red,\nViolets are blue.";

// 樣板字面值 — 直接自然換行
const newPoem = `
Roses are red,
Violets are blue,
JavaScript is awesome,
And so are you!
`;

console.log(newPoem);
```

### 標籤樣板字面值（Tagged Template Literals，進階）

```javascript
function highlight(strings, ...values) {
  return strings.reduce((result, str, i) => {
    const value = values[i] ? `**${values[i]}**` : "";
    return result + str + value;
  }, "");
}

const name = "Alice";
const score = 95;

console.log(highlight`Player ${name} scored ${score} points!`);
// "Player **Alice** scored **95** points!"
```

---

## 型別轉換與強制轉型（Type Conversion and Coercion）

JavaScript 是動態型別語言，這代表變數可以儲存任何型別的值，且型別可能會自動改變。

### 明確轉換（手動轉換）

#### 轉為字串（String）

```javascript
String(42);          // "42"
String(true);        // "true"
String(null);        // "null"
String(undefined);   // "undefined"

// 另一種寫法
(42).toString();     // "42"
```

#### 轉為數字（Number）

```javascript
Number("42");        // 42
Number("3.14");      // 3.14
Number("");          // 0
Number("hello");     // NaN
Number(true);        // 1
Number(false);       // 0
Number(null);        // 0
Number(undefined);   // NaN

// 其他寫法
parseInt("42px");    // 42（遇到非數字字元即停止）
parseInt("1010", 2); // 10（二進位轉十進位）
parseFloat("3.14");  // 3.14
+"42";               // 42（一元正號運算子）
```

#### 轉為布林值（Boolean）

```javascript
Boolean(1);          // true
Boolean(0);          // false
Boolean("hello");    // true
Boolean("");         // false
Boolean(null);       // false
Boolean(undefined);  // false
Boolean([]);         // true（空陣列為 truthy！）
Boolean({});         // true（空物件為 truthy！）

// 雙重驚嘆號（Double NOT）簡寫
!!"hello";           // true
!!0;                 // false
```

### 隱含強制轉型（自動轉型）

JavaScript 有時會自動轉換型別，這可能會導致出人意料的結果。

```javascript
// 字串 + 任何東西 = 字串
"5" + 3;             // "53"
"5" + true;          // "5true"

// 數字 - 字串 = 數字（若可轉換）
"5" - 3;             // 2
"10" * "2";          // 20
"10" / "2";          // 5

// 比較運算
"5" == 5;            // true（寬鬆相等，會進行強制轉型）
"5" === 5;           // false（嚴格相等，不進行強制轉型）

// 邏輯運算子
"hello" && 42;       // 42（回傳最後一個 truthy 值）
0 || "default";      // "default"（回傳第一個 truthy 值）
null ?? "fallback";  // "fallback"（空值合併運算子）
```

### Truthy 與 Falsy 值

**Falsy 值**（在布林語境下會被轉為 `false`）：
- `false`
- `0`、`-0`、`0n`
- `""`（空字串）
- `null`
- `undefined`
- `NaN`

**其他所有值皆為 Truthy**，包含：
- `"0"`（包含零的字串）
- `"false"`（包含文字的字串）
- `[]`（空陣列）
- `{}`（空物件）
- `-1`（負數）

---

## `Math` 物件

JavaScript 內建的數學常數與函式。

### 數學常數

```javascript
Math.PI;           // 3.141592653589793（圓周率）
Math.E;            // 2.718281828459045（歐拉數）
Math.LN2;          // 0.6931471805599453（2 的自然對數）
Math.LN10;         // 2.302585092994046（10 的自然對數）
Math.SQRT2;        // 1.4142135623730951（2 的平方根）
```

### 四捨五入與取整方法

```javascript
Math.round(3.7);   // 4（四捨五入至最接近的整數）
Math.round(3.2);   // 3

Math.ceil(3.1);    // 4（無條件進位）
Math.floor(3.9);   // 3（無條件捨去）

Math.trunc(3.9);   // 3（直接截斷小數部分）
Math.trunc(-3.9);  // -3
```

### 最小值與最大值

```javascript
Math.min(10, 5, 8, 3);  // 3
Math.max(10, 5, 8, 3);  // 10

// 搭配陣列使用（利用展開運算子）
const nums = [10, 5, 8, 3];
Math.min(...nums);      // 3
Math.max(...nums);      // 10
```

### 隨機數

```javascript
Math.random();          // 產生介於 0（包含）到 1（不包含）之間的隨機小數

// 產生介於 min 與 max 之間的隨機整數（皆包含）
function getRandomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

console.log(getRandomInt(1, 6));   // 擲骰子：1 到 6
console.log(getRandomInt(0, 100)); // 隨機百分比
```

### 其他實用方法

```javascript
Math.abs(-5);        // 5（絕對值）
Math.pow(2, 3);      // 8（2 的 3 次方）
Math.sqrt(16);       // 4（平方根）
Math.cbrt(27);       // 3（立方根）

// 三角函數
Math.sin(Math.PI / 2);   // 1
Math.cos(0);             // 1
Math.tan(Math.PI / 4);   // ~1

// 對數
Math.log(Math.E);        // 1（自然對數）
Math.log10(100);         // 2（以 10 為底的對數）
Math.log2(8);            // 3（以 2 為底的對數）

// 正負號判斷
Math.sign(-5);           // -1
Math.sign(5);            // 1
Math.sign(0);            // 0
```

---

## `Date` 物件

在 JavaScript 中處理日期與時間。

### 建立日期

```javascript
// 目前的日期與時間
const now = new Date();

// 從字串建立
const birthday = new Date("1998-05-15");
const alsoBirthday = new Date("May 15, 1998");

// 從時間組成建立 (year, monthIndex, day, hour, minute, second)
// 注意：月份是從 0 開始計算！1 月 = 0，12 月 = 11
const specific = new Date(2024, 0, 1, 12, 0, 0);
// 2024 年 1 月 1 日 12:00:00

// 從時間戳記建立（自 1970 年 1 月 1 日起算的毫秒數）
const fromTimestamp = new Date(1704067200000);
```

### 取得日期組成

```javascript
const date = new Date("2024-03-15T10:30:00");

date.getFullYear();     // 2024
date.getMonth();        // 2（3 月 — 從 0 開始計算！）
date.getDate();         // 15（當月第幾天）
date.getDay();          // 5（星期五 — 0 代表星期日）
date.getHours();        // 10
date.getMinutes();      // 30
date.getSeconds();      // 0
date.getMilliseconds(); // 0

// UTC 標準時間版本
date.getUTCFullYear();
date.getUTCMonth();
// ... 以此類推
```

### 設定日期組成

```javascript
const date = new Date();

date.setFullYear(2025);
date.setMonth(11);          // 12 月
date.setDate(25);           // 聖誕節
date.setHours(0, 0, 0, 0);  // 午夜 00:00:00
```

### 實用日期操作

```javascript
const now = new Date();
const future = new Date("2025-12-31");

// 計算毫秒差
const diff = future - now;

// 換算成天數
const daysLeft = Math.ceil(diff / (1000 * 60 * 60 * 24));
console.log(`還剩下 ${daysLeft} 天！`);

// 格式化日期
function formatDate(date) {
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, "0");
  const day = String(date.getDate()).padStart(2, "0");
  return `${year}-${month}-${day}`;
}

console.log(formatDate(new Date())); // "2024-03-15"
```

### Date.now() — 取得目前時間戳記

```javascript
const timestamp = Date.now(); // 自 Unix 紀元以來的毫秒數

// 測量程式碼執行時間
const start = Date.now();
// ... 執行某些操作
const end = Date.now();
console.log(`耗時 ${end - start}ms`);
```

---

## 使用 `try...catch` 進行錯誤處理

### 基本語法

```javascript
try {
  // 可能會拋出錯誤的程式碼
  const result = riskyOperation();
  console.log(result);
} catch (error) {
  // 處理錯誤
  console.log("發生錯誤：", error.message);
}
```

### 實務範例

```javascript
function parseJSON(jsonString) {
  try {
    const data = JSON.parse(jsonString);
    return data;
  } catch (error) {
    console.error("無效的 JSON 格式：", error.message);
    return null;
  }
}

console.log(parseJSON('{"name":"Alice"}')); // { name: "Alice" }
console.log(parseJSON("not json"));           // null（程式不會崩潰！）
```

### `finally` 區塊

無論是否發生錯誤，`finally` 區塊中的程式碼一定會執行：

```javascript
try {
  console.log("嘗試執行...");
  throw new Error("哎呀，出錯了！");
} catch (error) {
  console.log("捕捉到錯誤：", error.message);
} finally {
  console.log("清理作業的程式碼永遠都會執行");
}

// 輸出：
// 嘗試執行...
// 捕捉到錯誤：哎呀，出錯了！
// 清理作業的程式碼永遠都會執行
```

### 拋出自訂錯誤

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("除數不能為零！");
  }
  if (typeof a !== "number" || typeof b !== "number") {
    throw new TypeError("兩個參數都必須是數字");
  }
  return a / b;
}

try {
  console.log(divide(10, 0));
} catch (error) {
  console.log(error.name);    // "Error"
  console.log(error.message); // "除數不能為零！"
}
```

---

## `typeof` 運算子

```javascript
typeof "hello";      // "string"
typeof 42;           // "number"
typeof true;         // "boolean"
typeof undefined;    // "undefined"
typeof Symbol();     // "symbol"
typeof 123n;         // "bigint"
typeof {};           // "object"
typeof [];           // "object"（陣列在 JS 中也是物件！）
typeof null;         // "object"（歷史遺留 Bug）
typeof function(){}; // "function"
```

### 檢查是否為陣列

```javascript
const arr = [1, 2, 3];

console.log(typeof arr);           // "object" — 無法區分！
console.log(Array.isArray(arr));   // true — 正確做法
console.log(Array.isArray("abc")); // false
```

### 檢查是否為 `null`

```javascript
const value = null;

console.log(typeof value);         // "object" — 歷史 Bug！
console.log(value === null);       // true — 正確做法
```

---

## `JSON` 物件

JSON（JavaScript Object Notation）是一種用於資料交換的輕量級資料格式。

### `JSON.stringify()` — 物件轉字串

```javascript
const user = {
  name: "Alice",
  age: 25,
  hobbies: ["reading", "coding"]
};

const jsonString = JSON.stringify(user);
console.log(jsonString);
// '{"name":"Alice","age":25,"hobbies":["reading","coding"]}'

// 美化排版輸出（縮排 2 個空白）
const pretty = JSON.stringify(user, null, 2);
console.log(pretty);
// {
//   "name": "Alice",
//   "age": 25,
//   "hobbies": [
//     "reading",
//     "coding"
//   ]
// }
```

### `JSON.parse()` — 字串轉物件

```javascript
const jsonString = '{"name":"Bob","score":100}';
const data = JSON.parse(jsonString);

console.log(data.name);  // "Bob"
console.log(data.score); // 100
```

---

## `setTimeout` 與 `setInterval`

### `setTimeout` — 延遲後執行一次

```javascript
console.log("Start");

setTimeout(() => {
  console.log("這行會在 2 秒後執行");
}, 2000);

console.log("End");

// 輸出順序：
// Start
// End
// 這行會在 2 秒後執行（2 秒後）
```

### `clearTimeout` — 取消排程的執行

```javascript
const timeoutId = setTimeout(() => {
  console.log("這行不會被執行");
}, 5000);

clearTimeout(timeoutId);
```

### `setInterval` — 週期性重複執行

```javascript
let count = 0;

const intervalId = setInterval(() => {
  count++;
  console.log(`Tick ${count}`);

  if (count >= 5) {
    clearInterval(intervalId);
    console.log("已停止！");
  }
}, 1000);
```

---

## 實作練習

### 練習 1：隨機密碼產生器

產生一組包含英文字母、數字與符號的隨機密碼。

```javascript
function generatePassword(length) {
  // 回傳指定長度的隨機密碼字串
}

console.log(generatePassword(12));
```

### 練習 2：距離下次生日還有幾天

計算距離下一次生日還剩下多少天。

```javascript
function daysUntilBirthday(birthDate) {
  // 回傳剩餘天數
}

console.log(daysUntilBirthday("1998-05-15"));
```

### 練習 3：安全除法函式

使用 `try...catch` 撰寫一個能安全進行兩數相除的函式。

```javascript
function safeDivide(a, b) {
  // 回傳計算結果或錯誤訊息
}

console.log(safeDivide(10, 2));   // 5
console.log(safeDivide(10, 0));   // "Error: Cannot divide by zero"
console.log(safeDivide("10", 2)); // "Error: Invalid input"
```

### 練習 4：數字千分位格式化

將數字加上千分位逗號進行格式化。

```javascript
function formatNumber(num) {
  // 回傳 "1,234,567"
}

console.log(formatNumber(1234567)); // "1,234,567"
```

### 練習 5：深拷貝（使用 JSON 方法）

使用 JSON 方法建立物件的深層複本（Deep Copy）。

```javascript
function deepClone(obj) {
  // 回傳深拷貝後的新物件
}

const original = { a: 1, b: { c: 2 } };
const copy = deepClone(original);
copy.b.c = 999;
console.log(original.b.c); // 應該維持為 2
```

---

## 重點整理

- **樣板字面值**使用反引號（`` ` ``），支援變數插值與多行字串
- **強制轉型**會自動發生；請使用 `===` 來避免非預期的型別轉換
- **Truthy/Falsy** 值決定了資料在布林語境下的真假判斷
- **`Math`** 提供各種數學常數與計算函式
- **`Date`** 負責處理日期與時間（注意：月份是從 0 開始計算！）
- **`try...catch`** 透過優雅地捕捉錯誤來防止程式崩潰
- **`typeof`** 用於檢查資料型別，但需留意 `null` 會回傳 `"object"`
- **`JSON.stringify/parse`** 用於在物件與 JSON 字串之間進行轉換
- **`setTimeout/setInterval`** 用於排程延遲執行或週期性重複執行

---

## 下一步

這些基礎工具非常適合搭配以下主題進一步學習：
- **物件（Objects）** — 更深入的資料結構
- **陣列（Arrays）** — 集合與常用操作方法
- **問題解決（Problem Solving）** — 將這些工具應用於實際開發挑戰中

祝寫 Code 愉快！🚀