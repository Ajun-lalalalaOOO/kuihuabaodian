# 第 5 章 隨機變數與隨機過程 (Chapter 5: Random Variables and Processes)

**無線資訊傳輸系統實驗室 (Wireless Information Transmission System Lab.)**

**通訊工程研究所 (Institute of Communications Engineering)**

**國立中山大學 (National Sun Yat-sen University)**

## 目錄 (Table of Contents)

* 5.1 簡介 (Introduction)

* 5.2 機率 (Probability)

* 5.3 隨機變數 (Random Variables)

* 5.4 統計平均 (Statistical Averages)

* 5.5 隨機過程 (Random Processes)

* 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

* 5.7 隨機過程通過線性濾波器之傳輸 (Transmission of a Random Process through a Linear Filter)

* 5.8 功率頻譜密度 (Power Spectral Density)

* 5.9 高斯過程 (Gaussian Process)

* 5.10 雜訊 (Noise)

* 5.11 窄頻雜訊 (Narrowband Noise)

*(第 2 頁)*

## 5.1 簡介 (Introduction)

* 傅立葉轉換（Fourier transform）是用於表示確定性訊號（deterministic signals）的數學工具。

* **確定性訊號**：可被建模為完全明確定義之時間函數的一類訊號。

* 若無法事先預測一個訊號的精確數值，則該訊號稱為「**隨機（random）**」的。

* 隨機過程（random process）**由一組**樣本函數（sample functions）的集合（ensemble，系綜／家族）所組成，其中每一個樣本函數皆隨時間隨機變化。

* 隨機變數（random variable）是藉由在固定時間點觀察一個隨機過程而獲得的。

*(第 3 頁)*

## 5.2 機率 (Probability)

* 機率論植根於那些可以明確或隱含地被建模為「結果取決於機會的實驗」之現象。

  * 範例：實驗可以是觀察投擲一枚公正硬幣的結果。在此實驗中，單次試驗的可能結果為「正面（heads）」或「反面（tails）」。

* 若一個實驗有 $K$ 種可能結果，則對於第 $k$ 種可能結果，我們有一個稱為樣本點（sample point）的點，記作 $s_k$。基於此基本架構，我們做出以下定義：

  * 實驗中所有可能結果的集合稱為**樣本空間（sample space）**，記作 $S$。

  * 事件（event）對應於空間 $S$ 中的單一樣本點或一組樣本點的集合。

*(第 4 頁)*

## 5.2 機率 (Probability)

* 單一樣本點稱為**基本事件（elementary event）**。

* 整個樣本空間 $S$ 稱為**必然事件（sure event）**；而空集合稱為**空事件或不可能事件（null or impossible event）**。

* 若一個事件的發生排除了另一個事件的發生，則稱這兩個事件為**互斥事件（mutually exclusive）**。

* **機率測度（probability measure）** $P$ 是一個函數，它為樣本空間 $S$ 中的事件 $A$ 指定一個非負數，並滿足以下三個性質（公理，axioms）：

  1. $0 \le P[A] \le 1$                 (5.1)

  2. $P[S] = 1$                   (5.2)

  3. 若 $A$ 與 $B$ 為兩個互斥事件，則
     

     $$
     P[A \cup B] = P[A] + P[B] \tag{5.3}
     $$

*(第 5 頁)*

## 5.2 機率 (Probability)

```
<svg viewBox="0 0 600 320" width="100%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#333" />
    </marker>
    <radialGradient id="blobGrad" cx="40%" cy="40%" r="60%">
      <stop offset="0%" stop-color="#f5f5f5" />
      <stop offset="100%" stop-color="#d9d9d9" />
    </radialGradient>
  </defs>
  
  <text x="100" y="30" text-anchor="middle" font-size="14" font-family="sans-serif">樣本空間</text>
  <text x="100" y="48" text-anchor="middle" font-size="14" font-style="italic" font-family="serif">S</text>
  <ellipse cx="100" cy="180" rx="65" ry="110" fill="url(#blobGrad)" stroke="#999" stroke-width="1.5" />
  
  <circle cx="80" cy="110" r="3.5" fill="#111" />
  <text x="90" y="108" font-size="13" font-style="italic" font-family="serif">s₁</text>
  <circle cx="115" cy="130" r="3.5" fill="#111" />
  <circle cx="75" cy="160" r="3.5" fill="#111" />
  <circle cx="105" cy="195" r="3.5" fill="#111" />
  <text x="115" y="198" font-size="13" font-style="italic" font-family="serif">sₖ</text>
  <circle cx="85" cy="240" r="3.5" fill="#111" />
  <circle cx="125" cy="230" r="3.5" fill="#111" />
```

事件
ℰ

A

B

C

機率
P



1
0

*(第 6 頁)*

## 5.2 機率 (Probability)

機率測度 $P$ 的以下性質可由上述公理推導得出：

1. $P[\overline{A}] = 1 - P[A]$                 (5.4)

2. 當事件 $A$ 與 $B$ **非互斥**時：
   

   $$
   P[A \cup B] = P[A] + P[B] - P[A \cap B] \tag{5.5}
   $$

3. 若 $A_1, A_2, \dots, A_m$ 為互斥事件，且包含隨機實驗的所有可能結果，則
   

   $$
   P[A_1] + P[A_2] + \dots + P[A_m] = 1 \tag{5.6}
   $$

*(第 7 頁)*

## 5.2 機率 (Probability)

* 令 $P[B\vert{}A]$ 表示在事件 $A$ 已發生的條件下，事件 $B$ 發生的機率。機率 $P[B\vert{}A]$ 稱為**給定** $A$ **時** $B$ **的條件機率（conditional probability）**。

* $P[B\vert{}A]$ 定義為：
  

  $$
  P[B\vert{}A] = \frac{P[A \cap B]}{P[A]} \tag{5.7}
  $$

* **貝氏定理（Bayes' rule）**

  * 我們可將式 (5.7) 寫為：
    

    $$
    P[A \cap B] = P[B\vert{}A]P[A] \tag{5.8}
    $$

  * 顯然我們也可以寫為：
    

    $$
    P[A \cap B] = P[A\vert{}B]P[B] \tag{5.9}
    $$

  * 由式 (5.8) 與式 (5.9)，只要 $P[A] \ne 0$，我們即可利用以下關係式求得 $P[B\vert{}A]$：
    

    $$
    P[B\vert{}A] = \frac{P[A\vert{}B]P[B]}{P[A]} \tag{5.10}
    $$

*(第 8 頁)*

## 5.2 條件機率 (Conditional Probability)

* 假設條件機率 $P[B\vert{}A]$ 剛好等於事件 $B$ 發生的基本機率，也就是：
  

  $$
  P[B\vert{}A] = P[B] \iff P[A \cap B] = P[A]P[B]
  $$

  
  因此
  

  $$
  P[A\vert{}B] = \frac{P[A \cap B]}{P[B]} = \frac{P[A]P[B]}{P[B]} = P[A] \tag{5.13}
  $$

* 滿足此條件的事件 $A$ 與 $B$ 稱為**統計獨立（statistically independent）**。

*(第 9 頁)*

## 5.2 條件機率 (Conditional Probability)

### 範例 5.1 二元對稱通道 (Binary Symmetric Channel)

* 此通道被稱為離散（discrete）的，因為它設計用來處理離散訊息。

* 此通道為無記憶（memoryless）的，意指任何時間點的通道輸出僅取決於該時間點的通道輸入。

* 此通道為對稱（symmetric）的，這表示傳送符號 0 時接收到符號 1 的機率，與傳送符號 1 時接收到符號 0 的機率相同。

```
<svg viewBox="0 0 460 220" width="80%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <defs>
    <marker id="bscArrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 L 2.5 5 z" fill="#111" />
    </marker>
  </defs>
  
  <line x1="80" y1="50" x2="380" y2="50" stroke="#111" stroke-width="2" />
  <line x1="80" y1="50" x2="235" y2="50" stroke="#111" stroke-width="2" marker-end="url(#bscArrow)" />
```

A₀
A₁
B₀
B₁

1 − p
1 − p
p
p

*(第 10 頁)*

## 5.2 條件機率 (Conditional Probability)

### 範例 5.1 二元對稱通道（續）

* 傳送二元符號 0 與 1 的**事前機率（a priori probabilities）**：
  

  $$
  P[A_0] = p_0, \quad P[A_1] = p_1
  $$

* 錯誤的條件機率：
  

  $$
  P[B_1\vert{}A_0] = P[B_0\vert{}A_1] = p
  $$

* 接收到符號 0 的機率為：
  

  $$
  P[B_0] = P[B_0\vert{}A_0]P[A_0] + P[B_0\vert{}A_1]P[A_1] = (1-p)p_0 + pp_1
  $$

* 接收到符號 1 的機率為：
  

  $$
  P[B_1] = P[B_1\vert{}A_0]P[A_0] + P[B_1\vert{}A_1]P[A_1] = pp_0 + (1-p)p_1
  $$

*(第 11 頁)*

## 5.2 條件機率 (Conditional Probability)

### 範例 5.1 二元對稱通道（續）

* **事後機率（a posteriori probabilities）** $P[A_0\vert{}B_0]$ 與 $P[A_1\vert{}B_1]$：
  

  $$
  P[A_0\vert{}B_0] = \frac{P[B_0\vert{}A_0]P[A_0]}{P[B_0]} = \frac{(1-p)p_0}{(1-p)p_0 + pp_1}
  $$

  $$
  P[A_1\vert{}B_1] = \frac{P[B_1\vert{}A_1]P[A_1]}{P[B_1]} = \frac{(1-p)p_1}{pp_0 + (1-p)p_1}
  $$

