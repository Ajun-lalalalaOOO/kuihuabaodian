# 通訊原理 CH05｜隨機變數與隨機過程：快速吸收筆記

來源：使用者上傳《Comm-05-Random Variables and Processes (1)(1).pdf》，66 頁。整理方式：依原講義順序建立觀念、公式、典型題與易錯點；以下為可公開的學習整理與執行紀錄，不包含私人內部推理。補充例題及勘誤均明確標記。

## 一、章節地圖

| 節 | PDF 頁 | 核心 |
|---|---|---|
| 5.1 Introduction | 3 | 確定性訊號、隨機訊號 |
| 5.2 Probability | 4–12 | 條件機率、貝氏定理、二元對稱通道 |
| 5.3 Random Variables | 13–20 | CDF、PDF、聯合與邊際分布、二項分布 |
| 5.4 Statistical Averages | 21–33 | 期望、矩、變異數、特徵函數、高斯、共變異數 |
| 5.5 Random Processes | 34–41 | 樣本函數、集合平均、SSS、WSS |
| 5.6 Mean, Correlation and Covariance Functions | 42–51 | 自相關、互相關、正交調變、遍歷性 |
| 5.7 Linear Filter | 52–54 | LTI 對平均值、自相關的影響 |
| 5.8 Power Spectral Density | 55–61 | PSD、傅立葉轉換、混頻、濾波 |
| 5.9 Gaussian Process | 無獨立投影片 | p.41 有部分概念 |
| 5.10 Noise | 62–66 | 熱雜訊、白雜訊、低通濾波 |
| 5.11 Narrowband Noise | 無正文 | 僅目錄列出 |

## 二、依序快速理解

### 5.1–5.2：機率（Probability）

樣本空間 S 為所有實驗結果，事件 A 為其子集合。互斥表示交集為空；獨立表示知道其中之一不改變另一事件的機率。

- $0\le P(A)\le1,\ P(S)=1$；互斥事件可直接相加。
- $P(A^c)=1-P(A)$；$P(A\cup B)=P(A)+P(B)-P(A\cap B)$。
- $P(B|A)=P(A\cap B)/P(A)$，分母須正。
- Bayes：$P(A|B)=P(B|A)P(A)/P(B)$。
- 全機率：$P(B)=\sum_iP(B|A_i)P(A_i)$，其中事件 $A_i$ 構成分割。
- 獨立：$P(A\cap B)=P(A)P(B)$。

例 5.1 BSC：傳送 0、1 的先驗機率為 $p_0,p_1$，翻轉機率為 $p$。

$P(B_0)=(1-p)p_0+pp_1$，$P(B_1)=pp_0+(1-p)p_1$。

$P(A_0|B_0)=(1-p)p_0/[(1-p)p_0+pp_1]$；$P(A_1|B_1)=(1-p)p_1/[pp_0+(1-p)p_1]$。

補充數值例：$p_0=.8,p_1=.2,p=.1$，收到 0 的機率 .74，原本送 0 的後驗機率 .72/.74≈.973。

### 5.3：隨機變數（Random Variable）

$X(s)$ 是把實驗結果映射至數值的函數。CDF $F_X(x)=P(X\le x)$；其值介於 0、1 且不遞減。連續分布的 PDF $f_X=F'_X$，非負且積分為 1；$F_X(x)=\int_{-\infty}^x f_X(u)du$，$P(a<X\le b)=F_X(b)-F_X(a)$。離散分布使用機率質量函數 PMF $P(X=x)$。

例 5.2 均勻分布 $U(a,b)$：PDF 在區間內為 $1/(b-a)$，外面為 0；CDF 在 $x\le a$ 為 0、$a<x\le b$ 為 $(x-a)/(b-a)$、$x>b$ 為 1（原 p.16 末段誤寫 0）。

聯合 CDF $F_{XY}(x,y)=P(X\le x,Y\le y)$；聯合 PDF 為混合二階偏導。邊際 $f_X(x)=\int f_{XY}(x,y)dy$；條件 $f_{Y|X}(y|x)=f_{XY}(x,y)/f_X(x)$。獨立時 $f_{XY}=f_Xf_Y$。

