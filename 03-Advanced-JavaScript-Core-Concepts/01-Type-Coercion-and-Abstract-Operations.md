# JavaScript 中的型別強制轉型與抽象操作

## 概述

JavaScript 是一種 **動態型別（dynamically typed）** 語言，這代表變數可以儲存任何型別的值，而且這些型別可以隨時改變。 **型別強制轉型（Type coercion）** 是指 JavaScript 自動或隱含地將值從一種資料型別轉換為另一種資料型別的過程。理解強制轉型發生的時機與方式，對於寫出可預測、無 Bug 的程式碼——以及在技術面試中脫穎而出——至關重要。

---

## JavaScript 中的型別

JavaScript 有 **8 種內建型別**：

| 型別 | 範例 |
|------|----------|
| `undefined` | `undefined` |
| `null` | `null` |
| `boolean` | `true`, `false` |
| `number` | `42`, `3.14`, `NaN`, `Infinity` |
| `bigint` | `9007199254740991n` |
| `string` | `"hello"`, `'world'` |
| `symbol` | `Symbol("id")` |
| `object` | `{}`, `[]`, `function(){}` |

> 注意：`typeof null` 會回傳 `"object"`——這是 JavaScript 歷史遺留的 Bug，為了不破壞既有程式碼而無法修正。

---

## 兩種型別轉換

### 1. 明確轉型（Explicit Coercion / Type Casting）

由開發者刻意將一個值從某種型別轉換為另一種型別。

```javascript
String(42);          // "42"
Number("3.14");      // 3.14
Boolean(1);          // true

// 其他替代語法
(42).toString();     // "42"
+"42";               // 42（一元正號）
!!"hello";           // true（雙重驚嘆號）
```

### 2. 隱含轉型（Implicit Coercion / 自動轉型）

當某項運算需要特定型別時，JavaScript 會自動進行型別轉換。

```javascript
"5" + 3;             // "53"（數字被轉型為字串）
"5" - 3;             // 2（字串被轉型為數字）
if ("hello") { ... } // "hello" 被轉型為 true
```

---

## 抽象操作（Abstract Operations）

ECMAScript 規格書定義了**抽象操作**——也就是描述型別強制轉型如何運作的內部演算法。理解這些機制有助於解釋 JavaScript 那些看似「怪異」的行為。

### ToPrimitive

將非原始型別（物件）轉換為原始型別（Primitive）。

```javascript
// 物件可以自訂要如何被轉換
const obj = {
  valueOf() { return 42; },
  toString() { return "hello"; }
};

console.log(obj + 1);      // 43（在數值語境中使用 valueOf）
console.log(String(obj));  // "hello"（在字串語境中使用 toString）
```

**提示型別（Hint types）：**
- `number`（數學運算的預設提示）
- `string`（用於字串串接）
- `default`（少見，通常視為 `number` 處理）

**執行順序：**
1. 如果 hint 是 `string`：先嘗試 `toString()`，再嘗試 `valueOf()`
2. 如果 hint 是 `number`：先嘗試 `valueOf()`，再嘗試 `toString()`

### ToString

將任何值轉換為字串：

```javascript
String(null);        // "null"
String(undefined);   // "undefined"
String(true);        // "true"
String(42);          // "42"
String([1, 2, 3]);   // "1,2,3"
String({});          // "[object Object]"
```

### ToNumber

將任何值轉換為數字：

```javascript
Number("42");        // 42
Number("3.14");      // 3.14
Number("");          // 0
Number("   ");       // 0
Number("42px");      // NaN
Number(true);        // 1
Number(false);       // 0
Number(null);        // 0
Number(undefined);   // NaN
```

### ToBoolean

將任何值轉換為布林值。這是最單純的一種——完全取決於該值是 **truthy** 還是 **falsy**。

**Falsy 值**（會被轉型為 `false`）：
- `undefined`
- `null`
- `false`
- `+0`, `-0`, `NaN`
- `""`（空字串）

**其他所有值皆為 truthy**，包含：
- `"0"`（包含零的字串）
- `"false"`（包含文字 "false" 的字串）
- `[]`（空陣列）
- `{}`（空物件）
- `function(){}`（任何函式）

---

## `==` 與 `===` 的差異

### 嚴格相等（Strict Equality, `===`）

不進行強制轉型。型別必須一致，且值必須完全相同。

```javascript
5 === 5;             // true
5 === "5";           // false（型別不同）
null === undefined;  // false
NaN === NaN;         // false（特例！）
```

### 寬鬆相等（Loose Equality, `==`）

在比較之前會先進行型別強制轉型。其規則相當複雜：

