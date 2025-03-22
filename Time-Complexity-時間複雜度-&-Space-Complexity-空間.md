## 怎麽知道我的演算法時間複雜度是多少
要知道你的演算法的時間複雜度，可以從以下幾個角度來分析：

### 🔍 **1. 看你的演算法主要做了什麼**
找出關鍵操作，例如：
- 迴圈（`for`、`while`）
- 遞迴（`recursion`）
- 巢狀結構（nested loops）
- 資料結構操作（例如 `insert`、`lookup`、`sort`）


### 🧮 **2. 分析迴圈數量和次數**
舉幾個簡單例子：

```js
// O(n)
for (let i = 0; i < n; i++) {
  console.log(i);
}

// O(n^2)
for (let i = 0; i < n; i++) {
  for (let j = 0; j < n; j++) {
    console.log(i, j);
  }
}

// O(log n)
while (n > 1) {
  n = n / 2;
}
```

### 🔁 **3. 如果有遞迴，寫出遞迴公式，然後推展時間複雜度**
範例（費波那契數列）：

```js
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}
```
這會產生一個時間複雜度為 `O(2^n)` 的演算法，因為每次都分出兩個子問題。


### 🔧 **4. 看使用了什麼資料結構**
不同資料結構的操作時間不同，例如：
- 陣列 `O(1)` 查詢、`O(n)` 插入（中間）
- HashMap：`O(1)` 插入與查詢
- 二元搜尋樹：`O(log n)` 插入與查詢（平衡的情況下）


### 📏 **5. 實際手動推估運算次數**
假設 `n = 10`，你可以數一下實際跑了幾次，推測規則。


## Cheat Sheet
![image](https://github.com/user-attachments/assets/0f9f87d1-1c9d-4fc2-9899-f752954bb365)
![image](https://github.com/user-attachments/assets/d2233e21-4b30-4661-9f30-93f36c8889ee)


## 怎麽知道我的演算法空間複雜度是多少
<html>
<body>
<!--StartFragment--><html><head></head><body><p>要知道你的演算法的<strong>空間複雜度（Space Complexity）</strong>，可以按照這個步驟來分析：</p>
<hr>
<h3>🧠 空間複雜度是什麼？</h3>
<p>空間複雜度是指你的程式<strong>在執行時額外使用了多少記憶體</strong>，通常用 Big-O 表示，例如：O(1)、O(n)、O(n²)...</p>
<hr>
<h3>✅ 分析空間複雜度的步驟：</h3>
<h4>1️⃣ 看你有沒有用 <strong>額外的資料結構</strong></h4>
<ul>
<li>用了新的陣列？hash map？stack？queue？</li>
<li>這些的大小是不是跟輸入有關？</li>
</ul>
<p>範例：</p>
<pre><code class="language-js">let arr = [1, 2, 3, 4];      // 輸入 O(n)
let result = [];             // 額外空間：O(n)
for (let i = 0; i &lt; arr.length; i++) {
  result.push(arr[i] * 2);
}
</code></pre>
<p>➡ 空間複雜度：<strong>O(n)</strong>（因為創了一個跟輸入等長的新陣列）</p>
<hr>
<h4>2️⃣ 常數級空間是 O(1)</h4>
<p>如果你只用幾個變數（例如計數器、指標），不管輸入多大，都只占固定空間，就是 <strong>O(1)</strong>。</p>
<p>範例：</p>
<pre><code class="language-js">let sum = 0;
for (let i = 0; i &lt; arr.length; i++) {
  sum += arr[i];
}
</code></pre>
<p>➡ 空間複雜度：<strong>O(1)</strong></p>
<hr>
<h4>3️⃣ 遞迴（recursion）要算 stack 空間</h4>
<p>每一次遞迴呼叫會佔用一層 call stack，因此要把這個加進空間複雜度裡。</p>
<p>範例：</p>
<pre><code class="language-js">function factorial(n) {
  if (n === 1) return 1;
  return n * factorial(n - 1);
}
</code></pre>
<p>➡ 遞迴深度是 <code inline="">n</code> → 空間複雜度是 <strong>O(n)</strong>（因為 call stack 有 n 層）</p>
<hr>
<h4>4️⃣ In-place 操作不需要額外空間 → O(1)</h4>
<p>像是：</p>
<ul>
<li>原地反轉陣列</li>
<li>用 two pointers 替換元素</li>
</ul>
<p>這些都不會開新空間 → 空間複雜度是 <strong>O(1)</strong></p>
<hr>
<h3>🧪 小技巧：和時間複雜度相比</h3>
<ul>
<li><strong>時間複雜度</strong>：看你「跑幾次」</li>
<li><strong>空間複雜度</strong>：看你「開了多少空間」</li>
</ul>
<hr>
<h3>💡 範例對照整理</h3>

程式 | 空間複雜度說明 | 空間複雜度
-- | -- | --
僅用變數統計總和 | 無新結構 | O(1)
建立新陣列儲存結果 | 陣列長度為 n | O(n)
遞迴樹遍歷 | stack 深度為 h | O(h)
雙指針交換元素（原地） | 沒有新資料結構 | O(1)


### 📚 補充工具
- **Big-O Cheat Sheet**（很實用）：https://www.bigocheatsheet.com/
- **可視化網站（英）**：https://www.visualgo.net/