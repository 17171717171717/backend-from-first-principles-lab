Functions

## 宣告函式

### 1. 函式宣告（Function Declaration）

最常見的函式定義方式。函式宣告具備**提升（Hoisted）**特性（可以在程式碼定義該函式之前就先呼叫它）。

```javascript
function sayHello() {
  console.log("Hello!");
}

sayHello(); // "Hello!"
```

### 2. 函式表達式（Function Expression）

將一個函式指派給變數。這類寫法**不會被提升（Not hoisted）**。

```javascript
const sayGoodbye = function() {
  console.log("Goodbye!");
};

sayGoodbye(); // "Goodbye!"
```

當儲存在變數中的函式在 `function` 關鍵字後面沒有名稱時，稱為**匿名函式（Anonymous functions）**。

### 3. 箭頭函式（Arrow Function，ES6+）

一種更簡短、現代的函式撰寫語法。

```javascript
const add = (a, b) => {
  return a + b;
};

console.log(add(3, 5)); // 8
```

#### 箭頭函式簡寫

```javascript
// 如果函式主體只有單一表達式，可以省略 {} 與 return
const multiply = (a, b) => a * b;
console.log(multiply(4, 5)); // 20

// 單一參數：小括號可以省略
const square = x => x * x;
console.log(square(5)); // 25

// 沒有參數：必須保留小括號
const getRandom = () => Math.random();
```

### 三種寫法比較

```javascript
// 函式宣告
function add1(a, b) {
  return a + b;
}

// 函式表達式
const add2 = function(a, b) {
  return a + b;
};

// 箭頭函式
const add3 = (a, b) => a + b;
```

> 這三種寫法都會產生相同的結果，請根據情境與團隊規範來選擇。

---

## 函式參數（Parameters）與引數（Arguments）

### 參數 vs 引數

- **參數（Parameters）**是指定義函式時列出的變數名稱
- **引數（Arguments）**是指實際呼叫函式時傳入的值

```javascript
function greet(name) {        // 'name' 是參數（parameter）
  console.log("Hello, " + name);
}

greet("Alice");               // "Alice" 是引數（argument）
greet("Bob");                 // "Bob" 是引數（argument）
```

### 其餘參數（Rest Parameters `...`）

將不限數量的引數收集成一個陣列：

```javascript
function sum(...numbers) {
  let total = 0;
  for (let num of numbers) {
    total += num;
  }
  return total;
}

console.log(sum(1, 2, 3));     // 6
console.log(sum(10, 20));      // 30
console.log(sum());            // 0
```

---

### 沒有 `return` 的函式

如果函式沒有明確回傳任何東西，它會預設回傳 `undefined`：

```javascript
function logMessage(msg) {
  console.log(msg);
}

let output = logMessage("Hello");
console.log(output); // undefined
```

---

## 作用域（Scope）

**作用域**決定了變數在程式碼中的哪些地方可以被存取。

### 函式作用域（Function Scope）

在函式內部用 `var` 宣告的變數，只能在該函式內部存取：

```javascript
function example() {
  var message = "我在函式裡面";
  console.log(message); // 正常運作
}

example();
// console.log(message); // ❌ 錯誤！外部無法存取
```

### 區塊作用域（Block Scope）

用 `let` 與 `const` 宣告的變數，其作用域僅限於最近的 `{}` 區塊內：

```javascript
function demo() {
  if (true) {
    let blockVar = "我是區塊作用域";
    const alsoBlock = "我也是";
    var functionVar = "我是函式作用域";
  }

  // console.log(blockVar);    // ❌ 錯誤！
  // console.log(alsoBlock);   // ❌ 錯誤！
  console.log(functionVar);   // ✅ 正常運作！
}
```

### 全域作用域（Global Scope）

在任何函式或區塊外部宣告的變數，在程式的任何地方都能存取：

```javascript
let globalVar = "我是全域變數";

function showGlobal() {
  console.log(globalVar); // ✅ 可存取
}

showGlobal();
console.log(globalVar);   // ✅ 可存取
```

