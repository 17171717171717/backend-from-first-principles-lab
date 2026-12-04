2. Conditionals

## `if` 陳述式

最簡單的條件判斷式，只有當條件為真（`true`）時才會執行程式碼。

```javascript
let temperature = 30;

if (temperature > 25) {
  console.log("外面好熱！🌞");
}
```

### 語法

```javascript
if (condition) {
  // 當 condition 為 true 時執行的程式碼
}
```

條件必須求值為布林值（Boolean）。如果傳入非布林值，JavaScript 會自動進行**強制轉型（Coerce）**：

```javascript
let username = "alice";

if (username) {
  console.log("歡迎，" + username);
}
// 可以正常運作，因為非空字串屬於「truthy（真值）」
```

---

## `if...else` 陳述式

當條件為假（`false`）時，提供另一條替代執行路徑。

```javascript
let age = 16;

if (age >= 18) {
  console.log("你可以投票了！🗳️");
} else {
  console.log("你的年紀還太小，不能投票。");
}
```

### 語法

```javascript
if (condition) {
  // 條件為 true 的路徑
} else {
  // 條件為 false 的路徑
}
```

---

## `if...else if...else` 陳述式

將多個條件串接在一起進行判斷。

```javascript
let score = 85;

if (score >= 90) {
  console.log("等第：A 🌟");
} else if (score >= 80) {
  console.log("等第：B 👍");
} else if (score >= 70) {
  console.log("等第：C ✅");
} else if (score >= 60) {
  console.log("等第：D ⚠️");
} else {
  console.log("等第：F ❌");
}
```

**重要觀念**：條件是**由上往下**依序檢查的。只要一旦符合其中一個條件，後面的條件就會全部被跳過！

```javascript
let number = 50;

if (number > 10) {
  console.log("大於 10"); // ✓ 這行會執行
} else if (number > 40) {
  console.log("大於 40"); // ✗ 永遠不會被檢查到！
}
```

---

## 真值（Truthy）與假值（Falsy）

在 JavaScript 中，任何值都可以放在布林語境中判斷。以下這幾個值屬於 **falsy（假值）**（會被當作 `false` 看待）：

| 值 | 說明 |
| :--- | :--- |
| `false` | 布林值 false |
| `0` | 數字零 |
| `""` | 空字串 |
| `null` | 空值（無值） |
| `undefined` | 尚未初始化 |
| `NaN` | 非數字（Not a Number） |
| `0n` | BigInt 的零 |

**除此之外的所有值全都是 truthy（真值）**，包含：
- `"0"`（內容為零的字串）
- `"false"`（內容為 `"false"` 的字串）
- `[]`（空陣列）
- `{}`（空物件）
- `-1`（負數）

```javascript
let userInput = "";

if (userInput) {
  console.log("已收到輸入");
} else {
  console.log("未提供任何輸入"); // 這行會執行
}
```

---

## 條件判斷中的比較運算子

### 相等運算子（Equality Operators）

```javascript
// 寬鬆相等（應避免使用 — 會進行隱含自動轉型）
console.log(5 == "5");          // true
console.log(0 == false);        // true
console.log(null == undefined); // true

// 嚴格相等（推薦使用 — 不會自動轉型）
console.log(5 === "5");         // false
console.log(0 === false);       // false
console.log(null === undefined);// false
```

> **永遠使用 `===` 與 `!==`**，以避免非預期的自動轉型造成 Bug。

### 關係運算子（Relational Operators）

```javascript
console.log(10 > 5);   // true
console.log(10 < 5);   // false
console.log(5 >= 5);   // true
console.log(5 <= 4);   // false
```

### 字串比較

JavaScript 是依照**字典序（Lexicographically）**，根據字元的 Unicode 編碼逐字進行比較：

```javascript
console.log("apple" < "banana");  // true
console.log("Zebra" > "apple");   // false（大寫字母的編碼小於小寫字母）
console.log("10" < "2");          // true（比較第一個字元："1" < "2"）
```

---

## 條件判斷中的邏輯運算子

使用邏輯運算子來組合多個條件。

### AND（`&&`）
兩個條件都必須為真（`true`），結果才為真。

```javascript
let age = 25;
let hasLicense = true;

if (age >= 18 && hasLicense) {
  console.log("你可以開車了！🚗");
}
```