```javascript
5 == "5";            // true（字串 "5" → 數字 5）
0 == false;          // true（兩者皆轉型為 0）
"" == false;         // true（兩者皆轉型為 0）
null == undefined;   // true（特例）

// 各種怪異案例
[] == false;         // true（[] → "" → 0，false → 0）
[] == ![];           // true（[] → 0，![] → false → 0）
"" == 0;             // true
"" == false;         // true
0 == false;          // true

// 但是...
[] == [];            // false（不同的物件參考）
{} == {};            // false（不同的物件參考）
NaN == NaN;          // false
```

**抽象相等比較演算法（Abstract Equality Comparison Algorithm）：**
1. 如果型別相同，直接比較值
2. 如果一邊是 `null`、另一邊是 `undefined`，則判定相等
3. 如果一邊是數字、另一邊是字串，將字串轉為數字
4. 如果其中一邊是布林值，將其轉為數字（`true` → `1`，`false` → `0`）
5. 如果一邊是物件、另一邊是原始型別，將物件轉為原始型別
6. 否則判定不相等

> **最佳實踐**：永遠使用 `===` 與 `!==`。只有在你明確需要強制轉型時（極少見）才使用 `==`。

---

## 不同運算中的強制轉型

### 字串串接（`+`）

只要任一個運算元是字串，另一個運算元就會被轉換為字串：

```javascript
"5" + 3;             // "53"
5 + "3";             // "53"
5 + 3;               // 8
"5" + true;          // "5true"
"5" + null;          // "5null"
"5" + undefined;     // "5undefined"
```

### 算術運算（`-`, `*`, `/`, `%`）

兩個運算元都會被轉換為數字：

```javascript
"5" - 3;             // 2
"5" * "2";           // 10
"10" / "2";          // 5
"10" - "abc";        // NaN
```

### 關係運算子（`<`, `>`, `<=`, `>=`）

兩個運算元會先轉換為原始型別，再進行比較：

```javascript
5 > "3";             // true（"3" → 3）
"10" > "2";          // false（字串比較："1" < "2"）
"abc" > "def";       // false（依字典序比較）
```

### 邏輯運算子（`&&`, `||`, `!`）

運算元會被轉換為布林值進行判斷，但回傳的是**原始的運算元本身**：

```javascript
// && 回傳第一個 falsy 值，或最後一個值
0 && "hello";        // 0
"hello" && "world";  // "world"

// || 回傳第一個 truthy 值，或最後一個值
0 || "hello";        // "hello"
"hello" || "world";  // "hello"

// ! 永遠回傳布林值
!"hello";            // false
!!"hello";           // true
```

### 空值合併運算子（Nullish Coalescing Operator, `??`）

只有當左側運算元是 `null` 或 `undefined` 時，才會回傳右側運算元：

```javascript
0 ?? "default";         // 0（0 不是 nullish）
"" ?? "default";        // ""（空字串不是 nullish）
null ?? "default";      // "default"
undefined ?? "default"; // "default"
```

---

## 強制轉型的常見陷阱（Gotchas）

### 陷阱 1：陣列轉為原始型別

```javascript
[] + [];             // ""（兩個陣列皆轉為空字串）
[] + {};             // "[object Object]"
{} + [];             // 0（{} 被解讀為空區塊，+[] → 0）
{} + {};             // NaN 或 "[object Object][object Object]"（視執行語境而定！）
```

### 陷阱 2：`typeof` 的怪異行為

```javascript
typeof null;         // "object"（歷史 Bug！）
typeof [];           // "object"（陣列本質上是物件）
typeof {};           // "object"
typeof function(){}; // "function"（函式是可呼叫的物件）
```

### 陷阱 3：`NaN` 不等於任何值（包含它自己）

```javascript
NaN === NaN;         // false
NaN == NaN;          // false
isNaN(NaN);          // true
Number.isNaN(NaN);   // true（推薦使用）
```

### 陷阱 4：`parseInt` 與 `Number` 的差異

```javascript
Number("10px");      // NaN
parseInt("10px");    // 10（遇到非數字字元即停止）
parseInt("10", 2);   // 2（二進位！）
parseInt("0x10");    // 16（十六進位！）

// 務必指定進位基數（radix）！
parseInt("08", 10);  // 8
```

### 陷阱 5：Boolean 物件與原始布林值

```javascript
false == 0;                  // true
new Boolean(false) == 0;     // true（物件轉為原始型別）
new Boolean(false) == false; // true

// 但是...
if (new Boolean(false)) {
  console.log("這行會執行！"); // 物件永遠都是 truthy！
}
```

---

## 實務上的轉型準則

### 安全的轉型模式

```javascript
// 字串轉數字
const num = Number(input);
const num2 = parseInt(input, 10);
const num3 = +input;

// 數字轉字串
const str = String(num);
const str2 = num.toString();
const str3 = `${num}`;

// 任意值轉布林值
const bool = Boolean(value);
const bool2 = !!value;

// 空值檢查
if (value != null) { }      // 同時檢查 null 與 undefined
if (value !== null && value !== undefined) { } // 效果相同，語意更明確
```