*(第 12 頁)*

## 5.3 隨機變數 (Random Variables)

* 我們將隨機變數記為 $X(s)$ 或簡記為 $X$。

  * $X$ 是一個函數，$s$ 是實驗的結果。

  * 隨機變數可以是**離散的（discrete）**或**連續的（continuous）**。

* 考慮隨機變數 $X$ 以及事件 $X \le x$ 的機率。我們將此機率記為 $P[X \le x]$。

* 為了簡化符號，我們寫成：
  

  $$
  F_X(x) = P[X \le x] \tag{5.15}
  $$

* 函數 $F_X(x)$ 稱為隨機變數 $X$ 的**累積分佈函數（cumulative distribution function, cdf）**，或簡稱為**分佈函數（distribution function）**。

* 分佈函數 $F_X(x)$ 具有以下性質：

  1. $0 \le F_X(x) \le 1$

  2. 若 $x_1 < x_2$，則 $F_X(x_1) \le F_X(x_2)$

*(第 13 頁)*

## 5.3 隨機變數 (Random Variables)

```
<svg viewBox="0 0 640 360" width="100%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <defs>
    <marker id="rvArrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#222" />
    </marker>
    <radialGradient id="sGrad" cx="40%" cy="40%" r="60%">
      <stop offset="0%" stop-color="#f7f7f7" />
      <stop offset="100%" stop-color="#d5d5d5" />
    </radialGradient>
  </defs>
```

樣本空間




s₁




sₖ

隨機變數
∞

−∞

機率



1
0

> **註**：同一個隨機實驗可能對應到一個以上的隨機變數。

*(第 14 頁)*

## 5.3 隨機變數 (Random Variables)

* 若分佈函數是連續可微分的，則：
  

  $$
  f_X(x) = \frac{d}{dx} F_X(x) \tag{5.17}
  $$

  * $f_X(x)$ 稱為隨機變數 $X$ 的**機率密度函數（probability density function, pdf）**。

* 事件 $x_1 < X \le x_2$ 的機率等於：
  

  $$
  P[x_1 < X \le x_2] = P[X \le x_2] - P[X \le x_1] = F_X(x_2) - F_X(x_1) = \int_{x_1}^{x_2} f_X(x)\,dx
  $$

  * 令 $x_1 = -\infty$：
    

    $$
    F_X(x) = \int_{-\infty}^{x} f_X(\xi)\,d\xi \tag{5.19}
    $$

* 機率密度函數必須恆為非負函數，且其總面積等於 1。

*(第 15 頁)*

## 5.3 隨機變數 (Random Variables)

### 範例 5.2 均勻分佈 (Uniform Distribution)

$$
f_X(x) = \begin{cases} 0, & x \le a \\ \dfrac{1}{b-a}, & a < x \le b \\ 0, & x > b \end{cases}
$$

$$
F_X(x) = \begin{cases} 0, & x \le a \\ \dfrac{x-a}{b-a}, & a < x \le b \\ 1, & x > b \end{cases}
$$


*(註：原簡報式子最後一行誤植為* $0, x>b$*，其對應圖 (b) 正確顯示為* $1$*)*

```
<svg viewBox="0 0 640 240" width="100%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  
  <g transform="translate(20, 10)">
    <line x1="50" y1="180" x2="280" y2="180" stroke="#111" stroke-width="1.8" />
    <line x1="50" y1="180" x2="50" y2="20" stroke="#111" stroke-width="1.8" />
    <text x="15" y="32" font-size="15" font-style="italic" font-family="serif">f<tspan dy="4" font-size="11">X</tspan><tspan dy="-4">(x)</tspan></text>
    <text x="285" y="185" font-size="15" font-style="italic" font-family="serif">x</text>
    <text x="45" y="200" font-size="14" font-family="sans-serif">0</text>
    
    <line x1="50" y1="75" x2="115" y2="75" stroke="#333" stroke-width="1.2" stroke-dasharray="6,4" />
    <text x="25" y="70" text-anchor="middle" font-size="13" font-family="serif">1</text>
    <line x1="10" y1="75" x2="40" y2="75" stroke="#111" stroke-width="1.2" />
    <text x="25" y="90" text-anchor="middle" font-size="13" font-style="italic" font-family="serif">b − a</text>
    
    <polyline points="115,180 115,75 235,75 235,180" fill="none" stroke="#111" stroke-width="2.5" />
    <text x="115" y="200" text-anchor="middle" font-size="15" font-style="italic" font-family="serif">a</text>
    <text x="235" y="200" text-anchor="middle" font-size="15" font-style="italic" font-family="serif">b</text>
    <text x="165" y="222" text-anchor="middle" font-size="14" font-family="serif">(a)</text>
  </g>
```

*(第 16 頁)*

## 5.3 隨機變數 (Random Variables)

### 多個隨機變數 (Several Random Variables)

* 考慮兩個隨機變數 $X$ 與 $Y$。我們定義**聯合分佈函數（joint distribution function）** $F_{X,Y}(x,y)$ 為隨機變數 $X$ 小於或等於指定值 $x$，且隨機變數 $Y$ 小於或等於指定值 $y$ 的機率：
  

  $$
  F_{X,Y}(x,y) = P[X \le x, Y \le y] \tag{5.23}
  $$

* 假設聯合分佈函數 $F_{X,Y}(x,y)$ 處處連續，且偏導數
  

  $$
  f_{X,Y}(x,y) = \frac{\partial^2 F_{X,Y}(x,y)}{\partial x \partial y} \tag{5.24}
  $$

  
  處處存在且連續。我們稱函數 $f_{X,Y}(x,y)$ 為隨機變數 $X$ 與 $Y$ 的**聯合機率密度函數（joint probability density function）**。

*(第 17 頁)*

## 5.3 隨機變數 (Random Variables)

### 多個隨機變數 (Several Random Variables)

* 聯合分佈函數 $F_{X,Y}(x,y)$ 對 $x$ 與 $y$ 兩者皆為單調非遞減函數（monotone-nondecreasing function）。
  

  $$
  \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} f_{X,Y}(\xi, \eta)\,d\xi\,d\eta = 1
  $$

* **邊際密度（Marginal density）** $f_X(x)$：
  

  $$
  F_X(x) = \int_{-\infty}^{\infty}\int_{-\infty}^{x} f_{X,Y}(\xi, \eta)\,d\xi\,d\eta \longrightarrow f_X(x) = \int_{-\infty}^{\infty} f_{X,Y}(x, \eta)\,d\eta \tag{5.27}
  $$

* 假設 $X$ 與 $Y$ 為兩個具有聯合機率密度函數 $f_{X,Y}(x,y)$ 的連續隨機變數。在給定 $X=x$ 的條件下，$Y$ 的條件機率密度函數（conditional probability density function）定義為：
  

  $$
  f_Y(y|x) = \frac{f_{X,Y}(x,y)}{f_X(x)} \tag{5.28}
  $$

*(第 18 頁)*

## 5.3 隨機變數 (Random Variables)

### 多個隨機變數 (Several Random Variables)

* 若隨機變數 $X$ 與 $Y$ 為**統計獨立（statistically independent）**，則知道 $X$ 的結果完全不會影響 $Y$ 的分佈：
  

  $$
  f_Y(y|x) = f_Y(y) \xrightarrow{\text{由 (5.28)}} f_{X,Y}(x,y) = f_X(x)f_Y(y) \tag{5.32}
  $$

  $$
  \Downarrow
  $$

  $$
  P[X \in A, Y \in B] = P[X \in A]P[Y \in B] \tag{5.33}
  $$

*(第 19 頁)*

## 5.3 隨機變數 (Random Variables)

### 範例 5.3 二項隨機變數 (Binomial Random Variable)

* 考慮一系列投擲硬幣的實驗，其中出現正面的機率為 $p$，並令 $X_n$ 為代表第 $n$ 次投擲結果的伯努利隨機變數（Bernoulli random variable）。

* 令 $Y$ 為投擲 $N$ 次硬幣中出現正面的次數：
  

  $$
  Y = \sum_{n=1}^{N} X_n
  $$

  $$
  P[Y = y] = \binom{N}{y} p^y (1-p)^{N-y}, \qquad \binom{N}{y} = \frac{N!}{y!(N-y)!}
  $$