**真值表（Truth Table）：**

| A | B | A && B |
| :--- | :--- | :--- |
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |

### OR（`||`）
至少有一個條件為真（`true`），結果就為真。

```javascript
let isWeekend = true;
let isHoliday = false;

if (isWeekend || isHoliday) {
  console.log("今天不用上班！🎉");
}
```

**真值表（Truth Table）：**

| A | B | A \|\| B |
| :--- | :--- | :--- |
| true | true | true |
| true | false | true |
| false | true | true |
| false | false | false |

### NOT（`!`）
反轉布林值（`true` 變 `false`，`false` 變 `true`）。

```javascript
let isLoggedOut = true;

if (!isLoggedOut) {
  console.log("歡迎回來！");
} else {
  console.log("請先登入。"); // 這行會執行
}
```

### 組合邏輯運算子

```javascript
let age = 20;
let hasTicket = true;
let isVIP = false;

if ((age >= 18 && hasTicket) || isVIP) {
  console.log("允許入場！🎫");
}
```

請善用括號來明確表達運算優先順序。JavaScript 的運算優先級由高到低依序為：`!` $\rightarrow$ `&&` $\rightarrow$ `||`。

---

## 短路求值（Short-Circuit Evaluation）

JavaScript 採用**短路求值**機制——只要一確定整個表達式的最終結果，就會立刻停止繼續往後計算。

### AND 短路求值

```javascript
let user = null;

// 因為 user 是 null（falsy），第二部分完全不會被執行
if (user && user.name === "admin") {
  console.log("管理員權限");
}
// 非常安全！即使 user 是 null 也不會報錯
```

### OR 短路求值

```javascript
let username = "";
let displayName = username || "Guest";

console.log(displayName); // "Guest"
```

### 空值合併運算子（Nullish Coalescing Operator `??`）

與 `||` 類似，但**只會檢查 `null` 或 `undefined`**（不會把 `0` 或 `""` 等其他 falsy 值當作無效）：

```javascript
let count = 0;

console.log(count || 10);  // 10（因為 0 是 falsy）
console.log(count ?? 10);  // 0（因為 0 不是 null 也不是 undefined）

let name = null;
console.log(name ?? "Anonymous"); // "Anonymous"
```

---

## 三元運算子（Ternary Operator `?:`）

簡易 `if...else` 陳述式的精簡寫法。

```javascript
let age = 20;
let message = (age >= 18) ? "成年人" : "未成年";

console.log(message); // "成年人"
```

### 語法

```javascript
condition ? valueIfTrue : valueIfFalse;
```

### 巢狀三元運算子（請節制使用）

```javascript
let score = 85;
let grade = score >= 90 ? "A" :
            score >= 80 ? "B" :
            score >= 70 ? "C" : "F";

console.log(grade); // "B"
```

> **警告**：過深的巢狀三元運算子會大幅降低可讀性。遇到複雜邏輯時，請優先使用 `if...else if`。

---

## 可選串連運算子（Optional Chaining `?.`）

安全地存取多層巢狀物件的屬性，即使中間某層的值是 `null` 或 `undefined`，也不會導致程式崩潰報錯。

```javascript
let user = {
  profile: {
    name: "Alice",
    address: {
      city: "New York"
    }
  }
};

// 不使用可選串連
console.log(user.profile.address.city);        // "New York"
// console.log(user.settings.theme);           // ❌ 報錯！Cannot read properties of undefined

// 使用可選串連
console.log(user?.profile?.name);              // "Alice"
console.log(user?.settings?.theme);            // undefined（不會報錯！）
console.log(user?.profile?.address?.zipcode);  // undefined
```

---

## 常見設計模式

### 衛述句（Guard Clause）

提早回傳（Return early）以減少多層巢狀縮排：

```javascript
// ❌ 巢狀過深（波動拳程式碼）
function processUser(user) {
  if (user) {
    if (user.isActive) {
      if (user.hasPermission) {
        return "處理中...";
      }
    }
  }
}

// ✅ 衛述句（扁平化結構，可讀性極高）
function processUser(user) {
  if (!user) return "找不到使用者";
  if (!user.isActive) return "使用者未啟用";
  if (!user.hasPermission) return "權限不足";
  
  return "處理中...";
}
```