> **最佳實踐**：盡量避免使用全域變數，因為它們可能在任何地方被意外修改，進而引發難以追蹤的 Bug。

---

## 高階函式（Higher-Order Functions）

能夠操作其他函式的函式——包含「接收函式作為引數」或「回傳一個函式」。

### 將函式作為引數（回呼函式 Callbacks）

```javascript
function executeOperation(a, b, operation) {
  return operation(a, b);
}

function add(x, y) {
  return x + y;
}

function multiply(x, y) {
  return x * y;
}

console.log(executeOperation(5, 3, add));      // 8
console.log(executeOperation(5, 3, multiply)); // 15

// 搭配箭頭函式（行內寫法）
console.log(executeOperation(5, 3, (x, y) => x - y)); // 2
```

### 回傳函式的函式

```javascript
function makeMultiplier(factor) {
  return function(number) {
    return number * factor;
  };
}

const double = makeMultiplier(2);
const triple = makeMultiplier(3);

console.log(double(5));  // 10
console.log(triple(5));  // 15
```

---

## 立即呼叫函式表達式（IIFE）

定義完後立刻執行的函式，常用來建立獨立的私有作用域。

```javascript
(function() {
  let privateVar = "我是私有變數";
  console.log(privateVar);
})();

// console.log(privateVar); // ❌ 錯誤！外部無法存取

// 箭頭函式版本的 IIFE
(() => {
  console.log("使用箭頭函式的 IIFE");
})();
```

---

## 遞迴（Recursion）

函式自己呼叫自己。遞迴必須設定**終止條件（Base case）**，以避免陷入無窮迴圈。

```javascript
function factorial(n) {
  // 終止條件（Base case）
  if (n <= 1) {
    return 1;
  }
  // 遞迴步驟（Recursive case）
  return n * factorial(n - 1);
}

console.log(factorial(5)); // 120 (5 × 4 × 3 × 2 × 1)
```

### 遞迴運作過程

```javascript
factorial(5)
→ 5 * factorial(4)
→ 5 * (4 * factorial(3))
→ 5 * (4 * (3 * factorial(2)))
→ 5 * (4 * (3 * (2 * factorial(1))))
→ 5 * (4 * (3 * (2 * 1)))
→ 120
```

### 另一個範例：倒數計時

```javascript
function countdown(n) {
  if (n <= 0) {
    console.log("發射！🚀");
    return;
  }
  console.log(n);
  countdown(n - 1);
}

countdown(5);
// 5, 4, 3, 2, 1, "發射！🚀"
```

---

## 純函式（Pure Functions）

一個**純函式**必須滿足兩個條件：
1. 相同的輸入永遠會回傳相同的輸出
2. 沒有副作用（Side effects，不會修改外部狀態）

```javascript
// ✅ 純函式
function add(a, b) {
  return a + b;
}

// ❌ 非純函式（有副作用）
let total = 0;
function addToTotal(value) {
  total += value; // 修改了外部變數
}

// ❌ 非純函式（相同輸入卻有不同輸出）
function getRandomNumber() {
  return Math.random(); // 每次執行結果都不同！
}
```

---

## 常見設計模式

### 模式 1：驗證函式

```javascript
function isValidEmail(email) {
  if (!email || email.length === 0) {
    return false;
  }
  if (!email.includes("@")) {
    return false;
  }
  return true;
}

console.log(isValidEmail("alice@example.com")); // true
console.log(isValidEmail("invalid"));            // false
```

### 模式 2：衛述句（Guard Clauses）

```javascript
function processPayment(amount, cardNumber) {
  if (amount <= 0) return "金額無效";
  if (!cardNumber) return "請提供卡號";
  if (cardNumber.length !== 16) return "卡號格式錯誤";

  return `正在處理 $${amount} 的付款...`;
}
```

### 模式 3：設定物件（Configuration Objects）

```javascript
function createUser(config) {
  const defaults = {
    name: "Guest",
    role: "user",
    isActive: true
  };

  const user = { ...defaults, ...config };
  return user;
}

console.log(createUser({ name: "Alice" }));
// { name: "Alice", role: "user", isActive: true }
```