```
<svg viewBox="0 0 600 320" width="90%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  
  <line x1="75" y1="260" x2="565" y2="260" stroke="#222" stroke-width="1.5" />
  <line x1="75" y1="260" x2="75" y2="25" stroke="#222" stroke-width="1.5" />
  
  <text x="20" y="145" text-anchor="middle" font-size="13" font-family="sans-serif" transform="rotate(-90, 20, 145)">二項機率 P_Y(y)</text>
  <g font-size="12" font-family="sans-serif" text-anchor="end">
    <line x1="68" y1="260" x2="75" y2="260" stroke="#222" /><text x="63" y="264">0.00</text>
    <line x1="68" y1="237" x2="75" y2="237" stroke="#222" /><text x="63" y="241">0.02</text>
    <line x1="68" y1="214" x2="75" y2="214" stroke="#222" /><text x="63" y="218">0.04</text>
    <line x1="68" y1="191" x2="75" y2="191" stroke="#222" /><text x="63" y="195">0.06</text>
    <line x1="68" y1="168" x2="75" y2="168" stroke="#222" /><text x="63" y="172">0.08</text>
    <line x1="68" y1="145" x2="75" y2="145" stroke="#222" /><text x="63" y="149">0.10</text>
    <line x1="68" y1="122" x2="75" y2="122" stroke="#222" /><text x="63" y="126">0.12</text>
    <line x1="68" y1="99" x2="75" y2="99" stroke="#222" /><text x="63" y="103">0.14</text>
    <line x1="68" y1="76" x2="75" y2="76" stroke="#222" /><text x="63" y="80">0.16</text>
    <line x1="68" y1="53" x2="75" y2="53" stroke="#222" /><text x="63" y="57">0.18</text>
    <line x1="68" y1="30" x2="75" y2="30" stroke="#222" /><text x="63" y="34">0.20</text>
  </g>
  
  <text x="320" y="305" text-anchor="middle" font-size="13" font-family="sans-serif">隨機變數 <tspan font-style="italic" font-family="serif">Y</tspan></text>
  <g font-size="12" font-family="sans-serif" text-anchor="middle">
    <text x="75" y="280">0</text>
    <text x="123" y="280">2</text>
    <text x="171" y="280">4</text>
    <text x="219" y="280">6</text>
    <text x="267" y="280">8</text>
    <text x="315" y="280">10</text>
    <text x="363" y="280">12</text>
    <text x="411" y="280">14</text>
    <text x="459" y="280">16</text>
    <text x="507" y="280">18</text>
    <text x="555" y="280">20</text>
  </g>
  
  <g stroke="#111" stroke-width="1.8" fill="#fff">
    
    <circle cx="75" cy="260" r="3.5" />
    <circle cx="99" cy="260" r="3.5" />
    <circle cx="123" cy="260" r="3.5" />
    <circle cx="147" cy="259" r="3.5" />
    
    <line x1="171" y1="260" x2="171" y2="255" /><circle cx="171" cy="255" r="3.5" />
    
    <line x1="195" y1="260" x2="195" y2="243" /><circle cx="195" cy="243" r="3.5" />
    
    <line x1="219" y1="260" x2="219" y2="217" /><circle cx="219" cy="217" r="3.5" />
    
    <line x1="243" y1="260" x2="243" y2="175" /><circle cx="243" cy="175" r="3.5" />
    
    <line x1="267" y1="260" x2="267" y2="122" /><circle cx="267" cy="122" r="3.5" />
    
    <line x1="291" y1="260" x2="291" y2="76" /><circle cx="291" cy="76" r="3.5" />
    
    <line x1="315" y1="260" x2="315" y2="57" /><circle cx="315" cy="57" r="3.5" />
    
    <line x1="339" y1="260" x2="339" y2="76" /><circle cx="339" cy="76" r="3.5" />
    
    <line x1="363" y1="260" x2="363" y2="122" /><circle cx="363" cy="122" r="3.5" />
    
    <line x1="387" y1="260" x2="387" y2="175" /><circle cx="387" cy="175" r="3.5" />
    
    <line x1="411" y1="260" x2="411" y2="217" /><circle cx="411" cy="217" r="3.5" />
    
    <line x1="435" y1="260" x2="435" y2="243" /><circle cx="435" cy="243" r="3.5" />
    
    <line x1="459" y1="260" x2="459" y2="255" /><circle cx="459" cy="255" r="3.5" />
    
    <circle cx="483" cy="259" r="3.5" />
    <circle cx="507" cy="260" r="3.5" />
    <circle cx="531" cy="260" r="3.5" />
    <circle cx="555" cy="260" r="3.5" />
  </g>
</svg>
```

*(第 20 頁)*

## 5.4 統計平均 (Statistical Averages)

* 隨機變數 $X$ 的期望值（expected value）**或**平均值（mean）定義為：
  

  $$
  \mu_X = E[X] = \int_{-\infty}^{\infty} x f_X(x)\,dx \tag{5.36}
  $$

* **隨機變數的函數（Function of a Random Variable）**

  * 令 $X$ 表示一個隨機變數，且令 $g(X)$ 表示定義在實數線上的實值函數。我們記作：
    

    $$
    Y = g(X) \tag{5.37}
    $$

  * 求隨機變數 $Y$ 的期望值：
    

    $$
    E[Y] = \int_{-\infty}^{\infty} y f_Y(y)\,dy \implies E[g(X)] = \int_{-\infty}^{\infty} g(x) f_X(x)\,dx \tag{5.38}
    $$

*(第 21 頁)*

## 5.4 統計平均 (Statistical Averages)

### 範例 5.4 餘弦隨機變數 (Cosinusoidal Random Variable)

* 令 $Y = g(X) = \cos(X)$

* $X$ 是一個均勻分佈在區間 $(-\pi, \pi)$ 的隨機變數：
  

  $$
  f_X(x) = \begin{cases} \dfrac{1}{2\pi}, & -\pi < x < \pi \\ 0, & \text{其他 (otherwise)} \end{cases}
  $$

* 則：
  

  $$
  E[Y] = \int_{-\pi}^{\pi} (\cos x)\left(\frac{1}{2\pi}\right) dx = \left. \frac{1}{2\pi}\sin x \right|_{x=-\pi}^{\pi} = 0
  $$

*(第 22 頁)*

## 5.4 統計平均 (Statistical Averages)

### 動差 (Moments)

* 對於 $g(X) = X^n$ 的特例，我們得到隨機變數 $X$ 之機率分佈的**第** $n$ **階動差（**$n$**th moment）**，即：
  

  $$
  E[X^n] = \int_{-\infty}^{\infty} x^n f_X(x)\,dx \tag{5.39}
  $$

* $X$ 的**均方值（mean-square value）**：
  

  $$
  E[X^2] = \int_{-\infty}^{\infty} x^2 f_X(x)\,dx \tag{5.40}
  $$

* 第 $n$ 階中心動差（$n$th central moment）為：
  

  $$
  E[(X - \mu_X)^n] = \int_{-\infty}^{\infty} (x - \mu_X)^n f_X(x)\,dx \tag{5.41}
  $$

*(第 23 頁)*

## 5.4 統計平均 (Statistical Averages)

* 當 $n=2$ 時，第二階中心動差稱為隨機變數 $X$ 的**變異數（variance）**，寫作：
  

  $$
  \mathrm{Var}[X] = E[(X - \mu_X)^2] = \int_{-\infty}^{\infty} (x - \mu_X)^2 f_X(x)\,dx \tag{5.42}
  $$

* 隨機變數 $X$ 的變異數通常記作 $\sigma_X^2$。

* 變異數的平方根稱為隨機變數 $X$ 的**標準差（standard deviation）**。
  

  $$
  \begin{aligned}
  \sigma_X^2 = \mathrm{Var}[X] &= E[(X - \mu_X)^2] \\
  &= E[X^2 - 2\mu_X X + \mu_X^2] \\
  &= E[X^2] - 2\mu_X E[X] + \mu_X^2 \\
  &= E[X^2] - \mu_X^2
  \end{aligned} \tag{5.44}
  $$

*(第 24 頁)*

## 5.4 統計平均 (Statistical Averages)

* **特徵函數（Characteristic function）** $\phi_X(\nu)$ 定義為複數指數函數 $\exp(j\nu X)$ 的期望值，如下所示：
  

  $$
  \psi_X(j\nu) = E[\exp(j\nu X)] = \int_{-\infty}^{\infty} f_X(x)\exp(j\nu x)\,dx \tag{5.45}
  $$

* 換句話說，特徵函數 $\phi_X(\nu)$ 是機率密度函數 $f_X(x)$ 的傅立葉轉換。

* 類比於反傅立葉轉換：
  

  $$
  f_X(x) = \frac{1}{2\pi}\int_{-\infty}^{\infty} \psi_X(j\nu)\exp(-j\nu x)\,d\nu \tag{5.46}
  $$

*(第 25 頁)*

## 5.4 統計平均 (Statistical Averages)

### 特徵函數 (Characteristic functions)

* 第一階動差（平均值）可由下式求得：
  

  $$
  E(X) = m_x = \left. -j \frac{d\psi(j\nu)}{d\nu} \right|_{\nu=0}
  $$

* 由於微分過程可以重複進行，第 $n$ 階動差可由下式計算：
  

  $$
  E(X^n) = \left. (-j)^n \frac{d^n \psi(j\nu)}{d\nu^n} \right|_{\nu=0}
  $$

*(第 26 頁)*

## 5.4 統計平均 (Statistical Averages)

### 特徵函數 (Characteristic functions)

* 決定一組統計獨立隨機變數之和的 PDF：
  

  $$
  \begin{aligned}
  Y = \sum_{i=1}^{n} X_i \implies \psi_Y(j\nu) &= E(e^{j\nu Y}) = E\left[\exp\left(j\nu \sum_{i=1}^{n} X_i\right)\right] \\
  &= E\left[\prod_{i=1}^{n} (e^{j\nu X_i})\right] \\
  &= \int_{-\infty}^{\infty} \cdots \int_{-\infty}^{\infty} \left(\prod_{i=1}^{n} e^{j\nu x_i}\right) f_{X_1, X_2, \dots, X_n}(x_1, x_2, \dots, x_n)\,dx_1 dx_2 \dots dx_n
  \end{aligned}
  $$