### 檢查多個允許的值

```javascript
let status = "pending";

if (status === "pending" || status === "processing" || status === "review") {
  console.log("訂單處理中");
}

// 使用 includes() 更乾淨俐落
let activeStatuses = ["pending", "processing", "review"];
if (activeStatuses.includes(status)) {
  console.log("訂單處理中");
}
```

---

## 常見錯誤

### 錯誤 1：把指派（`=`）寫成比較（`===`）

```javascript
let x = 10;

if (x = 5) {    // ❌ 指派！x 變成 5，且 5 是 truthy
  console.log("這行永遠會執行！");
}

if (x === 5) {  // ✅ 比較
  console.log("x 等於 5");
}
```

### 錯誤 2：浮點數精確度比較

```javascript
console.log(0.1 + 0.2 === 0.3); // false！

// 解法：使用極小的誤差容忍值（Epsilon）
let sum = 0.1 + 0.2;
if (Math.abs(sum - 0.3) < 0.0001) {
  console.log("近似相等");
}
```

### 錯誤 3：直接比較物件與陣列

```javascript
let arr1 = [1, 2, 3];
let arr2 = [1, 2, 3];

console.log(arr1 === arr2); // false（指向記憶體中不同的參考位址！）
console.log(arr1 === arr1); // true（指向相同的參考位址）
```

### 錯誤 4：多個條件未加上適當的括號分組

```javascript
let age = 15;
let hasConsent = true;

if (age >= 18 || age >= 13 && hasConsent) {
  // 因為 && 優先權高於 ||，實際等同於：age >= 18 || (age >= 13 && hasConsent)
  console.log("允許存取");
}

// 更好的寫法：用括號明確表達邏輯分組
if ((age >= 18) || (age >= 13 && hasConsent)) {
  console.log("允許存取");
}
```

---

## 實作練習

### 練習 1：數字分類器
寫一個程式，接收一個數字，並印出它是正數（positive）、負數（negative）還是零（zero）。

### 練習 2：閏年檢查器
閏年的規則為：可被 4 整除，但若可被 100 整除則非閏年，除非同時也能被 400 整除。

```javascript
function isLeapYear(year) {
  // 在這裡寫下你的程式碼
}

console.log(isLeapYear(2000)); // true
console.log(isLeapYear(1900)); // false
console.log(isLeapYear(2024)); // true
```

### 練習 3：登入驗證系統
實作一個簡易登入檢查：
- 如果帳號為空 $\rightarrow$ 印出 `"Username required"`
- 如果密碼為空 $\rightarrow$ 印出 `"Password required"`
- 如果兩者皆有填寫但錯誤 $\rightarrow$ 印出 `"Invalid credentials"`
- 如果兩者皆正確 $\rightarrow$ 印出 `"Login successful"`

### 練習 4：星期查詢
給定一個數字（1–7），印出對應的星期名稱，並處理無效的輸入。

### 練習 5：BMI 計算機與體位分級
計算 BMI 並進行分類：
- 低於 18.5：`"Underweight"`（體重過輕）
- 18.5 – 24.9：`"Normal weight"`（正常範圍）
- 25 – 29.9：`"Overweight"`（過重）
- 30 以上：`"Obese"`（肥胖）

---

## 重點整理

- **`if`** 在條件為真時執行程式碼
- **`if...else`** 提供條件為假時的替代路徑
- **`if...else if...else`** 可串接多個條件判斷
- 一律使用 **`===`** 與 **`!==`** 進行安全的嚴格比較
- **`&&`** 需要兩側條件皆為真
- **`||`** 只需至少一側條件為真
- **`!`** 用於反轉布林值
- **`??`** 僅在值為 `null` 或 `undefined` 時提供預設值
- **三元運算子** `?:` 是精簡版的 `if...else`
- **可選串連** `?.` 可安全地存取深層巢狀物件屬性
- 善用 **衛述句（Guard clauses）** 保持程式碼扁平與易讀

---

## 下一步

既然你已經學會如何在程式中做出決策，接下來可以繼續學習：
- **`switch` 陳述式**：處理多個固定值的比對
- **迴圈（Loops）**：重複執行動作
- **函式（Functions）**：封裝與組織可重複使用的邏輯

祝寫 Code 愉快！🚀