# JavaScript 中的一元運算子（Unary Operators）

## 概述

一元運算子（Unary operators）是指只需要**一個運算元（Operand）**（單一值或變數）就能運作的運算子。相較於 `+`、`-`、`*`、`/` 這類需要兩個值的二元運算子（例如 `5 + 3`），一元運算子只需要一個值（例如 `-5`、`++x`）。理解一元運算子對於寫出簡潔且高效的 JavaScript 程式碼至關重要。

---

## 一元運算子總覽表

| 運算子 | 名稱 | 說明 |
| :--- | :--- | :--- |
| `+` | 一元正號（Unary Plus） | 將運算元轉換為數字 |
| `-` | 一元負號（Unary Minus） | 將運算元轉換為數字並取負值 |
| `++` | 遞增（Increment） | 將數值加 1 |
| `--` | 遞減（Decrement） | 將數值減 1 |
| `!` | 邏輯非（Logical NOT） | 反轉布林值 |
| `~` | 位元非（Bitwise NOT） | 反轉所有二進位位元 |
| `typeof` | 型別檢查（Typeof） | 回傳資料型別字串 |
| `void` | 空值（Void） | 執行運算式並永遠回傳 `undefined` |
| `delete` | 刪除（Delete） | 從物件中移除指定屬性 |

---

## 1. 一元正號（`+`）

將運算元轉換成數字型別，是快速強制轉型為數字的常用技巧。

```javascript
console.log(+"5");       // 5（字串 → 數字）
console.log(+true);      // 1（布林值 → 數字）
console.log(+false);     // 0（布林值 → 數字）
console.log(+null);      // 0（null → 數字）
console.log(+"");        // 0（空字串 → 數字）
console.log(+"hello");   // NaN（非數字字串）
console.log(+undefined); // NaN

// 實務應用：將字串陣列轉換為數字陣列
let strNumbers = ["1", "2", "3"];
let numbers = strNumbers.map(Number); // [1, 2, 3]
// 或等價寫法：
let numbers2 = strNumbers.map(n => +n); // [1, 2, 3]
```

### 一元正號 vs `Number()`

```javascript
console.log(+"  42  ");       // 42（自動去除前後空白）
console.log(Number("  42  ")); // 42

console.log(+"");             // 0
console.log(Number(""));      // 0

console.log(+null);           // 0
console.log(Number(null));    // 0
```

---

## 2. 一元負號（`-`）

將數字取負值。如果運算元不是數字，它會先將其轉換成數字，再取負值。

```javascript
console.log(-5);         // -5
console.log(-(-5));      // 5（雙重負號，負負得正）
console.log(-"10");      // -10（字串 → 數字，接著取負值）
console.log(-true);      // -1
console.log(-false);     // -0
console.log(-"hello");   // NaN
```

### 實務範例

```javascript
let temperature = 25;
console.log(-temperature); // -25

// 正負數互換
let balance = -100;
console.log(-balance); // 100
```

---

## 3. 遞增運算子（`++`）

將變數的值加 1。這個運算子可以放在變數前面或後面，行為不同：

### 前置遞增（Pre-Increment，`++x`）
- **先**將數值加 1，**再**回傳更新後的新值

```javascript
let x = 5;
console.log(++x); // 6（x 先變成 6，再印出）
console.log(x);   // 6
```

### 後置遞增（Post-Increment，`x++`）
- **先**回傳**目前的舊值**，**再**將數值加 1

```javascript
let y = 5;
console.log(y++); // 5（先印出舊值 5）
console.log(y);   // 6（接著 y 才變成 6）
```

### 視覺化對照

```javascript
let a = 10;
let b = 10;

let result1 = ++a; // a 變成 11，result1 = 11
let result2 = b++; // result2 = 10，b 變成 11

console.log(a, result1); // 11, 11
console.log(b, result2); // 11, 10
```

### 常見應用場景：迴圈

```javascript
for (let i = 0; i < 5; i++) {
  console.log(i); // 0, 1, 2, 3, 4
}
```

### 陷阱：在複雜運算式中使用

```javascript
let count = 0;
let result = count++ + ++count;

// 逐步拆解：
// count++ 回傳 0，count 變成 1
// ++count 將 count 遞增為 2，並回傳 2
// result = 0 + 2 = 2
console.log(result); // 2
console.log(count);  // 2
```

> **最佳實踐**：避免在複雜的運算式內部混用 `++`。請將它作為獨立的單行陳述式使用，以確保程式碼清晰易讀。