* 由於這些隨機變數為統計獨立：
  

  $$
  f_{X_1, X_2, \dots, X_n}(x_1, x_2, \dots, x_n) = f_{X_1}(x_1) f_{X_2}(x_2) \cdots f_{X_n}(x_n) \implies \psi_Y(j\nu) = \prod_{i=1}^{n} \psi_{X_i}(j\nu)
  $$

* 若 $X_i$ 為 **iid（獨立且同分佈，independent and identically distributed）**：
  

  $$
  \psi_Y(j\nu) = [\psi_X(j\nu)]^n
  $$

*(第 27 頁)*

## 5.4 統計平均 (Statistical Averages)

### 特徵函數 (Characteristic functions)

* $Y$ 的 PDF 可由 $\psi_Y(j\nu)$ 的反傅立葉轉換決定。

* 由於 $n$ 個統計獨立隨機變數之和的特徵函數等於各別隨機變數之特徵函數的乘積，因此在轉換域（transform domain）中，$Y$ 的 PDF 等於各 $X_i$ 之 PDF 的 $n$ **重摺積（**$n$**-fold convolution）**。

* 通常在決定 $Y$ 的 PDF 時，執行 $n$ 重摺積比使用特徵函數法更為困難。

*(第 28 頁)*

## 5.4 統計平均 (Statistical Averages)

### 範例 5.5 高斯隨機變數 (Gaussian Random Variable)

* 此類高斯隨機變數的機率密度函數定義為：
  

  $$
  f_X(x) = \frac{1}{\sqrt{2\pi}\sigma_X} \exp\left(-\frac{(x-\mu_X)^2}{2\sigma_X^2}\right), \qquad -\infty < x < \infty
  $$

* 平均值為 $m_x$、變異數為 $\sigma^2$ 之高斯隨機變數的特徵函數為（習題 5.1）：
  

  $$
  \psi(j\nu) = \int_{-\infty}^{\infty} e^{j\nu x} \left[\frac{1}{\sqrt{2\pi}\sigma} e^{-(x-m_x)^2 / 2\sigma^2}\right] dx = e^{j\nu m_x - (1/2)\nu^2 \sigma^2}
  $$

* 可以證明，高斯隨機變數的中心動差為：
  

  $$
  E[(X - m_x)^k] = \mu_k = \begin{cases} 1 \cdot 3 \cdots (k-1)\sigma^k & (\text{偶數 } k) \\ 0 & (\text{奇數 } k) \end{cases}
  $$

*(第 29 頁)*

## 5.4 統計平均 (Statistical Averages)

### 範例 5.5 高斯隨機變數（續）

* $n$ 個統計獨立高斯隨機變數的和仍然是一個高斯隨機變數。

* 證明：
  

  $$
  Y = \sum_{i=1}^{n} X_i
  $$

  $$
  \psi_Y(j\nu) = \prod_{i=1}^{n} \psi_{X_i}(j\nu) = \prod_{i=1}^{n} e^{j\nu m_i - \nu^2 \sigma_i^2 / 2} = e^{j\nu m_y - \nu^2 \sigma_y^2 / 2}
  $$

  
  其中 $m_y = \sum_{i=1}^{n} m_i$ 且 $\sigma_y^2 = \sum_{i=1}^{n} \sigma_i^2$。

* 因此，$Y$ 服從平均值為 $m_y$、變異數為 $\sigma_y^2$ 的高斯分佈。

*(第 30 頁)*

## 5.4 統計平均 (Statistical Averages)

### 聯合動差 (Joint Moments)

* 接著考慮一對隨機變數 $X$ 與 $Y$。在此情況下，一組重要的統計平均是**聯合動差（joint moments）**，即 $X^i Y^k$ 的期望值，其中 $i$ 與 $k$ 可為任意正整數。因此我們可寫作：
  

  $$
  E[X^i Y^k] = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} x^i y^k f_{X,Y}(x,y)\,dx\,dy \tag{5.51}
  $$

* 一個特別重要的聯合動差是定義為 $E[XY]$ 的**相關（correlation）**，對應於 $i=k=1$。

* $X$ 與 $Y$ 的**共變異數（Covariance）**：
  

  $$
  \mathrm{Cov}[XY] = E[(X - E[X])(Y - E[Y])] = E[XY] - \mu_X \mu_Y \tag{5.53}
  $$

*(第 31 頁)*

## 5.4 統計平均 (Statistical Averages)

* $X$ 與 $Y$ 的**相關係數（Correlation coefficient）**：
  

  $$
  \rho = \frac{\mathrm{Cov}[XY]}{\sigma_X \sigma_Y} \tag{5.54}
  $$

  * $\sigma_X^2$ 與 $\sigma_Y^2$ 分別表示 $X$ 與 $Y$ 的變異數。（註：原簡報文字寫作 $\sigma_X$ and $\sigma_Y$ denote the variances of $X$ and $Y$，實際上 $\sigma_X, \sigma_Y$ 為標準差）

* 我們稱 $X$ 與 $Y$ 為**不相關（uncorrelated）**，若且唯若 $\mathrm{Cov}[XY] = 0$。

* 注意：若 $X$ 與 $Y$ 為統計獨立，則它們必為不相關。

  * 上述敘述的逆命題不一定成立。

* 我們稱 $X$ 與 $Y$ 為**正交（orthogonal）**，若且唯若 $E[XY] = 0$。

*(第 32 頁)*

## 5.4 統計平均 (Statistical Averages)

### 範例 5.6 伯努利隨機變數的動差 (Moments of a Bernoulli Random Variable)

* 考慮正面機率為 $p$ 的擲硬幣實驗。令 $X$ 為一個隨機變數，若結果為反面則取值 0，若為正面則取值 1。我們稱 $X$ 為**伯努利隨機變數（Bernoulli random variable）**。
  

  $$
  P(X=x) = \begin{cases} 1-p, & x=0 \\ p, & x=1 \\ 0, & \text{其他} \end{cases}
  $$

  $$
  E[X] = \sum_{k=0}^{1} k P(X=k) = 0 \cdot (1-p) + 1 \cdot p = p
  $$

  $$
  E[X_j X_k] = \begin{cases} E[X_j]E[X_k], & j \ne k \\ E[X_j^2], & j = k \end{cases} = \begin{cases} p^2, & j \ne k \\ p, & j = k \end{cases}
  $$

  
  其中 $E[X_j^2] = \sum_{k=0}^{1} k^2 P[X=k]$。
  

  $$
  \sigma_X^2 = \sum_{k=0}^{1} (k - \mu_X)^2 P[X=k] = (0 - p)^2(1-p) + (1 - p)^2 p = p(1-p)
  $$

*(第 33 頁)*

## 5.5 隨機過程 (Random Processes)

**樣本函數的集合（An ensemble of sample functions）。**

```
<svg viewBox="0 0 680 380" width="100%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <defs>
    <marker id="ensArrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#111" />
    </marker>
  </defs>
```

s₁
s₂
⋮
sₙ

⋮
⋮
⋮

對於固定的時間點 $t_k$，$\{x_1(t_k), x_2(t_k), \dots, x_n(t_k)\} = \{X(t_k, s_1), X(t_k, s_2), \dots, X(t_k, s_n)\}$ 構成一個隨機變數。

*(第 34 頁)*

## 5.5 隨機過程 (Random Processes)

* 在任何給定的時間點，隨機過程（stochastic process）的數值是一個以參數 $t$ 為索引的隨機變數。我們將此類過程記作 $X(t)$。

* 一般而言，參數 $t$ 是連續的，而 $X$ 則可能是連續的或離散的，取決於產生該隨機過程之訊源的特性。

* 由單一電阻器或單一資訊源產生的雜訊電壓代表隨機過程的單一次實現（realization），這稱為**樣本函數（sample function）**。

*(第 35 頁)*

## 5.5 隨機過程 (Random Processes)

* 所有可能樣本函數的集合構成了一個樣本函數的**集合（ensemble）**，或者等價地說，即為隨機過程 $X(t)$。

* 一般而言，集合中樣本函數的數量被假設為極其龐大；通常是無限多個。

* 將隨機過程 $X(t)$ 定義為樣本函數的集合後，我們可以考慮該過程在任意一組時間點 $t_1 > t_2 > t_3 > \dots > t_n$ 的數值，其中 $n$ 為任意正整數。

* 一般而言，隨機變數 $X_{t_i} \equiv X(t_i)$，$i = 1, 2, \dots, n$ 的統計特性由其聯合 PDF $f_X(x_{t_1}, x_{t_2}, \dots, x_{t_n})$ 所描述。

*(第 36 頁)*

## 5.5 隨機過程 (Random Processes)

### 穩態隨機過程 (Stationary stochastic processes)

* 考慮另一組 $n$ 個隨機變數 $X_{t_i + t} \equiv X(t_i + t)$，$i = 1, 2, \dots, n$，其中 $t$ 為任意時間平移。這些隨機變數的特徵由聯合 PDF $f_X(x_{t_1+t}, x_{t_2+t}, \dots, x_{t_n+t})$ 描述。

* 隨機變數 $X_{t_i}$ 與 $X_{t_i+t}$ ($i = 1, 2, \dots, n$) 的聯合 PDF 可能相同，也可能不同。當它們相同時，即對於所有的 $t$ 與所有的 $n$ 皆滿足：
  

  $$
  f_X(x_{t_1}, x_{t_2}, \dots, x_{t_n}) = f_X(x_{t_1+t}, x_{t_2+t}, \dots, x_{t_n+t})
  $$

  
  則稱此過程為**嚴格意義下的穩態（stationary in the strict sense, SSS）**。