---

## 常見錯誤

### 錯誤 1：忘記寫 `return`

```javascript
function double(x) {
  x * 2; // ❌ 沒有 return！
}

console.log(double(5)); // undefined

// ✅ 修正後
function double(x) {
  return x * 2;
}
```

### 錯誤 2：混淆「呼叫函式」與「參考函式本身」

```javascript
function greet() {
  return "Hello!";
}

console.log(greet);    // [Function: greet] — 函式本身
console.log(greet());  // "Hello!" — 呼叫函式後的回傳結果
```

### 錯誤 3：直接修改傳入的參數（Parameter Mutation）

```javascript
function addToArray(arr, value) {
  arr.push(value); // ❌ 直接修改了原本的陣列！
  return arr;
}

// ✅ 更好的做法：回傳一個新陣列
function addToArraySafe(arr, value) {
  return [...arr, value];
}
```

### 錯誤 4：參數過多

```javascript
// ❌ 難以閱讀與使用
function createUser(name, email, age, city, country, zip, isAdmin, role) {
  // ...
}

// ✅ 改用物件傳遞
function createUser(options) {
  const { name, email, age, city, country, zip, isAdmin, role } = options;
  // ...
}
```

---

## 實作練習

### 練習 1：溫度轉換器

撰寫兩個函式來進行攝氏與華氏的互轉：

```javascript
function celsiusToFahrenheit(c) {
  // F = (C × 9/5) + 32
}

function fahrenheitToCelsius(f) {
  // C = (F - 32) × 5/9
}
```

### 練習 2：質數檢查器

撰寫一個函式來判斷某個數字是否為質數。

```javascript
function isPrime(n) {
  // 若 n 為質數回傳 true，否則回傳 false
}

console.log(isPrime(7));   // true
console.log(isPrime(10));  // false
console.log(isPrime(1));   // false
```

### 練習 3：費氏數列（Fibonacci）

撰寫一個遞迴函式來找出第 $n$ 個費氏數。

```javascript
function fibonacci(n) {
  // fib(0) = 0, fib(1) = 1
  // fib(n) = fib(n-1) + fib(n-2)
}

console.log(fibonacci(6)); // 8 (0, 1, 1, 2, 3, 5, 8)
```

### 練習 4：搭配回呼函式的計算機

```javascript
function calculate(a, b, operation) {
  // operation 是一個回呼函式
}

calculate(10, 5, (x, y) => x + y); // 15
calculate(10, 5, (x, y) => x * y); // 50
```

### 練習 5：函式合成（Function Composition）

```javascript
function compose(f, g) {
  // 回傳一個新函式，執行結果等同於 f(g(x))
}

const add1 = x => x + 1;
const double = x => x * 2;

const addThenDouble = compose(double, add1);
console.log(addThenDouble(5)); // 12 (5 + 1 = 6，接著 6 * 2 = 12)
```

---

## 重點整理

- **函式宣告（Function Declaration）**：`function name() {}` — 會被提升（hoisted）
- **函式表達式（Function Expression）**：`const name = function() {}` — 不會被提升
- **箭頭函式（Arrow Function）**：`const name = () => {}` — 語法簡潔，沒有自己的 `this`
- **參數（Parameters）**寫在函式定義中；**引數（Arguments）**是在呼叫時傳入的實際值
- 使用 **`return`** 從函式回傳值
- **作用域（Scope）**控制變數的可存取範圍：全域、函式、區塊
- **高階函式（Higher-order functions）**可以接收或回傳其他函式
- **遞迴（Recursion）**是指函式呼叫自己，且必須包含終止條件（base case）
- **純函式（Pure functions）**沒有副作用，且相同輸入永遠產生一致輸出

---

## 下一步

既然你已經掌握了函式，接下來可以繼續探索：
- **陣列（Arrays）** — 儲存與操作資料集合
- **物件（Objects）** — 將相關的資料與函式群組在一起
- **閉包（Closures）** — 進階的作用域行為
- **回呼與非同步（Callbacks and Async）** — 稍後才執行的函式

祝寫 Code 愉快！🚀