例 5.3：獨立 Bernoulli 試驗加總 $Y=\sum X_i$，$P(Y=y)=\binom Ny p^y(1-p)^{N-y}$。

### 5.4：統計平均（Statistical Averages）

$E[g(X)]=\int g(x)f_X(x)dx$；離散時改加總。原點矩 $E[X^n]$；中心矩 $E[(X-\mu)^n]$。

$\sigma^2=E[(X-\mu)^2]=E[X^2]-2\mu E[X]+\mu^2=E[X^2]-\mu^2$。均方值 = 變異數 + 平均值平方。

例 5.4：$\Theta\sim U(-\pi,\pi)$，$E[\cos\Theta]=(2\pi)^{-1}\int_{-\pi}^{\pi}\cos\theta d\theta=0$。

特徵函數（Characteristic Function）：$\psi_X(jv)=E[e^{jvX}]=\int f_X(x)e^{jvx}dx$；逆轉換 $f_X(x)=(2\pi)^{-1}\int \psi_X(jv)e^{-jvx}dv$。注意此處指數符號與後面 PSD 的傅立葉轉換慣例不同。

$\psi_X^{(n)}(0)=j^nE[X^n]$（矩存在時）；$E[X^n]=(-j)^n\psi_X^{(n)}(0)$。獨立變數相加時特徵函數相乘，PDF 則摺積；i.i.d. 時為同一特徵函數的 n 次方。

例 5.5：$X\sim N(\mu,\sigma^2)$，$f_X(x)=(\sqrt{2\pi}\sigma)^{-1}e^{-(x-\mu)^2/(2\sigma^2)}$；$\psi_X(jv)=e^{jv\mu-v^2\sigma^2/2}$。奇數中心矩為 0，偶數 k 階中心矩為 $(k-1)!!\sigma^k$。獨立高斯相加仍為高斯，平均與變異數分別相加。

聯合矩 $E[X^iY^k]=\iint x^iy^kf_{XY}dxdy$；相關（correlation）$E[XY]$；共變異數 $\operatorname{Cov}(X,Y)=E[XY]-\mu_X\mu_Y$；相關係數 $\rho=\operatorname{Cov}(X,Y)/(\sigma_X\sigma_Y)$（分母為標準差）。獨立⇒不相關，反之一般不成立；正交⇒$E[XY]=0$，若至少一者零均值則正交與不相關等價。

例 5.6 Bernoulli：$E[X]=p,E[X^2]=p,\sigma^2=p-p^2$。對獨立投擲，$E[X_jX_k]=p^2$（j≠k），同一變數為 p。

### 5.5：隨機過程（Random Process）

$X(t,s)$：固定 s 得到一條樣本函數（sample function）；固定 t 得到一個隨機變數；所有樣本函數集合稱 ensemble。p.34 圖用垂直時間切面表示集合取樣。

SSS（strict-sense stationary）：任意階聯合分布在共同時間平移下不變。WSS（wide-sense stationary）：平均固定，且自相關只取決於時間差，二階矩有限。SSS 在二階矩有限時推出 WSS；反向一般不成立。集合平均是在固定時間對所有實驗取平均。高斯過程由平均函數及共變異數函數完整決定（p.41）。

### 5.6：平均、自相關與共變異數

$\mu_X(t)=E[X(t)]$；$R_X(t_1,t_2)=E[X(t_1)X(t_2)]$；$C_X(t_1,t_2)=R_X(t_1,t_2)-\mu_X(t_1)\mu_X(t_2)$。

實值 WSS：$R_X(\tau)=E[X(t+\tau)X(t)]$；$C_X(\tau)=R_X(\tau)-\mu_X^2$；$R_X(0)=E[X^2(t)]$，$C_X(0)=\sigma_X^2$。$R_X(-\tau)=R_X(\tau)$；因 $E[(X(t+\tau)\pm X(t))^2]=2R_X(0)\pm 2R_X(\tau)\ge0$，所以 $|R_X(\tau)|\le R_X(0)$。

