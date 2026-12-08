---
title: 9I0 - Các bài toán hình + Lời giải
published: 2026-12-07
description: ''
image: ''
tags: [Toán]
category: '9I0'
draft: false
lang: 'vi'
---

## Đề thi thử HK1 số 1

### Đề bài

Cho đường tròn $(O)$, đường kính $AB$. Kẻ tiếp tuyến $Ax$ với đường tròn $(O)$. Lấy điểm $C$ thuộc đường tròn $(O) \ (AC < CB)$. Kẻ tiếp tuyến tại $C$ của đường tròn $(O)$ cắt $Ax$ tại $M$.

a) Chứng minh bốn điểm $M, A, C, O$ cùng thuộc một đường tròn.

b) Qua điểm $O$ kẻ đường thẳng vuông góc với $BC$ tại $H$, cắt đường thẳng $MC$ tại $K$. Đường thẳng $AH$ cắt đường tròn $(O)$ tại $N$ $(N \neq A)$, đường thẳng $BN$ cắt $OK$ tại $I$. Chứng minh $KB$ là tiếp tuyến của đường tròn $(O)$ và $\widehat{IBK} = \widehat{HAB}$.

c) Chứng minh: $BC \cdot KI = BH \cdot KH$.

### Lời giải

![Thi thử 1](/9i0_toan-hinh/thithu1.png)

a) Chứng minh bốn điểm $M, A, C, O$ cùng thuộc một đường tròn.

_**Chứng minh.**_

Tự chứng minh $\implies$ đpcm.

b) Qua điểm $O$ kẻ đường thẳng vuông góc với $BC$ tại $H$, cắt đường thẳng $MC$ tại $K$. Đường thẳng $AH$ cắt đường tròn $(O)$ tại $N$ $(N \neq A)$, đường thẳng $BN$ cắt $OK$ tại $I$. Chứng minh $KB$ là tiếp tuyến của đường tròn $(O)$ và $\widehat{IBK} = \widehat{HAB}$.

_**Chứng minh.**_

Ta dễ dàng thấy được $\Delta COB$ cân tại $O$, $OH$ là đường cao $\implies$ $OH$ là tia phân giác $\widehat{COB} \implies \widehat{COH} = \widehat{BOH}$.

Từ đó suy ra $\Delta COK = \Delta BOK \ \text{(c.g.c)} \implies \widehat{OCK} = \widehat{OBK} = 90^\circ \implies BK \perp OB \implies BK$ là tiếp tuyến của $(O)$.

Dễ dàng chứng minh được $\widehat{ANB} = 90^\circ$.

Suy ra $\widehat{IBK} = \widehat{HAB}$ (cùng phụ $\widehat{ABN}$).

Hoàn tất chứng minh.

c) Chứng minh: $BC \cdot KI = BH \cdot KH$.

_**Chứng minh.**_

Điều cần chứng minh tương đương với
$$
\frac{KI}{BH} = \frac{KH}{BC}
$$
Ta sẽ chứng minh hai hệ thức sau:
$$
\frac{KI}{BH} = \frac{KB}{AB} \ \ \text{và} \ \ \frac{KH}{BC} = \frac{KB}{AB}
$$
Thật vậy, ta có:
$$
\begin{cases}
\widehat{HKB} + \widehat{KBH} = 90^\circ \\
\widehat{KBH} + \widehat{HBA} = 90^\circ
\end{cases}
\implies \widehat{HKB} = \widehat{HBA}
$$
Kết hợp giả thiết (b2) $\implies \Delta IKB \sim \Delta HBA \ \text{(g.g)} \implies \frac{KI}{BH} = \frac{KB}{AB}$.

Mặt khác, ta chứng minh được $\Delta ACB$ vuông tại $C$.

$\implies \Delta BHK \sim \Delta ACB \ \text{(g.g)} \implies \frac{KH}{BC} = \frac{KB}{AB}$.

Từ đó suy ra đpcm.

## Đề thi thử HK1 số 2

### Đề bài

Cho nửa đường tròn $(O; R)$ có đường kính $AB$. Vẽ hai tiếp tuyến $Ax$, $By$ về cùng một phía với nửa đường tròn. Lấy điểm $M$ bất kì trên nửa đường tròn $(O)$, tiếp tuyến tại $M$ của $(O)$ cắt $Ax, By$ lần lượt tại $C, D$.

a) Chứng minh bốn điểm $A, C, M, O$ cùng thuộc một đường tròn.

b) Chứng minh $AC + BD = CD$ và $\frac{OC \cdot OD}{CD} = R$.

c) Gọi $N$ là giao điểm của $BM$ và $OD$; $P$ là giao điểm của $AN$ với nửa đường tròn $(O)$ $(P \neq A)$. Chứng minh $OP$ là tiếp tuyến của đường tròn đi qua ba điểm $D, P, N$.

### Lời giải

![Thi thử 2](/9i0_toan-hinh/thithu2.png)

a) Chứng minh bốn điểm $A, C, M, O$ cùng thuộc một đường tròn.

_**Chứng minh.**_

Tự chứng minh $\implies$ đpcm.

b) Chứng minh $AC + BD = CD$ và $\frac{OC \cdot OD}{CD} = R$.

_**Chứng minh.**_

Dùng tính chất 2 tiếp tuyến cắt nhau ta có: 
$
\begin{cases}
AC = MC \\
BD = MD
\end{cases}
\implies AC + BD = MC + MD = CD
$