---

## 4. 遞減運算子（`--`）

將變數的值減 1。與遞增運算子一樣，分為前置與後置兩種形式：

### 前置遞減（Pre-Decrement，`--x`）

```javascript
let x = 5;
console.log(--x); // 4（先減 1，再使用）
console.log(x);   // 4
```

### 後置遞減（Post-Decrement，`x--`）

```javascript
let y = 5;
console.log(y--); // 5（先使用舊值，再減 1）
console.log(y);   // 4
```

### 範例：倒數計時

```javascript
let countdown = 3;

while (countdown > 0) {
  console.log(countdown--); // 依序印出 3, 2, 1
}
console.log("發射！🚀");
```

---

## 5. 邏輯非（`!`）

反轉布林值。如果原值為 truthy（真值），會變成 `false`；如果為 falsy（假值），則變成 `true`。

```javascript
console.log(!true);   // false
console.log(!false);  // true

// 搭配非布林值（會先自動轉型為布林值）
console.log(!0);          // true（0 是 falsy）
console.log(!"");         // true（空字串是 falsy）
console.log(!null);       // true（null 是 falsy）
console.log(!undefined);  // true（undefined 是 falsy）
console.log(!NaN);        // true（NaN 是 falsy）

console.log(!"hello");    // false（非空字串是 truthy）
console.log(!42);         // false（非零數字是 truthy）
console.log(![]);         // false（陣列是 truthy）
console.log(!{});         // false（物件是 truthy）
```

### 雙重邏輯非（`!!`）— 轉換為布林值

```javascript
console.log(!!"hello");  // true
console.log(!!0);        // false
console.log(!!"");       // false
console.log(!!null);     // false
console.log(!!1);        // true

// 效果等同於 Boolean()
console.log(Boolean("hello")); // true
```

### 實務應用場景

```javascript
let username = "";

if (!username) {
  console.log("必須填寫使用者名稱！"); // 這行會執行
}

let isLoggedIn = false;
if (!isLoggedIn) {
  console.log("請先登入。"); // 這行會執行
}
```

---

## 6. 位元非（`~`）

反轉運算元在二進位表示法中的所有位元（0 變 1，1 變 0）。對於任何整數 $n$，結果皆滿足公式：`~n === -(n + 1)`。

```javascript
console.log(~5);   // -6
console.log(~0);   // -1
console.log(~-1);  // 0
console.log(~2);   // -3
```

### 實務應用：檢查陣列索引

`indexOf` 方法在找不到元素時會回傳 `-1`。對 `-1` 使用 `~` 會得到 `0`（falsy），而任何其他有效索引（`0, 1, 2...`）經過 `~` 運算後都會是非零負數（truthy）：

```javascript
let fruits = ["apple", "banana", "cherry"];

// 舊式寫法（在舊專案程式碼中仍常見）
if (~fruits.indexOf("banana")) {
  console.log("找到香蕉了！");
}

// 現代等價寫法（推薦）
if (fruits.includes("banana")) {
  console.log("找到香蕉了！");
}
```

> **注意**：現代 JavaScript 請優先使用 `.includes()`。了解 `~` 技巧主要是為了能看懂舊有的程式碼。

---

## 7. `typeof` 運算子

回傳一個代表運算元資料型別的字串。

```javascript
console.log(typeof "Hello");      // "string"
console.log(typeof 42);           // "number"
console.log(typeof true);         // "boolean"
console.log(typeof undefined);    // "undefined"
console.log(typeof 123n);         // "bigint"
console.log(typeof Symbol());     // "symbol"
console.log(typeof {});           // "object"
console.log(typeof []);           // "object"（陣列本質上也是物件！）
console.log(typeof null);         // "object"（JS 歷史遺留 Bug）
console.log(typeof function(){}); // "function"
```

### 檢查是否為陣列

```javascript
let arr = [1, 2, 3];

// typeof 無法區分陣列與一般物件
console.log(typeof arr); // "object"

// 請改用 Array.isArray()
console.log(Array.isArray(arr)); // true
```

### 檢查是否為 `null`

```javascript
let value = null;

// typeof null 會回傳 "object"（歷史 Bug）
console.log(typeof value === "object"); // true，但所有物件也都是 true！

// 正確的 null 檢查方式
console.log(value === null); // true
```

---

## 8. `void` 運算子

執行指定的運算式，然後無條件回傳 `undefined`。在現代 JavaScript 中極少使用。