一階平穩要求一維分布不變，二階平穩要求二維聯合分布只取決於時間差；不能與僅要求矩不變的 WSS 混淆。

例 5.7：$X(t)=A\cos(2\pi f_ct+\Theta)$，$\Theta\sim U(-\pi,\pi)$。均值 0。用 $\cos a\cos b=[\cos(a-b)+\cos(a+b)]/2$，含隨機相位的項平均為 0，故 $R_X(\tau)=A^2\cos(2\pi f_c\tau)/2$，為 WSS。

互相關 $R_{XY}(t_1,t_2)=E[X(t_1)Y(t_2)]$，共同平穩時 $R_{XY}(-\tau)=R_{YX}(\tau)$；互共變異數為互相關減去均值乘積。兩個過程獨立要求任意有限時間集合的聯合密度因式分解；不相關只要求各時間對的共變異數為零。

例 5.9 正交調變：$X_1=X\cos(2\pi f_ct+\Theta)$，$X_2=X\sin(2\pi f_ct+\Theta)$。假設相位均勻且獨立於 X（為講義分解期望所需條件），則 $R_{12}(\tau)=-R_X(\tau)\sin(2\pi f_c\tau)/2$。$R_{12}(0)=0$，不代表所有延遲均為零。

遍歷性（ergodicity）：長時間的單條樣本平均等於集合平均（針對相應統計量）。平均的時間估計 $(2T)^{-1}\int_{-T}^T x(t)dt$。WSS 不必然遍歷。

### 5.7：LTI 濾波

$Y(t)=\int h(u)X(t-u)du$；$\mu_Y(t)=\int h(u)\mu_X(t-u)du$。WSS 輸入時 $\mu_Y=\mu_XH(0)$。

$R_Y(\tau)=\iint h(u)h(v)R_X(\tau-u+v)dudv$（實值系統）。穩定 LTI 的 WSS 輸出仍為 WSS。時域相關可計算，但頻域更簡單。

### 5.8：功率頻譜密度（PSD）

Einstein–Wiener–Khintchine 關係：$S_X(f)=\int R_X(\tau)e^{-j2\pi f\tau}d\tau$，$R_X(\tau)=\int S_X(f)e^{j2\pi f\tau}df$。對實值 WSS，PSD 非負且偶對稱（含譜線時以廣義譜理解）。$S_X(0)=\int R_X(\tau)d\tau$（存在時）；$R_X(0)=\int S_X(f)df$ 為平均功率。PSD 是功率/Hz，不是振幅頻譜。

非負性：任意窄頻濾波器的輸出均方值 $\int S_X|H|^2df\ge0$，故不能有負功率譜區域。

例 5.10：隨機相位正弦 $R_X=A^2\cos(2\pi f_c\tau)/2$，$S_X=A^2[\delta(f-f_c)+\delta(f+f_c)]/4$。兩譜線面積相加為 $A^2/2$。

例 5.12：$Y=X\cos(2\pi f_ct+\Theta)$，相位均勻且獨立。用同例 5.7 的積化和差，$R_Y=R_X\cos(2\pi f_c\tau)/2$；傅立葉移頻得 $S_Y=[S_X(f-f_c)+S_X(f+f_c)]/4$。總功率為原本一半。

式 (5.106)：$S_Y=|H|^2S_X$。推導：將 5.7 的雙重積分代入傅立葉轉換，令 $q=\tau-u+v$，指數拆為 $e^{-j2\pi fq}e^{-j2\pi fu}e^{j2\pi fv}$，三個積分依序得到 $S_X,H,H^*$。所以 $P_Y=\int|H|^2S_Xdf$。

### 5.9：Gaussian Process（原檔缺獨立小節）