Áp dụng tính chất 2 tiếp tuyến cắt nhau ta sẽ chứng minh được $\widehat{COD} = 90^\circ$ (dùng tính chất phân giác trong và phân giác ngoài).

Sử dụng hệ thức lượng trong $\Delta COD$ vuông tại $O$, đường cao $OM$ ta có:
$$
\begin{aligned}
OC \cdot OD &= OM \cdot CD \\
\implies \frac{OC \cdot OD}{CD} &= OM = R
\end{aligned}
$$
Hoàn tất chứng minh.

c) Gọi $N$ là giao điểm của $BM$ và $OD$; $P$ là giao điểm của $AN$ với nửa đường tròn $(O)$ $(P \neq A)$. Chứng minh $OP$ là tiếp tuyến của đường tròn đi qua ba điểm $D, P, N$.

_**Chứng minh.**_

Ta chứng minh được $OD \perp BM$ tại $N$, từ đó áp dụng hệ thức lượng tam giác vuông ta có: 
$$
\begin{aligned}
ON \cdot OD &= OB^2 \\
\implies ON \cdot OD &= OP^2 \\
\implies \frac{ON}{OP} &= \frac{OP}{OD}
\end{aligned}
$$

$\implies \Delta OPN \sim \Delta ODP \ \text{(c.g.c)} \implies \widehat{OPN} = \widehat{ODP}$.

Gọi $K$ là tâm đường tròn đi qua ba điểm $D, P, N$.

Bài toán quy về chứng minh $OP \perp KP$ tại $P$.

Gọi $H$ là trung điểm của $DN$.

Vì $\Delta KDN$ cân tại $K \implies KH$ đồng thời là đường cao và phân giác
$\implies
\begin{cases}
KH \perp DN \ \text{tại} \ H \\
\widehat{DKH} = \frac{\widehat{DKN}}{2}
\end{cases}$

Mặt khác, xét $\Delta KDP$ cân tại $K$ và $\Delta KPN$ cân tại $K$, ta có:
$$
\begin{cases}
\widehat{KDP} = \frac{180^\circ - \widehat{DKP}}{2} \\
\widehat{KPN} = \frac{180^\circ - \widehat{PKN}}{2}
\end{cases}
$$
$\implies \widehat{KDP} + \widehat{KPN} = 180^\circ - \frac{\widehat{DKP} + \widehat{PKN}}{2} = 180^\circ - \frac{\widehat{DKN}}{2}$

mà $\frac{\widehat{DKN}}{2} = \widehat{DKH} = 90^\circ - \widehat{KDH}$ nên:
$$
\begin{aligned}
\widehat{KDP} + \widehat{KPN} &= 180^\circ - (90^\circ - \widehat{KDH}) \\
\widehat{KDP} + \widehat{KPN} &= 90^\circ + \widehat{KDH} \\
(\widehat{KDP} - \widehat{KDH}) + \widehat{KPN} &= 90^\circ \\
\widehat{ODP} + \widehat{KPN} &= 90^\circ \\
\implies \widehat{OPN} + \widehat{KPN} &= 90^\circ \\
\implies \widehat{OPK} &= 90^\circ \\
\end{aligned}
$$
$\implies OP \perp KP$ tại $P \implies$ đpcm.

## Đề thi thử HK1 số 3

### Đề bài

Cho đường tròn $(O; R)$ có hai tiếp tuyến $AM, AN$ ($M$, $N$ là các tiếp điểm). Kẻ đường kính $NK$, $AK$ cắt $(O)$ tại điểm thứ hai là $I$. Từ $O$ dựng đường vuông góc $AK$ tại $E$ cắt $MN$ tại $P$.

a) Chứng minh $A, E, O, N$ cùng thuộc một đường tròn.

b) Chứng minh rằng $AM^2 = AI \cdot AK$ và $\frac{AI}{AK} = \frac{MI^2}{MK^2}$.

c) Chứng minh: $PK \parallel AN$.

### Lời giải

![Thi thử 3](/9i0_toan-hinh/thithu3.png)

a) Chứng minh $A, E, O, N$ cùng thuộc một đường tròn.

_**Chứng minh.**_

Tự chứng minh $\implies$ đpcm.

b) Chứng minh rằng $AM^2 = AI \cdot AK$ và $\frac{AI}{AK} = \frac{MI^2}{MK^2}$.

_**Chứng minh.**_

Ta sẽ sử dụng [bài toán phương tích](https://vuontoanblog.blogspot.com/2013/07/power-of-a-point.html) để chứng minh.

Thật vậy, ta có: $AI \cdot AK = OA^2 - R^2$.

Dùng định lí Pythagore trong $\Delta AMO$ vuông tại $M \implies AM^2 = OA^2 - R^2$.

$\implies AM^2 = AI \cdot AK$

Chia hai vế cho $AK^2$ ta được:
$$
\frac{AM^2}{AK^2} = \frac{AI}{AK}
$$
Khi đó, bài toán quy về việc chứng minh:
$$
\frac{AM^2}{AK^2} = \frac{MI^2}{MK^2} \iff \frac{AM}{AK} = \frac{MI}{MK}
$$
Từ $AM^2 = AI \cdot AK \implies \frac{AM}{AI} = \frac{AK}{AM}$.

$\implies \Delta AIM \sim \Delta AMK \ \text{(c.g.c)} \implies \frac{AM}{AK} = \frac{MI}{MK}$.

Đây chính là điều ta cần chứng minh.