### 避免非預期的強制轉型

```javascript
// ❌ 隱含轉型
if (count == 1) { }
const total = num + "";

// ✅ 明確轉型
if (count === 1) { }
const total = String(num);

// ❌ 依賴 falsy 判斷
if (name) { } // 若為空字串會判斷失敗

// ✅ 明確檢查
if (name !== "") { }
if (name != null) { } // 檢查 null 或 undefined
```

---

## 樣板字面值中的強制轉型

```javascript
const num = 42;
const bool = true;
const obj = { a: 1 };

console.log(`${num}`);       // "42"（數字 → 字串）
console.log(`${bool}`);      // "true"（布林值 → 字串）
console.log(`${obj}`);       // "[object Object]"
console.log(`${[1, 2, 3]}`); // "1,2,3"
```

---

## 常見錯誤

### 錯誤 1：直接比較陣列

```javascript
[1, 2, 3] === [1, 2, 3];     // false（不同的記憶體參考）
[1, 2, 3] == [1, 2, 3];      // false

// ✅ 比較內容
JSON.stringify([1, 2, 3]) === JSON.stringify([1, 2, 3]); // true
```

### 錯誤 2：檢查空陣列

```javascript
// ❌ [] 是 truthy！
if ([]) { console.log("會執行！"); } // 這行會執行！

// ✅ 檢查長度
if (arr.length === 0) { }
```

### 錯誤 3：在比較中依賴隱含轉型

```javascript
// ❌ 危險
if (userInput == 1) { }

// ✅ 安全
if (Number(userInput) === 1) { }
```

### 錯誤 4：使用 `+` 運算子時的轉型

```javascript
const a = "5";
const b = 3;

// ❌ 非預期結果
console.log(a + b); // "53"

// ✅ 明確轉換
console.log(Number(a) + b); // 8
console.log(a + String(b)); // "53"（如果原本就是要串接字串）
```

---

## `Symbol.toPrimitive` 方法

你可以自訂物件在強制轉型時的行為：

```javascript
const obj = {
  [Symbol.toPrimitive](hint) {
    if (hint === "number") {
      return 42;
    }
    if (hint === "string") {
      return "hello";
    }
    return true;
  }
};

console.log(+obj);       // 42
console.log(`${obj}`);   // "hello"
console.log(obj + 1);    // 43
```

---

## 實作練習

### 練習 1：預測輸出結果

以下運算式會求值為多少？

```javascript
"foo" + +"bar";
[] == ![];
typeof NaN;
null == undefined;
0 == "0";
0 === "0";
```

### 練習 2：安全的型別檢查器

撰寫一個函式，安全地檢查某個值是否為數字。

```javascript
function isNumber(value) {
  // 對於 42、3.14、"42" 應該回傳 true 嗎？
  // 對於 NaN、null、undefined、"42px" 應該回傳 false
}
```

### 練習 3：強制轉型除錯器

逐步解釋 JavaScript 如何計算以下運算式：

```javascript
[] + {} + [1] + false - null + true
```

### 練習 4：安全相等比較

撰寫一個 `safeEquals(a, b)` 函式，行為與 `===` 相同，但將 `NaN` 視為等於 `NaN`。

### 練習 5：型別驗證器

建立一個驗證使用者輸入型別的函式。

```javascript
function validateInput(input, expectedType) {
  // 如果 input 符合 expectedType 則回傳 true
  // 需處理："string", "number", "boolean", "array", "object", "null"
}
```

---

## 重點整理

| 概念 | 核心要點 |
|---------|-----------|
| **明確轉型** | 開發者刻意轉換：`String()`、`Number()`、`Boolean()` |
| **隱含轉型** | JavaScript 在運算過程中自動轉換 |
| **`===` vs `==`** | `===` 為嚴格相等（不轉型）；`==` 會強制轉型（應避免！） |
| **Falsy 值** | `0`、`""`、`null`、`undefined`、`NaN`、`false` |
| **Truthy 值** | 其餘所有值，包含 `[]`、`{}`、`"0"` |
| **`+` 運算子** | 只要任一運算元為字串，就會發生字串串接 |
| **算術運算** | 永遠將運算元轉換為數字 |
| **`??` 運算子** | 只檢查 `null`/`undefined`，不檢查所有 falsy 值 |
| **`typeof null`** | 回傳 `"object"` —— 歷史遺留 Bug |
| **自訂轉型** | 使用 `Symbol.toPrimitive`、`valueOf()`、`toString()` |

---

## 下一步

理解強制轉型能為你打下良好基礎，接著可深入學習：
- **物件與原型（Objects and Prototypes）** — 自訂 `toString` 與 `valueOf`
- **嚴格模式（Strict Mode）** — 防止部分隱含轉型與靜默錯誤
- **TypeScript** — 加入靜態型別檢查以避免強制轉型帶來的 Bug

祝寫 Code 愉快！🚀