```javascript
console.log(void 0);       // undefined
console.log(void (1 + 2)); // undefined

// 過去常用於 HTML 連結中，防止點擊後跳轉頁面
// <a href="javascript:void(0)">點我</a>
```

---

## 9. `delete` 運算子

從物件中移除指定的屬性。注意：它**不能**用來刪除一般變數。

```javascript
let person = {
  name: "Alice",
  age: 25
};

console.log(person.age); // 25
delete person.age;
console.log(person.age); // undefined
console.log(person);     // { name: "Alice" }

// 無法刪除變數
let x = 10;
delete x; // 嚴格模式（Strict mode）下會拋出 SyntaxError；非嚴格模式下則靜默失敗
console.log(x); // 10

// 不應用來刪除陣列元素（只會清空值，但會保留空槽位）
let arr = [1, 2, 3];
delete arr[1];
console.log(arr);        // [1, empty, 3]
console.log(arr.length); // 3（陣列長度不會改變！）
```

---

## 快速參考表

| 運算子 | 範例 | 執行前 | 執行後 | 回傳值 |
| :--- | :--- | :--- | :--- | :--- |
| `++x` | `let a=5; b=++a;` | `a=5` | `a=6` | `6` |
| `x++` | `let a=5; b=a++;` | `a=5` | `a=6` | `5` |
| `--x` | `let a=5; b=--a;` | `a=5` | `a=4` | `4` |
| `x--` | `let a=5; b=a--;` | `a=5` | `a=4` | `5` |
| `+x` | `+"5"` | — | — | `5` |
| `-x` | `-"5"` | — | — | `-5` |
| `!x` | `!true` | — | — | `false` |
| `~x` | `~5` | — | — | `-6` |

---

## 常見陷阱

### 陷阱 1：混淆後置與前置遞增

```javascript
let i = 0;
let arr = [10, 20, 30];

console.log(arr[i++]); // 10（先用 i=0 取值，隨後 i 遞增為 1）
console.log(arr[i]);   // 20（此時 i 為 1）
console.log(arr[++i]); // 30（i 先遞增為 2，再用 i=2 取值）
```

### 陷阱 2：對非數字使用遞增

```javascript
let x = "5";
x++; // JavaScript 會先將其強制轉型為數字
console.log(x); // 6（型別為 number！）

let y = "hello";
y++; // NaN
console.log(y); // NaN
```

### 陷阱 3：串接遞增/遞減運算

```javascript
let a = 1;
let b = 1;
let c = a++ + ++b; // 1 + 2 = 3
console.log(a, b, c); // 2, 2, 3
```

---

## 實作練習

### 練習 1：預測輸出結果

```javascript
let x = 5;
let y = ++x + x++ + --x;
// y 的值是多少？請一步一步推演過程。
```

### 練習 2：布林值切換器

使用 `!` 運算子在 `true` 與 `false` 之間切換布林變數的值。

```javascript
let isActive = true;
// 使用一元運算子切換 isActive 的狀態
```

### 練習 3：強制轉型檢查

以下程式碼會印出什麼？請解釋原因。

```javascript
console.log(+"");
console.log(+"   ");
console.log(+"0x10");
console.log(+"10px");
```

### 練習 4：修復 Bug

```javascript
let score = "10";
let bonus = 5;
let total = score + bonus; // 預期結果：15，實際結果："105"
// 請使用一元運算子修復這個問題
```

### 練習 5：Truthy/Falsy 檢查函式

使用 `!!` 撰寫一個函式，當傳入的值為 truthy 時回傳 `true`，為 falsy 時回傳 `false`。

---

## 重點整理

- **一元運算子**僅針對單一運算元進行操作
- `++` 與 `--` 分為**前置（prefix）**與**後置（postfix）**兩種形式，回傳時機不同
- `+` 與 `-` 可用來將其他型別強制轉換為數字
- `!` 用於反轉布林值；`!!` 可將任意值明確轉為布林值
- `typeof` 用於檢查型別（需留意 `null` 會回傳 `"object"`）
- `delete` 只能移除物件屬性，無法刪除變數
- 優先將 `++` / `--` 作為獨立的單行敘述使用，避免寫在複雜運算式中

---

## 下一步

既然你已經掌握了一元運算子，接下來可以繼續探索：
- 條件判斷式（`if/else`、`switch`）
- 迴圈與迭代（Loops and iteration）
- 函式與作用域（Functions and scope）

祝寫 Code 愉快！🚀