p.41 表示高斯過程由一、二階矩完整描述；p.29–30 有高斯變數及加總；p.65 有高斯白雜訊獨立性的說明。補充概念：高斯過程要求任意有限取樣聯合高斯，而不是單點各自高斯就夠；對真正高斯過程，WSS⇒SSS。

### 5.10：雜訊（Noise）

外部雜訊：大氣、銀河、人為；內部：電路自發電壓或電流波動，常見熱雜訊與散粒雜訊（shot noise，原檔只提名稱）。熱雜訊由導體電子熱運動造成，$E[V_{TN}^2]=4kTR\Delta f$，k 約 $1.38\times10^{-23}$ J/K。

白雜訊（white noise）：$S_W(f)=N_0/2$（雙邊），$N_0=kT_e$，$R_W(\tau)=N_0\delta(\tau)/2$。理想模型在非零延遲不相關，若同為高斯則可理解為不同取樣獨立的理想化模型。理想連續白雜訊的總功率無限，需經有限頻寬濾波才能得到有限均方值。白是頻譜平坦，高斯是分布；兩者不是同一性質。

例 5.14：理想 LPF 通帶 $|f|<B$，增益 1。$S_N(f)=N_0/2$（通帶）、其餘 0。原 p.66 分段第二列少了負頻率。逆變換：$R_N(\tau)=(N_0/2)\int_{-B}^{B}e^{j2\pi f\tau}df=N_0\sin(2\pi B\tau)/(2\pi\tau)=N_0B\operatorname{sinc}(2B\tau)$，其中 sinc(x)=sin(πx)/(πx)。$P_N=R_N(0)=N_0B$。濾後不再是白雜訊。

### 5.11：Narrowband Noise

原檔目錄有列，但沒有正文。未將外部內容混入原講義。

## 三、快速自測（補充練習，非原講義題目）

1. $X\sim U(0,4)$，求 $P(1<X\le3)$：1/2。
2. $E[X]=2,E[X^2]=9$，變異數：5。
3. 公平 Bernoulli 十次，Y 的平均與變異數：5、2.5（獨立）。
4. $\mu_X$ 固定且 $R_X(\tau)=3e^{-2|\tau|}$，是否 WSS、功率多少：是，3（已給定有效的二階過程）。
5. $R_X(\tau)=4\cos(20\pi\tau)$，PSD：$2[\delta(f-10)+\delta(f+10)]$，功率 4。
6. $S_W=N_0/2$，低通 B=1000 Hz，通帶振幅 2，功率：$4000N_0$。
7. 不相關是否代表獨立：一般否；聯合高斯時是。
8. $X(t)=A$，A 是零均值且非退化的隨機常數：SSS、WSS，但非平均遍歷（單條時間平均為 A 而非 0）。

## 四、原檔疑似錯誤及記號提醒

- p.16 CDF 在 x>b 應為 1，圖亦如此。
- p.25 特徵函數積分中的指數應使用積分變數 x，不能仍用隨機變數 X。
- p.32 相關係數分母的 σ 是標準差，不是變異數。
- p.33 Bernoulli 變異數展開的第二項應乘 p，即 $(1-p)^2p$。
- p.50 期望分解需要 X 與隨機相位獨立，並需相位均勻才能消除含相位項。
- p.59 時域乘法式左側 Y(f) 應寫 Y(t)。
- p.66 LPF 通帶之外應是 |f|>B；邊界值不影響連續積分。
- 講義使用雙邊 PSD，切勿將 N0/2 與單邊 N0 混用。

## 五、執行與學習進度

- 已讀取原 PDF 全 66 頁，依目錄及正文建立章節對照，整理全部實際出現的主題與例題（5.1–5.7、5.9、5.10、5.12、5.14）。
- 概念速讀與核心公式整理已完成；本檔不是逐字轉錄，也不是每一條公式的完整證明。
- 正文缺 5.9 獨立小節與 5.11；前者僅依 p.41 等已有內容加註補充，後者保留缺口。
- 建議自測後再判定實際掌握度；尚未有使用者作答，不能判定已學會。