* 當聯合 PDF 不同時，該隨機過程為**非穩態的（non-stationary）**。

*(第 37 頁)*

## 5.5 隨機過程 (Random Processes)

* 隨機過程的平均值稱為**集合平均（ensemble averages）**。

* 隨機變數 $X_{t_i}$ 的第 $n$ 階動差定義為：
  

  $$
  E(X_{t_i}^n) = \int_{-\infty}^{\infty} x_{t_i}^n f_X(x_{t_i})\,dx_{t_i}
  $$

* 一般而言，若 $X_{t_i}$ 的 PDF 與時間點 $t_i$ 有關，則第 $n$ 階動差的數值也將取決於時間點 $t_i$。

* 當過程為穩態時，對於所有的 $t$ 皆有 $f_X(x_{t_i+t}) = f_X(x_{t_i})$。

* 因此，PDF 與時間無關，進而第 $n$ 階動差也與時間無關。

*(第 38 頁)*

## 5.5 隨機過程 (Random Processes)

* 兩個隨機變數：$X_{t_i} \equiv X(t_i)$，$i = 1, 2$。

* 其相關性由聯合動差衡量：
  

  $$
  E(X_{t_1} X_{t_2}) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} x_{t_1} x_{t_2} f_X(x_{t_1}, x_{t_2})\,dx_{t_1}\,dx_{t_2}
  $$

* 由於此聯合動差取決於時間點 $t_1$ 與 $t_2$，故記作 $R_X(t_1, t_2)$。

* $R_X(t_1, t_2)$ 稱為隨機過程的**自相關函數（auto-correlation function）**。

* 對於穩態隨機過程，該聯合動差為：
  

  $$
  E(X_{t_1} X_{t_2}) = R_X(t_1, t_2) = R_X(t_1 - t_2) = R_X(\tau)
  $$

* $R_X(-\tau) = E(X_{t_1} X_{t_1+\tau}) = E(X_{t_1+\tau} X_{t_1}) = E(X_{t_1} X_{t_1-\tau}) = R_X(\tau)$

* 過程 $X(t)$ 的平均功率（Average power）：$R_X(0) = E(X_t^2)$。

*(第 39 頁)*

## 5.5 隨機過程 (Random Processes)

### 廣義穩態 (Wide-sense stationary, WSS)

* 廣義穩態過程（wide-sense stationary process）具有以下性質：過程的平均值與時間無關（為一常數），且自相關函數滿足條件 $R_X(t_1, t_2) = R_X(t_1 - t_2)$。

* 廣義穩態是比嚴格穩態更寬鬆的條件。

*(第 40 頁)*

## 5.5 隨機過程 (Random Processes)

### 自共變異數函數 (Auto-covariance function)

* 隨機過程的自共變異數函數（auto-covariance function）定義為：
  

  $$
  \begin{aligned}
  \mathrm{Cov}(X_{t_1}, X_{t_2}) &= E\{[X_{t_1} - m(t_1)][X_{t_2} - m(t_2)]\} \\
  &= R_X(t_1, t_2) - m(t_1)m(t_2)
  \end{aligned}
  $$

* 當過程為穩態時，自共變異數函數簡化為：
  

  $$
  \mathrm{Cov}(X_{t_1}, X_{t_2}) = C_X(t_1 - t_2) = C_X(\tau) = R_X(\tau) - m^2
  $$

* 對於**高斯隨機過程（Gaussian random process）**，高階動差皆可用第一階與第二階動差來表示。因此，高斯隨機過程完全由其前兩階動差所決定。

*(第 41 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

* 考慮一個隨機過程 $X(t)$。我們定義過程 $X(t)$ 的平均值為在某個時間 $t$ 觀察該過程所得隨機變數的期望值，如下所示：
  

  $$
  \mu_X(t) = E[X(t)] = \int_{-\infty}^{\infty} x f_{X(t)}(x)\,dx \tag{5.57}
  $$

* 若 $X(t)$ 的分佈函數（以及密度函數）不隨時間變化，則稱此隨機過程為**一階穩態（stationary to first order）**：
  

  $$
  f_{X(t_1)}(x) = f_{X(t_2)}(x) \quad \text{對所有 } t_1 \text{ 與 } t_2 \implies \mu_X(t) = \mu_X \quad \text{對所有 } t \tag{5.59}
  $$

* 該隨機過程的平均值為常數。

* 此類過程的變異數也為常數。

*(第 42 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

* 我們定義過程 $X(t)$ 的自相關函數（autocorrelation function）為兩個隨機變數 $X(t_1)$ 與 $X(t_2)$ 乘積的期望值：
  

  $$
  R_X(t_1, t_2) = E[X(t_1)X(t_2)] = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} x_1 x_2 f_{X(t_1)X(t_2)}(x_1, x_2)\,dx_1\,dx_2 \tag{5.60}
  $$

* 若聯合分佈 $f_{X(t_1)X(t_2)}(x_1, x_2)$ 僅取決於觀察時間 $t_1$ 與 $t_2$ 之間的差值，則稱隨機過程 $X(t)$ 為**二階穩態（stationary to second order）**：
  

  $$
  R_X(t_1, t_2) = R_X(t_2 - t_1) \quad \text{對所有 } t_1 \text{ 與 } t_2 \tag{5.61}
  $$

* 穩態隨機過程 $X(t)$ 的自共變異數函數（autocovariance function）寫作：
  

  $$
  C_X(t_1, t_2) = E[(X(t_1) - \mu_X)(X(t_2) - \mu_X)] = R_X(t_2 - t_1) - \mu_X^2 \tag{5.62}
  $$

*(第 43 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

* 為了符號上的便利，我們將穩態過程 $X(t)$ 的自相關函數重新定義為：
  

  $$
  R_X(\tau) = E[X(t+\tau)X(t)] \quad \text{對所有 } t \tag{5.63}
  $$

* 此自相關函數具有幾項重要性質：

  1. $R_X(0) = E[X^2(t)]$         (5.64)

  2. $R_X(\tau) = R_X(-\tau)$         (5.65)

  3. $|R_X(\tau)| \le R_X(0)$         (5.67)

* 式 (5.64) 的證明可將 $\tau = 0$ 代入式 (5.63) 直接獲得。

*(第 44 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

* **式 (5.65) 的證明**：
  

  $$
  R_X(\tau) = E[X(t+\tau)X(t)] = E[X(t)X(t+\tau)] = R_X(-\tau)
  $$

* **式 (5.67) 的證明**：
  

  $$
  \begin{aligned}
  &E[(X(t+\tau) \pm X(t))^2] \ge 0 \\
  \implies\ &E[X^2(t+\tau)] \pm 2E[X(t+\tau)X(t)] + E[X^2(t)] \ge 0 \\
  \implies\ &2R_X(0) \pm 2R_X(\tau) \ge 0 \\
  \implies\ &-R_X(0) \le R_X(\tau) \le R_X(0) \\
  \implies\ &|R_X(\tau)| \le R_X(0)
  \end{aligned}
  $$

*(第 45 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

* 自相關函數 $R_X(\tau)$ 的物理意義在於，它提供了一種方法來描述在相隔 $\tau$ 秒觀察隨機過程 $X(t)$ 所得到的兩個隨機變數之間的「相互依賴性（interdependence）」。

```
<svg viewBox="0 0 600 220" width="90%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <defs>
    <marker id="rArrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#111" />
    </marker>
  </defs>
  
  <line x1="20" y1="185" x2="570" y2="185" stroke="#111" stroke-width="1.5" />
  <line x1="290" y1="185" x2="290" y2="20" stroke="#111" stroke-width="1.5" />
  <text x="242" y="34" font-size="16" font-style="italic" font-family="serif">R<tspan dy="4" font-size="11">X</tspan><tspan dy="-4">(τ)</tspan></text>
  <text x="580" y="190" font-size="16" font-style="italic" font-family="serif">τ</text>
  <text x="290" y="206" text-anchor="middle" font-size="15" font-family="sans-serif">0</text>
```

緩慢變動的隨機過程

快速變動的隨機過程


*(第 46 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

### 範例 5.7 具隨機相位的正弦訊號 (Sinusoidal Signal with Random Phase)

* 考慮一個具有隨機相位的正弦訊號：
  

  $$
  X(t) = A \cos(2\pi f_c t + \Theta)
  $$

  $$
  f_\Theta(\theta) = \begin{cases} \dfrac{1}{2\pi}, & -\pi \le \theta \le \pi \\ 0, & \text{其他 (elsewhere)} \end{cases}
  $$

* 自相關函數為：
  

  $$
  \begin{aligned}
  R_X(\tau) &= E[X(t+\tau)X(t)] \\
  &= E\left[\frac{A^2}{2}\cos(4\pi f_c t + 2\pi f_c \tau + 2\Theta)\right] + \frac{A^2}{2}E[\cos(2\pi f_c \tau)] \\
  &= \frac{A^2}{2}\int_{-\pi}^{\pi} \frac{1}{2\pi}\cos(4\pi f_c t + 2\pi f_c \tau + 2\theta)\,d\theta + \frac{A^2}{2}\cos(2\pi f_c \tau) \\
  &= \frac{A^2}{2}\cos(2\pi f_c \tau)
  \end{aligned}
  $$

```
<svg viewBox="0 0 460 160" width="70%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <line x1="30" y1="90" x2="430" y2="90" stroke="#111" stroke-width="1.3" />
  <line x1="230" y1="145" x2="230" y2="15" stroke="#111" stroke-width="1.3" />
  <text x="185" y="28" font-size="14" font-style="italic" font-family="serif">R<tspan dy="3" font-size="10">X</tspan><tspan dy="-3">(τ)</tspan></text>
  <text x="435" y="94" font-size="14" font-style="italic" font-family="serif">τ</text>
  <text x="236" y="106" font-size="12" font-family="sans-serif">0</text>
  <text x="200" y="45" font-size="13" font-family="serif"><tspan font-style="italic">A</tspan>²/2</text>
  <text x="310" y="108" text-anchor="middle" font-size="13" font-family="serif">1/<tspan font-style="italic">f</tspan><tspan dy="3" font-size="10">c</tspan></text>
  
  <path d="M 70 50 C 90 50, 90 130, 110 130 C 130 130, 130 50, 150 50 C 170 50, 170 130, 190 130 C 210 130, 210 50, 230 50 C 250 50, 250 130, 270 130 C 290 130, 290 50, 310 50 C 330 50, 330 130, 350 130 C 370 130, 370 50, 390 50" fill="none" stroke="#111" stroke-width="2" />
</svg>
```

*(第 47 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

### 聯合隨機過程的平均 (Averages for joint stochastic processes)

* 令 $X(t)$ 與 $Y(t)$ 表示兩個隨機過程，且令 $X_{t_i} \equiv X(t_i)$，$i = 1, 2, \dots, n$，$Y_{t'_j} \equiv Y(t'_j)$，$j = 1, 2, \dots, m$ 分別代表時間點 $t_1 > t_2 > t_3 > \dots > t_n$ 與 $t'_1 > t'_2 > t'_3 > \dots > t'_m$ 上的隨機變數。這兩個過程的統計特性由其聯合 PDF 描述：
  

  $$
  f_{XY}(x_{t_1}, x_{t_2}, \dots, x_{t_n}, y_{t'_1}, y_{t'_2}, \dots, y_{t'_m})
  $$

* $X(t)$ 與 $Y(t)$ 的互相關函數（cross-correlation function）記作 $R_{xy}(t_1, t_2)$，定義為聯合動差：
  

  $$
  R_{xy}(t_1, t_2) = E(X_{t_1} Y_{t_2}) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} x_{t_1} y_{t_2} f_{XY}(x_{t_1}, y_{t_2})\,dx_{t_1}\,dy_{t_2}
  $$

* 互共變異數（cross-covariance）為：
  

  $$
  \mathrm{Cov}(X_{t_1}, Y_{t_2}) = R_{xy}(t_1, t_2) - m_x(t_1)m_y(t_2)
  $$

*(第 48 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

### 聯合隨機過程的平均 (Averages for joint stochastic processes)

* 當這些過程為聯合且個別穩態時，我們有 $R_{xy}(t_1, t_2) = R_{xy}(t_1 - t_2)$，且 $\mu_{xy}(t_1, t_2) = \mu_{xy}(t_1 - t_2)$：
  

  $$
  R_{xy}(-\tau) = E(X_{t_1} Y_{t_1+\tau}) = E(X_{t_1-\tau} Y_{t_1}) = E(Y_{t_1} X_{t_1-\tau}) = R_{yx}(\tau)
  $$

* 隨機過程 $X(t)$ 與 $Y(t)$ 稱為**統計獨立（statistically independent）**，若且唯若對於所有 $t_i$ 與 $t'_j$ 的選擇及所有正整數 $n$ 與 $m$，皆滿足：
  

  $$
  f_{XY}(x_{t_1}, x_{t_2}, \dots, x_{t_n}, y_{t'_1}, y_{t'_2}, \dots, y_{t'_m}) = f_X(x_{t_1}, x_{t_2}, \dots, x_{t_n}) f_Y(y_{t'_1}, y_{t'_2}, \dots, y_{t'_m})
  $$

* 這些過程稱為**不相關（uncorrelated）**，若：
  

  $$
  R_{xy}(t_1, t_2) = E(X_{t_1})E(Y_{t_2}) \implies \mathrm{Cov}(X_{t_1}, Y_{t_2}) = 0
  $$

*(第 49 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

### 範例 5.9 正交調變過程 (Quadrature-Modulated Processes)

* 考慮一對正交調變過程 $X_1(t)$ 與 $X_2(t)$：
  

  $$
  X_1(t) = X(t)\cos(2\pi f_c t + \Theta)
  $$

  $$
  X_2(t) = X(t)\sin(2\pi f_c t + \Theta)
  $$

* 互相關函數為：
  

  $$
  \begin{aligned}
  R_{12}(\tau) &= E[X_1(t)X_2(t-\tau)] \\
  &= E[X(t)X(t-\tau)\cos(2\pi f_c t + \Theta)\sin(2\pi f_c t - 2\pi f_c \tau + \Theta)] \\
  &= E[X(t)X(t-\tau)] E[\cos(2\pi f_c t + \Theta)\sin(2\pi f_c t - 2\pi f_c \tau + \Theta)] \\
  &= \frac{1}{2} R_X(\tau) E[\sin(4\pi f_c t - 2\pi f_c \tau + 2\Theta) - \sin(2\pi f_c \tau)] \\
  &= -\frac{1}{2} R_X(\tau) \sin(2\pi f_c \tau)
  \end{aligned}
  $$

* $R_{12}(0) = E[X_1(t)X_2(t)] = 0$

*(第 50 頁)*

## 5.6 平均值、相關與共變異數函數 (Mean, Correlation and Covariance Functions)

### 遍歷過程 (Ergodic Processes)

* 在許多情況下，要在給定時間觀察一個隨機過程的所有樣本函數是困難甚至不可能的。

* 通常觀察單一樣本函數一段很長的時間會更為方便。

* 對於一個樣本函數 $x(t)$，在觀察期間 $2T$ 內平均值的時間平均（time average）為：
  

  $$
  \mu_{x,T} = \frac{1}{2T}\int_{-T}^{T} x(t)\,dt \tag{5.84}
  $$

* 對於通訊領域中許多感興趣的隨機過程，其時間平均與集合平均相等，這種性質稱為**遍歷性（ergodicity）**。

* 此性質意味著每當需要集合平均時，我們皆可使用時間平均來估計它。

*(第 51 頁)*

## 5.7 隨機過程通過線性濾波器之傳輸 (Transmission of a Random Process Through a Linear Filter)

* 假設將一個隨機過程 $X(t)$ 作為輸入，施加到脈衝響應為 $h(t)$ 的線性非時變（linear time-invariant）濾波器，在濾波器輸出端產生一個新的隨機過程 $Y(t)$。

```
<svg viewBox="0 0 420 120" width="65%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <defs>
    <marker id="fltArrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#111" />
    </marker>
  </defs>
  <text x="45" y="65" text-anchor="middle" font-size="18" font-style="italic" font-family="serif">X(t)</text>
  <line x1="72" y1="60" x2="128" y2="60" stroke="#111" stroke-width="2" marker-end="url(#fltArrow)" />
  <rect x="135" y="15" width="150" height="90" fill="#fff" stroke="#111" stroke-width="1.8" />
  <text x="210" y="45" text-anchor="middle" font-size="15" font-family="sans-serif">脈衝響應</text>
  <text x="210" y="75" text-anchor="middle" font-size="18" font-style="italic" font-family="serif">h(t)</text>
  <line x1="285" y1="60" x2="342" y2="60" stroke="#111" stroke-width="2" marker-end="url(#fltArrow)" />
  <text x="375" y="65" text-anchor="middle" font-size="18" font-style="italic" font-family="serif">Y(t)</text>
</svg>
```

* 假設 $X(t)$ 為廣義穩態隨機過程。

* 輸出隨機過程 $Y(t)$ 的平均值為：
  

  $$
  \begin{aligned}
  \mu_Y(t) = E[Y(t)] &= E\left[\int_{-\infty}^{\infty} h(\tau_1) X(t-\tau_1)\,d\tau_1\right] \\
  &= \int_{-\infty}^{\infty} h(\tau_1) E[X(t-\tau_1)]\,d\tau_1 \\
  &= \int_{-\infty}^{\infty} h(\tau_1) \mu_X(t-\tau_1)\,d\tau_1
  \end{aligned} \tag{5.86}
  $$

*(第 52 頁)*

## 5.7 隨機過程通過線性濾波器之傳輸 (Transmission of a Random Process Through a Linear Filter)

* 當輸入隨機過程 $X(t)$ 為廣義穩態時，平均值 $\mu_X(t)$ 為常數 $\mu_X$，則平均值 $\mu_Y(t)$ 也為常數 $\mu_Y$：
  

  $$
  \mu_Y(t) = \mu_X \int_{-\infty}^{\infty} h(\tau_1)\,d\tau_1 = \mu_X H(0) \tag{5.87}
  $$

  
  其中 $H(0)$ 為系統的零頻率（直流，dc）響應。

* 輸出隨機過程 $Y(t)$ 的自相關函數為：
  

  $$
  \begin{aligned}
  R_Y(t, u) = E[Y(t)Y(u)] &= E\left[\int_{-\infty}^{\infty} h(\tau_1) X(t-\tau_1)\,d\tau_1 \int_{-\infty}^{\infty} h(\tau_2) X(u-\tau_2)\,d\tau_2\right] \\
  &= \int_{-\infty}^{\infty} d\tau_1\, h(\tau_1) \int_{-\infty}^{\infty} d\tau_2\, h(\tau_2) E[X(t-\tau_1)X(u-\tau_2)] \\
  &= \int_{-\infty}^{\infty} d\tau_1\, h(\tau_1) \int_{-\infty}^{\infty} d\tau_2\, h(\tau_2) R_X(t-\tau_1, u-\tau_2)
  \end{aligned}
  $$

*(第 53 頁)*

## 5.7 隨機過程通過線性濾波器之傳輸 (Transmission of a Random Process Through a Linear Filter)

* 當輸入 $X(t)$ 為廣義穩態隨機過程時，$X(t)$ 的自相關函數僅為觀察時間差值的函數：
  

  $$
  R_Y(\tau) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} h(\tau_1) h(\tau_2) R_X(\tau - \tau_1 + \tau_2)\,d\tau_1\,d\tau_2 \tag{5.90}
  $$

* 若輸入至穩定線性非時變濾波器的是廣義穩態隨機過程，則濾波器的輸出也是廣義穩態隨機過程。

*(第 54 頁)*

## 5.8 功率頻譜密度 (Power Spectral Density)

* 自相關函數 $R_X(\tau)$ 的傅立葉轉換稱為隨機過程 $X(t)$ 的**功率頻譜密度（power spectral density）** $S_X(f)$：
  

  $$
  S_X(f) = \int_{-\infty}^{\infty} R_X(\tau)\exp(-j2\pi f\tau)\,d\tau \tag{5.91}
  $$

  $$
  R_X(\tau) = \int_{-\infty}^{\infty} S_X(f)\exp(j2\pi f\tau)\,df \tag{5.92}
  $$

* 式 (5.91) 與式 (5.92) 是隨機過程頻譜分析理論中的基本關係式，兩者合稱為**愛因斯坦-維納-辛欽關係式（Einstein-Wiener-Khintchine relations）**。

*(第 55 頁)*

## 5.8 功率頻譜密度 (Power Spectral Density)

### 功率頻譜密度的性質 (Properties of the Power Spectral Density)

* **性質 1**：
  

  $$
  S_X(0) = \int_{-\infty}^{\infty} R_X(\tau)\,d\tau \tag{5.93}
  $$

  * 證明：令式 (5.91) 中的 $f = 0$。

* **性質 2**：
  

  $$
  E[X^2(t)] = \int_{-\infty}^{\infty} S_X(f)\,df \tag{5.94}
  $$

  * 證明：令式 (5.92) 中的 $\tau = 0$，並注意 $R_X(0) = E[X^2(t)]$。

* **性質 3**：
  

  $$
  S_X(f) \ge 0 \quad \text{對所有 } f \tag{5.95}
  $$

* **性質 4**：
  

  $$
  S_X(-f) = S_X(f) \tag{5.96}
  $$

  * 證明：由式 (5.91)
    

    $$
    S_X(-f) = \int_{-\infty}^{\infty} R_X(\tau)\exp(j2\pi f\tau)\,d\tau \xlongequal[R_X(\tau)=R_X(-\tau)]{\tau \to -\tau} \int_{-\infty}^{\infty} R_X(\tau)\exp(-j2\pi f\tau)\,d\tau = S_X(f)
    $$

*(第 56 頁)*

## 5.8 功率頻譜密度 — 式 (5.95) 之證明 (Proof of Eq. (5.95))

* 可以證明（參見式 5.106）：$S_Y(f) = S_X(f)|H(f)|^2$

* 則：
  

  $$
  R_Y(\tau) = \int_{-\infty}^{\infty} S_Y(f)\exp(j2\pi f\tau)\,df = \int_{-\infty}^{\infty} S_X(f)|H(f)|^2 \exp(j2\pi f\tau)\,df
  $$

* 由式 (5.64)：
  

  $$
  R_Y(0) = E[Y^2(t)] = \int_{-\infty}^{\infty} S_X(f)|H(f)|^2\,df \ge 0 \quad \text{對任意 } |H(f)|
  $$

* 假設我們令 $|H(f)|^2 = 1$ 於任意極小區間 $f_1 \le f \le f_2$ 內，且在此區間外 $H(f) = 0$。則我們有：
  

  $$
  \int_{f_1}^{f_2} S_X(f)\,df \ge 0
  $$

* 這只有在對所有 $f$ 皆滿足 $S_X(f) \ge 0$ 時才可能成立。

* **結論**：對所有 $f$，$S_X(f) \ge 0$。

*(第 57 頁)*

## 5.8 功率頻譜密度 (Power Spectral Density)

### 範例 5.10 具隨機相位的正弦訊號 (Sinusoidal Signal with Random Phase)

* 考慮隨機過程 $X(t) = A \cos(2\pi f_c t + \Theta)$，其中 $\Theta$ 為均勻分佈於區間 $(-\pi, \pi)$ 的隨機變數。

* 此隨機過程的自相關函數已在範例 5.7 中給出：
  

  $$
  R_X(\tau) = \frac{A^2}{2}\cos(2\pi f_c \tau) \tag{5.74}
  $$

* 對等式兩邊取傅立葉轉換：
  

  $$
  S_X(f) = \frac{A^2}{4}[\delta(f - f_c) + \delta(f + f_c)] \tag{5.97}
  $$

```
<svg viewBox="0 0 460 190" width="70%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <defs>
    <marker id="impArrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#111" />
    </marker>
  </defs>
  <line x1="30" y1="150" x2="430" y2="150" stroke="#111" stroke-width="1.5" />
  <line x1="230" y1="150" x2="230" y2="20" stroke="#111" stroke-width="1.5" />
  <text x="180" y="34" font-size="16" font-style="italic" font-family="serif">S<tspan dy="4" font-size="11">X</tspan><tspan dy="-4">(f)</tspan></text>
  <text x="438" y="155" font-size="16" font-style="italic" font-family="serif">f</text>
  <text x="230" y="172" text-anchor="middle" font-size="15" font-family="sans-serif">0</text>
```

*(第 58 頁)*

## 5.8 功率頻譜密度 (Power Spectral Density)

### 範例 5.12 隨機過程與正弦過程的混頻 (Mixing of a Random Process with a Sinusoidal Process)

* 實務上經常出現的情況是將一個 WSS 隨機過程 $X(t)$ 與一個正弦訊號 $\cos(2\pi f_c t + \Theta)$ 進行混頻（mixing，即相乘），其中相位 $\Theta$ 為均勻分佈於區間 $(0, 2\pi)$ 的隨機變數。

* 求由下式定義之隨機過程 $Y(t)$ 的功率頻譜密度：
  

  $$
  Y(t) = X(t)\cos(2\pi f_c t + \Theta) \tag{5.101}
  $$

  
  *(註：原簡報式子左側誤植為* $Y(f)$*，實為* $Y(t)$*)*

* 我們注意到隨機變數 $\Theta$ 與 $X(t)$ 相互獨立。

*(第 59 頁)*

## 5.8 功率頻譜密度 (Power Spectral Density)

### 範例 5.12 隨機過程與正弦過程的混頻（續）

* $Y(t)$ 的自相關函數為：
  

  $$
  \begin{aligned}
  R_Y(\tau) &= E[Y(t+\tau)Y(t)] \\
  &= E[X(t+\tau)\cos(2\pi f_c t + 2\pi f_c \tau + \Theta) X(t)\cos(2\pi f_c t + \Theta)] \\
  &= E[X(t+\tau)X(t)] E[\cos(2\pi f_c t + 2\pi f_c \tau + \Theta)\cos(2\pi f_c t + \Theta)] \\
  &= \frac{1}{2} R_X(\tau) E[\cos(2\pi f_c \tau) + \cos(4\pi f_c t + 2\pi f_c \tau + 2\Theta)] \\
  &= \frac{1}{2} R_X(\tau) \cos(2\pi f_c \tau)
  \end{aligned}
  $$

* 取傅立葉轉換（Fourier transform）：
  

  $$
  S_Y(f) = \frac{1}{4}[S_X(f - f_c) + S_X(f + f_c)] \tag{5.103}
  $$

*(第 60 頁)*

## 5.8 功率頻譜密度 (Power Spectral Density)

### 輸入與輸出隨機過程之功率頻譜密度的關係 (Relation among the Power Spectral Densities of the Input and Output Random Processes)

* 令 $S_Y(f)$ 表示將隨機過程通過轉移函數為 $H(f)$ 的線性濾波器後，所得到之輸出隨機過程 $Y(t)$ 的功率頻譜密度：
  

  $$
  \begin{aligned}
  S_Y(f) &= \int_{-\infty}^{\infty} R_Y(\tau) e^{-j2\pi f\tau}\,d\tau \\
  &\xlongequal[\text{式 (5.90)}]{R_Y(\tau) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} h(\tau_1)h(\tau_2)R_X(\tau-\tau_1+\tau_2)\,d\tau_1 d\tau_2} \int_{-\infty}^{\infty}\int_{-\infty}^{\infty}\int_{-\infty}^{\infty} h(\tau_1)h(\tau_2)R_X(\tau-\tau_1+\tau_2)e^{-j2\pi f\tau}\,d\tau_1 d\tau_2 d\tau
  \end{aligned}
  $$

* 令 $\tau - \tau_1 + \tau_2 = \tau_0$：
  

  $$
  \begin{aligned}
  S_Y(f) &= \int_{-\infty}^{\infty}\int_{-\infty}^{\infty}\int_{-\infty}^{\infty} h(\tau_1)h(\tau_2)R_X(\tau_0)e^{-j2\pi f(\tau_0 + \tau_1 - \tau_2)}\,d\tau_1 d\tau_2 d\tau_0 \\
  &= \int_{-\infty}^{\infty} h(\tau_1)e^{-j2\pi f\tau_1}\,d\tau_1 \int_{-\infty}^{\infty} h(\tau_2)e^{j2\pi f\tau_2}\,d\tau_2 \int_{-\infty}^{\infty} R_X(\tau_0)e^{-j2\pi f\tau_0}\,d\tau_0 \\
  &= H(f)H^*(f)S_X(f) = |H(f)|^2 S_X(f)
  \end{aligned} \tag{5.106}
  $$

*(第 61 頁)*

## 5.10 雜訊 (Noise)

* 雜訊的來源可能來自系統外部（例如：大氣雜訊、銀河雜訊、人為雜訊），或來自系統內部。

* 第二類（內部雜訊）包含一種重要的雜訊類型，源於電路中電流或電壓的自發性起伏（spontaneous fluctuations）。此類雜訊構成了使用電子元件的通訊系統在訊號傳輸或偵測上的基本限制。

* 電路中自發性起伏最常見的兩個例子是**散粒雜訊（shot noise）**與**熱雜訊（thermal noise）**。

*(第 62 頁)*

## 5.10 雜訊 (Noise)

### 熱雜訊 (Thermal Noise)

* 熱雜訊（Thermal noise）是指源於導體內電子隨機運動所產生的電氣雜訊。

* 出現在電阻器兩端的熱雜訊電壓 $V_{TN}$，在頻寬 $\Delta f$ 赫茲（Hertz）內所測得的均方值為：
  

  $$
  E[V_{TN}^2] = 4kTR\Delta f \quad (\text{伏特}^2, \text{volts}^2)
  $$

  * $k$：波茲曼常數（Boltzmann's constant）$= 1.38 \times 10^{-23}$ 焦耳／克耳文（joules per degree Kelvin）。

  * $T$：絕對溫度，單位為克耳文（degrees Kelvin）。

  * $R$：電阻值，單位為歐姆（ohms）。

*(第 63 頁)*

## 5.10 雜訊 (Noise)

### 白雜訊 (White Noise)

* 雜訊分析通常基於一種理想化的雜訊形式，稱為**白雜訊（white noise）**，其功率頻譜密度與操作頻率無關。

* 使用「白（White）」一詞，意指白光在電磁輻射的可見光頻帶內包含等量的所有頻率成分。

* 我們將樣本函數記作 $w(t)$ 的白雜訊功率頻譜密度表示為：
  

  $$
  S_W(f) = \frac{N_0}{2}, \qquad N_0 = kT_e
  $$

  * $N_0$ 的因次為瓦特／赫茲（watts per Hertz），$k$ 為波茲曼常數，$T_e$ 為接收機的**等效雜訊溫度（equivalent noise temperature）**。

```
<svg viewBox="0 0 400 140" width="60%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <line x1="30" y1="110" x2="370" y2="110" stroke="#111" stroke-width="1.5" />
  <line x1="200" y1="110" x2="200" y2="15" stroke="#111" stroke-width="1.5" />
  <line x1="35" y1="55" x2="365" y2="55" stroke="#111" stroke-width="2.5" />
  <text x="155" y="28" font-size="15" font-style="italic" font-family="serif">S<tspan dy="4" font-size="10">W</tspan><tspan dy="-4">(f)</tspan></text>
  <text x="212" y="45" font-size="14" font-family="serif"><tspan font-style="italic">N</tspan><tspan dy="3" font-size="10">0</tspan><tspan dy="-3">/2</tspan></text>
  <text x="378" y="114" font-size="15" font-style="italic" font-family="serif">f</text>
  <text x="200" y="128" text-anchor="middle" font-size="14" font-family="sans-serif">0</text>
</svg>
```

*(第 64 頁)*

## 5.10 雜訊 (Noise)

### 白雜訊 (White Noise)

* 系統的等效雜訊溫度（equivalent noise temperature）定義為：一個具雜訊的電阻器所需維持的溫度，使得當此電阻器連接至該系統之無雜訊版本的輸入端時，在系統輸出端產生的可用雜訊功率，與實際系統中所有雜訊源所產生的可用雜訊功率相同。

* 自相關函數為功率頻譜密度的反傅立葉轉換：
  

  $$
  R_W(\tau) = \frac{N_0}{2}\delta(\tau)
  $$

```
<svg viewBox="0 0 400 170" width="60%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  <defs>
    <marker id="wArrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#111" />
    </marker>
  </defs>
  <line x1="30" y1="135" x2="370" y2="135" stroke="#111" stroke-width="1.5" />
  <line x1="200" y1="135" x2="200" y2="15" stroke="#111" stroke-width="1.5" />
  <line x1="200" y1="135" x2="200" y2="55" stroke="#111" stroke-width="2.8" marker-end="url(#wArrow)" />
  <text x="150" y="30" font-size="15" font-style="italic" font-family="serif">R<tspan dy="4" font-size="10">W</tspan><tspan dy="-4">(τ)</tspan></text>
  <text x="215" y="72" font-size="15" font-family="serif">(<tspan font-style="italic">N</tspan><tspan dy="3" font-size="10">0</tspan><tspan dy="-3">/2) δ(</tspan><tspan font-style="italic">τ</tspan>)</text>
  <text x="378" y="140" font-size="15" font-style="italic" font-family="serif">τ</text>
  <text x="200" y="154" text-anchor="middle" font-size="14" font-family="sans-serif">0</text>
</svg>
```

* 白雜訊的任意兩個不同樣本，無論它們在時間上多麼接近，都是**不相關的（uncorrelated）**。

* 若白雜訊 $w(t)$ 同時也是高斯的（Gaussian），則這兩個樣本為**統計獨立（statistically independent）**。

*(第 65 頁)*

## 5.10 雜訊 (Noise)

### 範例 5.14 理想低通濾波白雜訊 (Ideal Low-Pass Filtered White Noise)

* 假設將一個零平均值且功率頻譜密度為 $N_0/2$ 的白高斯雜訊 $w(t)$，施加至一個頻寬為 $B$ 且通帶振幅響應為 1 的理想低通濾波器。

* 輸出雜訊 $n(t)$ 的功率頻譜密度為：
  

  $$
  S_N(f) = \begin{cases} \dfrac{N_0}{2}, & -B < f < B \\ 0, & |f| > B \end{cases}
  $$

* $n(t)$ 的自相關函數為：
  

  $$
  R_N(\tau) = \int_{-B}^{B} \frac{N_0}{2}\exp(j2\pi f\tau)\,df = N_0 B\,\mathrm{sinc}(2B\tau)
  $$

```
<svg viewBox="0 0 640 230" width="100%" xmlns="http://www.w3.org/2000/svg" style="background:#fff; border:1px solid #eee; border-radius:6px;">
  
  <g transform="translate(10, 10)">
    <line x1="20" y1="160" x2="280" y2="160" stroke="#111" stroke-width="1.5" />
    <line x1="150" y1="160" x2="150" y2="15" stroke="#111" stroke-width="1.5" />
    <polyline points="20,160 100,160 100,55 200,55 200,160 280,160" fill="none" stroke="#111" stroke-width="2.5" />
    <text x="108" y="28" font-size="14" font-style="italic" font-family="serif">S<tspan dy="3" font-size="10">N</tspan><tspan dy="-3">(f)</tspan></text>
    <text x="160" y="45" font-size="14" font-family="serif"><tspan font-style="italic">N</tspan><tspan dy="3" font-size="10">0</tspan><tspan dy="-3">/2</tspan></text>
    <text x="286" y="164" font-size="14" font-style="italic" font-family="serif">f</text>
    <text x="100" y="178" text-anchor="middle" font-size="14" font-style="italic" font-family="serif">−B</text>
    <text x="150" y="178" text-anchor="middle" font-size="14" font-family="sans-serif">0</text>
    <text x="200" y="178" text-anchor="middle" font-size="14" font-style="italic" font-family="serif">B</text>
    <text x="150" y="205" text-anchor="middle" font-size="14" font-family="serif">(a)</text>
  </g>
```

```
<!-- sinc 曲線 (零點在 +-45, +-90, +-135) -->
<path d="M 22 156 Q 52 105 75 145 Q 98 182 120 145 C 138 115, 145 48, 165 48 C 185 48, 192 115, 210 145 Q 232 182 255 145 Q 278 105 308 156" fill="none" stroke="#111" stroke-width="2.2"/>

<!-- 刻度與標籤 -->
<g font-size="11" font-family="serif" text-anchor="middle">
  <line x1="30" y1="140" x2="30" y2="150" stroke="#111"/><text x="30" y="170">−3/(2B)</text>
  <line x1="75" y1="140" x2="75" y2="150" stroke="#111"/><text x="75" y="170">−1/B</text>
  <line x1="120" y1="140" x2="120" y2="150" stroke="#111"/><text x="120" y="170">−1/(2B)</text>
  <line x1="210" y1="140" x2="210" y2="150" stroke="#111"/><text x="210" y="170">1/(2B)</text>
  <line x1="255" y1="140" x2="255" y2="150" stroke="#111"/><text x="255" y="170">1/B</text>
  <line x1="300" y1="140" x2="300" y2="150" stroke="#111"/><text x="300" y="170">3/(2B)</text>
</g>
<text x="165" y="205" text-anchor="middle" font-size="14" font-family="serif">(b)</text>

```

*(第 66 頁)*