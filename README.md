# Nhập môn An toàn và Bảo mật Thông tin — Tổng hợp Bài tập Tính toán & Lời giải Chi tiết

> **Luyện trắc nghiệm tương tác (Đúng/Sai & A/B/C/D):** Truy cập trực tiếp [**phiên bản Web (GitHub Pages)**](https://anhxuan2712.github.io/ATBMTT/) hoặc mở file [**`index.html`**](./index.html) trên trình duyệt để luyện tập toàn bộ **186 câu hỏi** (73 câu lý thuyết + 113 câu tính toán, bao phủ 1–1 đầy đủ 6 tài liệu gốc gồm 108 bài toán đầy đủ, 4 câu hỏi trung gian Hill và 1 câu hỏi riêng khóa công khai RSA) kèm chấm điểm tức thì, chế độ Đúng/Sai nhanh, thi thử tính giờ và lời giải chi tiết.

---

## Mục lục

1. [Thống kê nguồn tài liệu & số lượng bài toán](#1-thống-kê-nguồn-tài-liệu--số-lượng-bài-toán)
2. [Bảng tra cứu nhanh & Tóm tắt công thức giải tay](#2-bảng-tra-cứu-nhanh--tóm-tắt-công-thức-giải-tay)
3. [Hệ mã dịch chuyển (Caesar) — 3 bài](#3-hệ-mã-dịch-chuyển-caesar--3-bài)
4. [Hệ mã Affine — 31 bài](#4-hệ-mã-affine--31-bài)
5. [Hệ mã Vigenère — 13 bài](#5-hệ-mã-vigenère--13-bài)
6. [Hệ mã Hill (2×2 và 3×3) — 34 bài](#6-hệ-mã-hill-22-và-33--34-bài)
7. [Hệ mã Playfair — 2 bài](#7-hệ-mã-playfair--2-bài)
8. [Hệ mã RSA & Chữ ký số RSA — 25 bài](#8-hệ-mã-rsa--chữ-ký-số-rsa--25-bài)
9. [Cảnh báo & Đính chính các lỗi sai/thiếu đề trong `Answers - Quizit.online.pdf`](#9-cảnh-báo--đính-chính-các-lỗi-saithiếu-đề-trong-answers---quizitonlinepdf)

---

## 1. Thống kê nguồn tài liệu & số lượng bài toán

Toàn bộ 6 tài liệu trong workspace đã được rà soát, khử trùng lặp và kiểm chứng lại kết quả bằng Python:

| Tài liệu nguồn | Nội dung chính | Số bài tính toán gốc |
|---|---|---:|
| `Bài tập mã hoá Ceasra.docx` | Mã hóa & giải mã dịch chuyển (Caesar) | 3 |
| `Bài tập mã Vigener và mã hill guiSV namhoc2627.docx` | 14 câu Vigenère (3 trùng) + 2 câu giải mã Hill + 26 câu mã hóa Hill | 42 |
| `baitapbosungca_ma_Affine_hash_2627.docx` | 11 câu Vigenère + 26 câu Hill + 31 câu Affine + 9 câu trắc nghiệm lý thuyết MD5/Chữ ký số | 68 |
| `Bài tập RSA.docx` | 17 bài tập tạo khóa, quy trình mã-ký, mã hóa & giải mã RSA | 17 |
| `baitapluyenngay260925.docx` | 6 câu Hill (trùng Câu 42–47) + 12 câu RSA (trùng Bài 6–17) | 18 |
| `Answers - Quizit.online.pdf` | 150 thẻ trắc nghiệm (lý thuyết + bài tập Vigenère, Hill, Playfair, RSA) | ~70 |

**Tổng hợp sau khi khử trùng lặp giữa các file:**

| Chuyên đề tính toán | Số bài duy nhất | Phân loại |
|---|---:|---|
| 1. Hệ mã Caesar (dịch chuyển) | **3** | 2 mã hóa, 1 giải mã |
| 2. Hệ mã Affine | **31** | 30 mã hóa, 1 giải mã |
| 3. Hệ mã Vigenère | **13** | 6 mã hóa, 7 giải mã |
| 4. Hệ mã Hill (2×2 & 3×3) | **34** | 2 giải mã 2×2, 30 mã hóa 2×2, 2 bài 3×3 |
| 5. Hệ mã Playfair | **2** | 1 mã hóa, 1 giải mã |
| 6. Hệ mã RSA & Chữ ký số | **25** | 6 tạo khóa/tham số, 1 quy trình mã-ký, 10 mã hóa, 8 giải mã |
| **Tổng cộng** | **108** | **Đều đã kiểm chứng toán học 100%** |

---

## 2. Bảng tra cứu nhanh & Tóm tắt công thức giải tay

### 2.1. Bảng quy đổi 26 chữ cái tiếng Anh ($\mathbb{Z}_{26}$)

| Chữ cái | A | B | C | D | E | F | G | H | I | J | K | L | M |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Giá trị** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |

| Chữ cái | N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Giá trị** | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 |

### 2.2. Bảng nghịch đảo nhân modulo 26 ($a \cdot a^{-1} \equiv 1 \pmod{26}$)

Chỉ các số $a$ lẻ và không chia hết cho 13 (tức $\gcd(a, 26) = 1$) mới có nghịch đảo theo modulo 26:

| $a$ | 1 | 3 | 5 | 7 | 9 | 11 | 15 | 17 | 19 | 21 | 23 | 25 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **$a^{-1} \bmod 26$** | **1** | **9** | **21** | **15** | **3** | **19** | **7** | **23** | **11** | **5** | **17** | **25** |

### 2.3. Tóm tắt công thức từng hệ mã

- **Caesar (dịch chuyển):** Khóa $k \in \mathbb{Z}_{26}$.
  - Mã hóa: $y = (x + k) \bmod 26$
  - Giải mã: $x = (y - k) \bmod 26$ (nếu $y - k < 0$ thì cộng thêm 26)
- **Affine:** Khóa $K = (a, b)$ với $\gcd(a, 26) = 1$.
  - Mã hóa: $y = (a \cdot x + b) \bmod 26$
  - Giải mã: $x = a^{-1} \cdot (y - b) \bmod 26$
- **Vigenère:** Khóa là chuỗi $K = k_0 k_1 \dots k_{m-1}$, lặp tuần hoàn khớp độ dài văn bản.
  - Mã hóa: $y_i = (x_i + k_{i \bmod m}) \bmod 26$
  - Giải mã: $x_i = (y_i - k_{i \bmod m}) \bmod 26$
- **Hill ($2 \times 2$, quy ước đề bài: vectơ cột $y = Kx$):**
  - Mã hóa: $\begin{pmatrix} y_1 \\ y_2 \end{pmatrix} = \begin{pmatrix} k_{11} & k_{12} \\ k_{21} & k_{22} \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} \bmod 26 = \begin{pmatrix} (k_{11}x_1 + k_{12}x_2) \bmod 26 \\ (k_{21}x_1 + k_{22}x_2) \bmod 26 \end{pmatrix}$
  - Giải mã: Tìm $\det(K) = (k_{11}k_{22} - k_{12}k_{21}) \bmod 26$, tìm $(\det K)^{-1} \bmod 26$, lập ma trận nghịch đảo:
    $$K^{-1} = (\det K)^{-1} \cdot \begin{pmatrix} k_{22} & -k_{12} \\ -k_{21} & k_{11} \end{pmatrix} \bmod 26$$
    Sau đó tính $x = K^{-1} y \bmod 26$.
- **Playfair:** Lập ma trận $5 \times 5$ từ từ khóa (bỏ chữ trùng, gộp `I/J`), chia bản rõ thành từng cặp:
  - **Cùng hàng:** Mã hóa lấy chữ **bên phải** (vòng tròn); Giải mã lấy chữ **bên trái**.
  - **Cùng cột:** Mã hóa lấy chữ **bên dưới** (vòng tròn); Giải mã lấy chữ **bên trên**.
  - **Khác hàng, khác cột (hình chữ nhật):** Thay mỗi chữ bằng chữ cùng hàng với nó và cùng cột với chữ kia (mã hóa & giải mã giống nhau).
- **RSA:**
  1. Chọn hai số nguyên tố $p, q$; tính $n = p \cdot q$ và $\varphi(n) = (p - 1)(q - 1)$.
  2. Chọn $e$ sao cho $1 < e < \varphi(n)$ và $\gcd(e, \varphi(n)) = 1$. **Khóa công khai:** $PU = (n, e)$.
  3. Tìm $d = e^{-1} \bmod \varphi(n)$ bằng thuật toán Euclid mở rộng ($e \cdot d \equiv 1 \pmod{\varphi(n)}$). **Khóa bí mật:** $PR = (n, d)$.
  4. **Mã hóa:** $y = x^e \bmod n$ (dùng khóa công khai người nhận). **Giải mã:** $x = y^d \bmod n$ (dùng khóa bí mật người nhận).
  5. **Kỹ thuật tính nhanh $a^k \bmod n$ (Bình phương & Nhân):** Viết $k$ thành tổng các lũy thừa của $2$ (ví dụ $37 = 32 + 4 + 1$), tính liên tiếp $a^1, a^2, a^4, a^8, \dots \pmod n$ bằng cách bình phương kết quả trước rồi lấy dư cho $n$, cuối cùng nhân các thành phần cần dùng lại theo modulo $n$.

---

## 3. Hệ mã dịch chuyển (Caesar) — 3 bài

**Phương pháp giải:** Đổi từng chữ cái sang số $x \in [0, 25]$, cộng $k$ (khi mã hóa) hoặc trừ $k$ (khi giải mã), lấy dư theo modulo 26 rồi đổi ngược sang chữ cái.

### Caesar 1: Mã hóa `center` với khóa $k = 5$
- **Nguồn:** Bài tập mã hoá Ceasra.docx (Bài 1)
- **Đáp án:** **`HJSYJW`**
- **Các bước tính:**
  - C(2): (2+5) mod 26 = 7 mod 26 = 7 → H
  - E(4): (4+5) mod 26 = 9 mod 26 = 9 → J
  - N(13): (13+5) mod 26 = 18 mod 26 = 18 → S
  - T(19): (19+5) mod 26 = 24 mod 26 = 24 → Y
  - E(4): (4+5) mod 26 = 9 mod 26 = 9 → J
  - R(17): (17+5) mod 26 = 22 mod 26 = 22 → W

### Caesar 2: Mã hóa `moday` với khóa $k = 18$
- **Nguồn:** Bài tập mã hoá Ceasra.docx (Bài 2)
- **Đáp án:** **`EGVSQ`**
- **Các bước tính:**
  - M(12): (12+18) mod 26 = 30 mod 26 = 4 → E
  - O(14): (14+18) mod 26 = 32 mod 26 = 6 → G
  - D(3): (3+18) mod 26 = 21 mod 26 = 21 → V
  - A(0): (0+18) mod 26 = 18 mod 26 = 18 → S
  - Y(24): (24+18) mod 26 = 42 mod 26 = 16 → Q

### Caesar 3: Giải mã `HJSYJW` với khóa $k = 5$
- **Nguồn:** Bài tập mã hoá Ceasra.docx (Bài 3)
- **Đáp án:** **`CENTER`**
- **Các bước tính:**
  - H(7): (7-5) mod 26 = 2 mod 26 = 2 → C
  - J(9): (9-5) mod 26 = 4 mod 26 = 4 → E
  - S(18): (18-5) mod 26 = 13 mod 26 = 13 → N
  - Y(24): (24-5) mod 26 = 19 mod 26 = 19 → T
  - J(9): (9-5) mod 26 = 4 mod 26 = 4 → E
  - W(22): (22-5) mod 26 = 17 mod 26 = 17 → R

---

## 4. Hệ mã Affine — 31 bài

**Nguồn:** `baitapbosungca_ma_Affine_hash_2627.docx` (Câu 48 – Câu 78).

**Phương pháp giải:**
- **Mã hóa (30 câu):** Với khóa $k = (a, b)$, tính $y = (a \cdot x + b) \bmod 26$ cho từng chữ cái.
- **Giải mã (Câu 60):** Tìm $a^{-1} \bmod 26$ bằng bảng nghịch đảo hoặc Euclid mở rộng, sau đó tính $x = a^{-1} \cdot (y - b) \bmod 26$.

### Bảng tóm tắt nhanh 31 bài Affine

| Câu | Dạng | Đầu vào | Khóa $(a, b)$ | Công thức | Đáp án |
|:---:|:---:|:---:|:---:|---|:---:|
| Câu 48 | Mã hóa | `exit` | $(15, 7)$ | $y = (15x + 7) \bmod 26$ | **`POXG`** |
| Câu 49 | Mã hóa | `girl` | $(19, 7)$ | $y = (19x + 7) \bmod 26$ | **`RDSI`** |
| Câu 50 | Mã hóa | `boy` | $(17, 5)$ | $y = (17x + 5) \bmod 26$ | **`WJX`** |
| Câu 51 | Mã hóa | `pell` | $(5, 19)$ | $y = (5x + 19) \bmod 26$ | **`QNWW`** |
| Câu 52 | Mã hóa | `crip` | $(7, 11)$ | $y = (7x + 11) \bmod 26$ | **`ZAPM`** |
| Câu 53 | Mã hóa | `bear` | $(19, 3)$ | $y = (19x + 3) \bmod 26$ | **`WBDO`** |
| Câu 54 | Mã hóa | `like` | $(11, 15)$ | $y = (11x + 15) \bmod 26$ | **`GZVH`** |
| Câu 55 | Mã hóa | `phap` | $(15, 7)$ | $y = (15x + 7) \bmod 26$ | **`YIHY`** |
| Câu 56 | Mã hóa | `milu` | $(19, 9)$ | $y = (19x + 9) \bmod 26$ | **`DFKZ`** |
| Câu 57 | Mã hóa | `tea` | $(17, 11)$ | $y = (17x + 11) \bmod 26$ | **`WBL`** |
| Câu 58 | Mã hóa | `cato` | $(11, 7)$ | $y = (11x + 7) \bmod 26$ | **`DHIF`** |
| Câu 59 | Mã hóa | `small` | $(11, 3)$ | $y = (11x + 3) \bmod 26$ | **`TFDUU`** |
| Câu 60 | Giải mã | `FZR` | $(11, 15)$ | $x = 19(y - 15) \bmod 26$ | **`SIM`** |
| Câu 61 | Mã hóa | `pin` | $(15, 7)$ | $y = (15x + 7) \bmod 26$ | **`YXU`** |
| Câu 62 | Mã hóa | `clok` | $(19, 7)$ | $y = (19x + 7) \bmod 26$ | **`TINP`** |
| Câu 63 | Mã hóa | `rule` | $(11, 9)$ | $y = (11x + 9) \bmod 26$ | **`OVAB`** |
| Câu 64 | Mã hóa | `atum` | $(19, 3)$ | $y = (19x + 3) \bmod 26$ | **`DATX`** |
| Câu 65 | Mã hóa | `cell` | $(17, 3)$ | $y = (17x + 3) \bmod 26$ | **`LTII`** |
| Câu 66 | Mã hóa | `durk` | $(11, 9)$ | $y = (11x + 9) \bmod 26$ | **`QVOP`** |
| Câu 67 | Mã hóa | `baby` | $(7, 11)$ | $y = (7x + 11) \bmod 26$ | **`SLSX`** |
| Câu 68 | Mã hóa | `home` | $(3, 19)$ | $y = (3x + 19) \bmod 26$ | **`OJDF`** |
| Câu 69 | Mã hóa | `wint` | $(7, 11)$ | $y = (7x + 11) \bmod 26$ | **`JPYO`** |
| Câu 70 | Mã hóa | `jump` | $(5, 11)$ | $y = (5x + 11) \bmod 26$ | **`EHTI`** |
| Câu 71 | Mã hóa | `viet` | $(7, 13)$ | $y = (7x + 13) \bmod 26$ | **`ERPQ`** |
| Câu 72 | Mã hóa | `good` | $(11, 9)$ | $y = (11x + 9) \bmod 26$ | **`XHHQ`** |
| Câu 73 | Mã hóa | `mony` | $(5, 11)$ | $y = (5x + 11) \bmod 26$ | **`TDYB`** |
| Câu 74 | Mã hóa | `qery` | $(11, 9)$ | $y = (11x + 9) \bmod 26$ | **`DBON`** |
| Câu 75 | Mã hóa | `mini` | $(19, 5)$ | $y = (19x + 5) \bmod 26$ | **`ZBSB`** |
| Câu 76 | Mã hóa | `bye` | $(11, 9)$ | $y = (11x + 9) \bmod 26$ | **`UNB`** |
| Câu 77 | Mã hóa | `black` | $(11, 7)$ | $y = (11x + 7) \bmod 26$ | **`SYHDN`** |
| Câu 78 | Mã hóa | `beg` | $(23, 5)$ | $y = (23x + 5) \bmod 26$ | **`CTN`** |

### Lời giải chi tiết từng bài Affine

- **Câu 48** — Mã hóa `exit`, $k = (15, 7)$ $\Rightarrow$ **`POXG`**
  - E(4): (15×4+7) mod 26 = 67 mod 26 = 15 → P ; X(23): (15×23+7) mod 26 = 352 mod 26 = 14 → O ; I(8): (15×8+7) mod 26 = 127 mod 26 = 23 → X ; T(19): (15×19+7) mod 26 = 292 mod 26 = 6 → G
- **Câu 49** — Mã hóa `girl`, $k = (19, 7)$ $\Rightarrow$ **`RDSI`**
  - G(6): (19×6+7) mod 26 = 121 mod 26 = 17 → R ; I(8): (19×8+7) mod 26 = 159 mod 26 = 3 → D ; R(17): (19×17+7) mod 26 = 330 mod 26 = 18 → S ; L(11): (19×11+7) mod 26 = 216 mod 26 = 8 → I
- **Câu 50** — Mã hóa `boy`, $k = (17, 5)$ $\Rightarrow$ **`WJX`**
  - B(1): (17×1+5) mod 26 = 22 mod 26 = 22 → W ; O(14): (17×14+5) mod 26 = 243 mod 26 = 9 → J ; Y(24): (17×24+5) mod 26 = 413 mod 26 = 23 → X
- **Câu 51** — Mã hóa `pell`, $k = (5, 19)$ $\Rightarrow$ **`QNWW`**
  - P(15): (5×15+19) mod 26 = 94 mod 26 = 16 → Q ; E(4): (5×4+19) mod 26 = 39 mod 26 = 13 → N ; L(11): (5×11+19) mod 26 = 74 mod 26 = 22 → W ; L(11): (5×11+19) mod 26 = 74 mod 26 = 22 → W
- **Câu 52** — Mã hóa `crip`, $k = (7, 11)$ $\Rightarrow$ **`ZAPM`**
  - C(2): (7×2+11) mod 26 = 25 mod 26 = 25 → Z ; R(17): (7×17+11) mod 26 = 130 mod 26 = 0 → A ; I(8): (7×8+11) mod 26 = 67 mod 26 = 15 → P ; P(15): (7×15+11) mod 26 = 116 mod 26 = 12 → M
- **Câu 53** — Mã hóa `bear`, $k = (19, 3)$ $\Rightarrow$ **`WBDO`**
  - B(1): (19×1+3) mod 26 = 22 mod 26 = 22 → W ; E(4): (19×4+3) mod 26 = 79 mod 26 = 1 → B ; A(0): (19×0+3) mod 26 = 3 mod 26 = 3 → D ; R(17): (19×17+3) mod 26 = 326 mod 26 = 14 → O
- **Câu 54** — Mã hóa `like`, $k = (11, 15)$ $\Rightarrow$ **`GZVH`**
  - L(11): (11×11+15) mod 26 = 136 mod 26 = 6 → G ; I(8): (11×8+15) mod 26 = 103 mod 26 = 25 → Z ; K(10): (11×10+15) mod 26 = 125 mod 26 = 21 → V ; E(4): (11×4+15) mod 26 = 59 mod 26 = 7 → H
- **Câu 55** — Mã hóa `phap`, $k = (15, 7)$ $\Rightarrow$ **`YIHY`**
  - P(15): (15×15+7) mod 26 = 232 mod 26 = 24 → Y ; H(7): (15×7+7) mod 26 = 112 mod 26 = 8 → I ; A(0): (15×0+7) mod 26 = 7 mod 26 = 7 → H ; P(15): (15×15+7) mod 26 = 232 mod 26 = 24 → Y
- **Câu 56** — Mã hóa `milu`, $k = (19, 9)$ $\Rightarrow$ **`DFKZ`**
  - M(12): (19×12+9) mod 26 = 237 mod 26 = 3 → D ; I(8): (19×8+9) mod 26 = 161 mod 26 = 5 → F ; L(11): (19×11+9) mod 26 = 218 mod 26 = 10 → K ; U(20): (19×20+9) mod 26 = 389 mod 26 = 25 → Z
- **Câu 57** — Mã hóa `tea`, $k = (17, 11)$ $\Rightarrow$ **`WBL`**
  - T(19): (17×19+11) mod 26 = 334 mod 26 = 22 → W ; E(4): (17×4+11) mod 26 = 79 mod 26 = 1 → B ; A(0): (17×0+11) mod 26 = 11 mod 26 = 11 → L
- **Câu 58** — Mã hóa `cato`, $k = (11, 7)$ $\Rightarrow$ **`DHIF`**
  - C(2): (11×2+7) mod 26 = 29 mod 26 = 3 → D ; A(0): (11×0+7) mod 26 = 7 mod 26 = 7 → H ; T(19): (11×19+7) mod 26 = 216 mod 26 = 8 → I ; O(14): (11×14+7) mod 26 = 161 mod 26 = 5 → F
- **Câu 59** — Mã hóa `small`, $k = (11, 3)$ $\Rightarrow$ **`TFDUU`**
  - S(18): (11×18+3) mod 26 = 201 mod 26 = 19 → T ; M(12): (11×12+3) mod 26 = 135 mod 26 = 5 → F ; A(0): (11×0+3) mod 26 = 3 mod 26 = 3 → D ; L(11): (11×11+3) mod 26 = 124 mod 26 = 20 → U ; L(11): (11×11+3) mod 26 = 124 mod 26 = 20 → U
- **Câu 60 (Giải mã)** — Giải mã bản mã `FZR`, $k = (11, 15)$ $\Rightarrow$ **`SIM`**
  - **Bước 1 (Tìm nghịch đảo $a^{-1} \bmod 26$):** Ta có $a = 11$. Tìm $11^{-1} \bmod 26$:
    - Euclid mở rộng: $26 = 2 \times 11 + 4$; $11 = 2 \times 4 + 3$; $4 = 1 \times 3 + 1$.
    - Thế ngược: $1 = 4 - 3 = 4 - (11 - 2\times 4) = 3\times 4 - 11 = 3(26 - 2\times 11) - 11 = 3\times 26 - 7\times 11$.
    - Suy ra $11^{-1} \equiv -7 \equiv 19 \pmod{26}$ (kiểm tra: $11 \times 19 = 209 = 8 \times 26 + 1 \equiv 1 \pmod{26}$).
  - **Bước 2 (Tính từng ký tự theo $x = 19(y - 15) \bmod 26$):**
    - F(5): 19×(5-15) mod 26 = -190 mod 26 = 18 → S
    - Z(25): 19×(25-15) mod 26 = 190 mod 26 = 8 → I
    - R(17): 19×(17-15) mod 26 = 38 mod 26 = 12 → M
- **Câu 61** — Mã hóa `pin`, $k = (15, 7)$ $\Rightarrow$ **`YXU`**
  - P(15): (15×15+7) mod 26 = 232 mod 26 = 24 → Y ; I(8): (15×8+7) mod 26 = 127 mod 26 = 23 → X ; N(13): (15×13+7) mod 26 = 202 mod 26 = 20 → U
- **Câu 62** — Mã hóa `clok`, $k = (19, 7)$ $\Rightarrow$ **`TINP`**
  - C(2): (19×2+7) mod 26 = 45 mod 26 = 19 → T ; L(11): (19×11+7) mod 26 = 216 mod 26 = 8 → I ; O(14): (19×14+7) mod 26 = 273 mod 26 = 13 → N ; K(10): (19×10+7) mod 26 = 197 mod 26 = 15 → P
- **Câu 63** — Mã hóa `rule`, $k = (11, 9)$ $\Rightarrow$ **`OVAB`**
  - R(17): (11×17+9) mod 26 = 196 mod 26 = 14 → O ; U(20): (11×20+9) mod 26 = 229 mod 26 = 21 → V ; L(11): (11×11+9) mod 26 = 130 mod 26 = 0 → A ; E(4): (11×4+9) mod 26 = 53 mod 26 = 1 → B
- **Câu 64** — Mã hóa `atum`, $k = (19, 3)$ $\Rightarrow$ **`DATX`**
  - A(0): (19×0+3) mod 26 = 3 mod 26 = 3 → D ; T(19): (19×19+3) mod 26 = 364 mod 26 = 0 → A ; U(20): (19×20+3) mod 26 = 383 mod 26 = 19 → T ; M(12): (19×12+3) mod 26 = 231 mod 26 = 23 → X
- **Câu 65** — Mã hóa `cell`, $k = (17, 3)$ $\Rightarrow$ **`LTII`**
  - C(2): (17×2+3) mod 26 = 37 mod 26 = 11 → L ; E(4): (17×4+3) mod 26 = 71 mod 26 = 19 → T ; L(11): (17×11+3) mod 26 = 190 mod 26 = 8 → I ; L(11): (17×11+3) mod 26 = 190 mod 26 = 8 → I
- **Câu 66** — Mã hóa `durk`, $k = (11, 9)$ $\Rightarrow$ **`QVOP`**
  - D(3): (11×3+9) mod 26 = 42 mod 26 = 16 → Q ; U(20): (11×20+9) mod 26 = 229 mod 26 = 21 → V ; R(17): (11×17+9) mod 26 = 196 mod 26 = 14 → O ; K(10): (11×10+9) mod 26 = 119 mod 26 = 15 → P
- **Câu 67** — Mã hóa `baby`, $k = (7, 11)$ $\Rightarrow$ **`SLSX`**
  - B(1): (7×1+11) mod 26 = 18 mod 26 = 18 → S ; A(0): (7×0+11) mod 26 = 11 mod 26 = 11 → L ; B(1): (7×1+11) mod 26 = 18 mod 26 = 18 → S ; Y(24): (7×24+11) mod 26 = 179 mod 26 = 23 → X
- **Câu 68** — Mã hóa `home`, $k = (3, 19)$ $\Rightarrow$ **`OJDF`**
  - H(7): (3×7+19) mod 26 = 40 mod 26 = 14 → O ; O(14): (3×14+19) mod 26 = 61 mod 26 = 9 → J ; M(12): (3×12+19) mod 26 = 55 mod 26 = 3 → D ; E(4): (3×4+19) mod 26 = 31 mod 26 = 5 → F
- **Câu 69** — Mã hóa `wint`, $k = (7, 11)$ $\Rightarrow$ **`JPYO`**
  - W(22): (7×22+11) mod 26 = 165 mod 26 = 9 → J ; I(8): (7×8+11) mod 26 = 67 mod 26 = 15 → P ; N(13): (7×13+11) mod 26 = 102 mod 26 = 24 → Y ; T(19): (7×19+11) mod 26 = 144 mod 26 = 14 → O
- **Câu 70** — Mã hóa `jump`, $k = (5, 11)$ $\Rightarrow$ **`EHTI`**
  - J(9): (5×9+11) mod 26 = 56 mod 26 = 4 → E ; U(20): (5×20+11) mod 26 = 111 mod 26 = 7 → H ; M(12): (5×12+11) mod 26 = 71 mod 26 = 19 → T ; P(15): (5×15+11) mod 26 = 86 mod 26 = 8 → I
- **Câu 71** — Mã hóa `viet`, $k = (7, 13)$ $\Rightarrow$ **`ERPQ`**
  - V(21): (7×21+13) mod 26 = 160 mod 26 = 4 → E ; I(8): (7×8+13) mod 26 = 69 mod 26 = 17 → R ; E(4): (7×4+13) mod 26 = 41 mod 26 = 15 → P ; T(19): (7×19+13) mod 26 = 146 mod 26 = 16 → Q
- **Câu 72** — Mã hóa `good`, $k = (11, 9)$ $\Rightarrow$ **`XHHQ`**
  - G(6): (11×6+9) mod 26 = 75 mod 26 = 23 → X ; O(14): (11×14+9) mod 26 = 163 mod 26 = 7 → H ; O(14): (11×14+9) mod 26 = 163 mod 26 = 7 → H ; D(3): (11×3+9) mod 26 = 42 mod 26 = 16 → Q
- **Câu 73** — Mã hóa `mony`, $k = (5, 11)$ $\Rightarrow$ **`TDYB`**
  - M(12): (5×12+11) mod 26 = 71 mod 26 = 19 → T ; O(14): (5×14+11) mod 26 = 81 mod 26 = 3 → D ; N(13): (5×13+11) mod 26 = 76 mod 26 = 24 → Y ; Y(24): (5×24+11) mod 26 = 131 mod 26 = 1 → B
- **Câu 74** — Mã hóa `qery`, $k = (11, 9)$ $\Rightarrow$ **`DBON`**
  - Q(16): (11×16+9) mod 26 = 185 mod 26 = 3 → D ; E(4): (11×4+9) mod 26 = 53 mod 26 = 1 → B ; R(17): (11×17+9) mod 26 = 196 mod 26 = 14 → O ; Y(24): (11×24+9) mod 26 = 273 mod 26 = 13 → N
- **Câu 75** — Mã hóa `mini`, $k = (19, 5)$ $\Rightarrow$ **`ZBSB`**
  - M(12): (19×12+5) mod 26 = 233 mod 26 = 25 → Z ; I(8): (19×8+5) mod 26 = 157 mod 26 = 1 → B ; N(13): (19×13+5) mod 26 = 252 mod 26 = 18 → S ; I(8): (19×8+5) mod 26 = 157 mod 26 = 1 → B
- **Câu 76** — Mã hóa `bye`, $k = (11, 9)$ $\Rightarrow$ **`UNB`**
  - B(1): (11×1+9) mod 26 = 20 mod 26 = 20 → U ; Y(24): (11×24+9) mod 26 = 273 mod 26 = 13 → N ; E(4): (11×4+9) mod 26 = 53 mod 26 = 1 → B
- **Câu 77** — Mã hóa `black`, $k = (11, 7)$ $\Rightarrow$ **`SYHDN`**
  - B(1): (11×1+7) mod 26 = 18 mod 26 = 18 → S ; L(11): (11×11+7) mod 26 = 128 mod 26 = 24 → Y ; A(0): (11×0+7) mod 26 = 7 mod 26 = 7 → H ; C(2): (11×2+7) mod 26 = 29 mod 26 = 3 → D ; K(10): (11×10+7) mod 26 = 117 mod 26 = 13 → N
- **Câu 78** — Mã hóa `beg`, $k = (23, 5)$ $\Rightarrow$ **`CTN`**
  - B(1): (23×1+5) mod 26 = 28 mod 26 = 2 → C ; E(4): (23×4+5) mod 26 = 97 mod 26 = 19 → T ; G(6): (23×6+5) mod 26 = 143 mod 26 = 13 → N

---

## 5. Hệ mã Vigenère — 13 bài

**Phương pháp giải:** Lặp lại từ khóa cho đủ độ dài văn bản, đổi cả văn bản và khóa sang số $0\dots 25$. Mã hóa dùng phép cộng $(x_i + k_i) \bmod 26$, giải mã dùng phép trừ $(y_i - k_i) \bmod 26$.

### Bảng tóm tắt 13 bài Vigenère duy nhất

| STT | Dạng | Đầu vào | Khóa $k$ | Khóa lặp | Đáp án | Nguồn |
|:---:|:---:|:---:|:---:|:---:|:---:|---|
| 1 | Mã hóa | `viet` | `USE` | `USEU` | **`PAIN`** | Vigener & Hill (Câu 5); Bổ sung (Câu 11); Quizit PDF (tr.2, 4) |
| 2 | Mã hóa | `hoa` | `BYE` | `BYE` | **`IME`** | Vigener & Hill (Câu 6); Bổ sung (Câu 12); Quizit PDF (tr.3, 4) |
| 3 | Mã hóa | `sach` | `READ` | `READ` | **`JECK`** | Vigener & Hill (Câu 7); Bổ sung (Câu 13); Quizit PDF (tr.3, 4–5) |
| 4 | Mã hóa | `hill` | `LEO` | `LEOL` | **`SMZW`** | Vigener & Hill (Câu 8); Bổ sung (Câu 14) |
| 5 | Mã hóa | `nhai` | `HOA` | `HOAH` | **`UVAP`** | Vigener & Hill (Câu 9); Bổ sung (Câu 15); Quizit PDF (tr.5) |
| 6 | Mã hóa | `SANFOUNDRY` | `HELLO` | `HELLOHELLO` | **`ZEYQCBROCM`** | Quizit PDF (tr.34) |
| 7 | Giải mã | `ICVM` | `GO` | `GOGO` | **`COPY`** | Vigener & Hill (Câu 1, 10); Bổ sung (Câu 16); Quizit PDF (tr.5) |
| 8 | Giải mã | `RXVA` | `KP` | `KPKP` | **`HILL`** | Vigener & Hill (Câu 3, 11); Bổ sung (Câu 17); Quizit PDF (tr.5) |
| 9 | Giải mã | `JZOP` | `CL` | `CLCL` | **`HOME`** | Vigener & Hill (Câu 12); Bổ sung (Câu 18); Quizit PDF (tr.6) |
| 10 | Giải mã | `PMGQ` | `AM` | `AMAM` | **`PAGE`** | Vigener & Hill (Câu 2, 13); Bổ sung (Câu 19); Quizit PDF (tr.6) |
| 11 | Giải mã | `AGTA` | `AM` | `AMAM` | **`AUTO`** | Vigener & Hill (Câu 14); Bổ sung (Câu 20) |
| 12 | Giải mã | `OEUH` | `HE` | `HEHE` | **`HAND`** | Vigener & Hill (Câu 15); Bổ sung (Câu 21); Quizit PDF (tr.6) |
| 13 | Giải mã | `PROTO` | `HELLO` | `HELLO` | **`INDIA`** | Quizit PDF (tr.33) |

### Lời giải chi tiết từng bài Vigenère

- **Vigenère 1 (Mã hóa):** `viet` với khóa `USE` (lặp thành `USEU`) $\Rightarrow$ **`PAIN`**
  - V(21) + U(20) = 41 ≡ 15 (P) ; I(8) + S(18) = 26 ≡ 0 (A) ; E(4) + E(4) = 8 ≡ 8 (I) ; T(19) + U(20) = 39 ≡ 13 (N)
- **Vigenère 2 (Mã hóa):** `hoa` với khóa `BYE` (lặp thành `BYE`) $\Rightarrow$ **`IME`**
  - H(7) + B(1) = 8 ≡ 8 (I) ; O(14) + Y(24) = 38 ≡ 12 (M) ; A(0) + E(4) = 4 ≡ 4 (E)
- **Vigenère 3 (Mã hóa):** `sach` với khóa `READ` (lặp thành `READ`) $\Rightarrow$ **`JECK`**
  - S(18) + R(17) = 35 ≡ 9 (J) ; A(0) + E(4) = 4 ≡ 4 (E) ; C(2) + A(0) = 2 ≡ 2 (C) ; H(7) + D(3) = 10 ≡ 10 (K)
- **Vigenère 4 (Mã hóa):** `hill` với khóa `LEO` (lặp thành `LEOL`) $\Rightarrow$ **`SMZW`**
  - H(7) + L(11) = 18 ≡ 18 (S) ; I(8) + E(4) = 12 ≡ 12 (M) ; L(11) + O(14) = 25 ≡ 25 (Z) ; L(11) + L(11) = 22 ≡ 22 (W)
- **Vigenère 5 (Mã hóa):** `nhai` với khóa `HOA` (lặp thành `HOAH`) $\Rightarrow$ **`UVAP`**
  - N(13) + H(7) = 20 ≡ 20 (U) ; H(7) + O(14) = 21 ≡ 21 (V) ; A(0) + A(0) = 0 ≡ 0 (A) ; I(8) + H(7) = 15 ≡ 15 (P)
- **Vigenère 6 (Mã hóa):** `SANFOUNDRY` với khóa `HELLO` (lặp thành `HELLOHELLO`) $\Rightarrow$ **`ZEYQCBROCM`**
  - S(18) + H(7) = 25 ≡ 25 (Z) ; A(0) + E(4) = 4 ≡ 4 (E) ; N(13) + L(11) = 24 ≡ 24 (Y) ; F(5) + L(11) = 16 ≡ 16 (Q) ; O(14) + O(14) = 28 ≡ 2 (C) ; U(20) + H(7) = 27 ≡ 1 (B) ; N(13) + E(4) = 17 ≡ 17 (R) ; D(3) + L(11) = 14 ≡ 14 (O) ; R(17) + L(11) = 28 ≡ 2 (C) ; Y(24) + O(14) = 38 ≡ 12 (M)
- **Vigenère 7 (Giải mã):** `ICVM` với khóa `GO` (lặp thành `GOGO`) $\Rightarrow$ **`COPY`**
  - I(8) - G(6) = 2 ≡ 2 (C) ; C(2) - O(14) = -12 ≡ 14 (O) ; V(21) - G(6) = 15 ≡ 15 (P) ; M(12) - O(14) = -2 ≡ 24 (Y)
- **Vigenère 8 (Giải mã):** `RXVA` với khóa `KP` (lặp thành `KPKP`) $\Rightarrow$ **`HILL`**
  - R(17) - K(10) = 7 ≡ 7 (H) ; X(23) - P(15) = 8 ≡ 8 (I) ; V(21) - K(10) = 11 ≡ 11 (L) ; A(0) - P(15) = -15 ≡ 11 (L)
- **Vigenère 9 (Giải mã):** `JZOP` với khóa `CL` (lặp thành `CLCL`) $\Rightarrow$ **`HOME`**
  - J(9) - C(2) = 7 ≡ 7 (H) ; Z(25) - L(11) = 14 ≡ 14 (O) ; O(14) - C(2) = 12 ≡ 12 (M) ; P(15) - L(11) = 4 ≡ 4 (E)
- **Vigenère 10 (Giải mã):** `PMGQ` với khóa `AM` (lặp thành `AMAM`) $\Rightarrow$ **`PAGE`**
  - P(15) - A(0) = 15 ≡ 15 (P) ; M(12) - M(12) = 0 ≡ 0 (A) ; G(6) - A(0) = 6 ≡ 6 (G) ; Q(16) - M(12) = 4 ≡ 4 (E)
- **Vigenère 11 (Giải mã):** `AGTA` với khóa `AM` (lặp thành `AMAM`) $\Rightarrow$ **`AUTO`**
  - A(0) - A(0) = 0 ≡ 0 (A) ; G(6) - M(12) = -6 ≡ 20 (U) ; T(19) - A(0) = 19 ≡ 19 (T) ; A(0) - M(12) = -12 ≡ 14 (O)
- **Vigenère 12 (Giải mã):** `OEUH` với khóa `HE` (lặp thành `HEHE`) $\Rightarrow$ **`HAND`**
  - O(14) - H(7) = 7 ≡ 7 (H) ; E(4) - E(4) = 0 ≡ 0 (A) ; U(20) - H(7) = 13 ≡ 13 (N) ; H(7) - E(4) = 3 ≡ 3 (D)
- **Vigenère 13 (Giải mã):** `PROTO` với khóa `HELLO` (lặp thành `HELLO`) $\Rightarrow$ **`INDIA`**
  - P(15) - H(7) = 8 ≡ 8 (I) ; R(17) - E(4) = 13 ≡ 13 (N) ; O(14) - L(11) = 3 ≡ 3 (D) ; T(19) - L(11) = 8 ≡ 8 (I) ; O(14) - O(14) = 0 ≡ 0 (A)

---

## 6. Hệ mã Hill (2×2 và 3×3) — 34 bài

**Quy ước chung trong toàn bộ đề bài của môn học:** $A = 0, B = 1, \dots, Z = 25$; bản rõ và bản mã là **vectơ cột**; hàm mã hóa là $y = Kx \bmod 26$ và hàm giải mã là $x = K^{-1}y \bmod 26$.

### 6.1. Giải mã Hill 2×2 — 2 bài

#### Hill Giải mã 1 (Bài 16): Giải mã `SW` với khóa $K = \begin{pmatrix} 7 & 2 \\ 3 & 3 \end{pmatrix}$
- **Nguồn:** Vigener & Hill (Bài 16)
- **Đáp án (theo chuẩn $y = Kx$):** **`SY`** *(lưu ý: nếu tính theo quy ước vectơ hàng $y = xK$ thì kết quả là `UU`)*
- **Lời giải chi tiết 4 bước:**
  1. **Tính định thức $\det(K) \bmod 26$:** $\det(K) = 7 \times 3 - 2 \times 3 = 15 \equiv 15 \pmod{26}$.
     Vì $\gcd(15, 26) = 1$ nên $K$ khả nghịch theo modulo 26.
  2. **Tìm nghịch đảo định thức $(\det K)^{-1} \bmod 26$:** Ta có $15^{-1} \equiv 7 \pmod{26}$ (vì $15 \times 7 = 105 = 4 \times 26 + 1$).
  3. **Tìm ma trận nghịch đảo $K^{-1} \bmod 26$:**
     $$K^{-1} = 7 \cdot \begin{pmatrix} 3 & -2 \\ -3 & 7 \end{pmatrix} \bmod 26 = \begin{pmatrix} 21 & 12 \\ 5 & 23 \end{pmatrix}$$
  4. **Nhân $x = K^{-1} y \bmod 26$** với $y = \begin{pmatrix} 18 \\ 22 \end{pmatrix}$ (`S=18, W=22`):
     - $x_1 = (21\times 18 + 12\times 22) \bmod 26 = 642 \bmod 26 = 18 \rightarrow$ **`S`**
     - $x_2 = (5\times 18 + 23\times 22) \bmod 26 = 596 \bmod 26 = 24 \rightarrow$ **`Y`**

#### Hill Giải mã 2 (Bài 17): Giải mã `EC` với khóa $K = \begin{pmatrix} 8 & 3 \\ 7 & 3 \end{pmatrix}$
- **Nguồn:** Vigener & Hill (Bài 17)
- **Đáp án (theo chuẩn $y = Kx$):** **`CW`** *(lưu ý: nếu tính theo quy ước vectơ hàng $y = xK$ thì kết quả là `IK`)*
- **Lời giải chi tiết 4 bước:**
  1. **Tính định thức $\det(K) \bmod 26$:** $\det(K) = 8 \times 3 - 3 \times 7 = 3 \equiv 3 \pmod{26}$.
     Vì $\gcd(3, 26) = 1$ nên $K$ khả nghịch theo modulo 26.
  2. **Tìm nghịch đảo định thức $(\det K)^{-1} \bmod 26$:** Ta có $3^{-1} \equiv 9 \pmod{26}$ (vì $3 \times 9 = 27 = 1 \times 26 + 1$).
  3. **Tìm ma trận nghịch đảo $K^{-1} \bmod 26$:**
     $$K^{-1} = 9 \cdot \begin{pmatrix} 3 & -3 \\ -7 & 8 \end{pmatrix} \bmod 26 = \begin{pmatrix} 1 & 25 \\ 15 & 20 \end{pmatrix}$$
  4. **Nhân $x = K^{-1} y \bmod 26$** với $y = \begin{pmatrix} 4 \\ 2 \end{pmatrix}$ (`E=4, C=2`):
     - $x_1 = (1\times 4 + 25\times 2) \bmod 26 = 54 \bmod 26 = 2 \rightarrow$ **`C`**
     - $x_2 = (15\times 4 + 20\times 2) \bmod 26 = 100 \bmod 26 = 22 \rightarrow$ **`W`**

### 6.2. Mã hóa Hill 2×2 — 30 bài (26 bài trong `.docx` + 4 biến thể trong `Quizit PDF`)

> **Lưu ý quan trọng:** Trong file `Answers - Quizit.online.pdf` (trang 7–17), toàn bộ ma trận khóa $K$ bị lỗi hiển thị trống khi xuất PDF. Dưới đây đã **khôi phục 100% ma trận khóa chính xác** từ các file `.docx` gốc và kiểm chứng lại phép nhân ma trận cho từng câu.

| STT | Bản rõ $x$ | Vectơ $(x_1, x_2)^T$ | Ma trận khóa $K$ | Phép tính $Kx$ | Kết quả $\bmod 26$ | Bản mã | Nguồn |
|:---:|:---:|:---:|:---:|---|:---:|:---:|---|
| Câu 22 | `ha` | $(7, 0)^T$ | `[[11, 8], [3, 7]]` | $(11\cdot7+8\cdot0=77;\ 3\cdot7+7\cdot0=21)$ | $(25, 21)^T$ | **`ZV`** | Vigener & Hill (18); Bổ sung (22); Quizit PDF (tr.7 - ghi nhầm 'hi') |
| Câu 23 | `bu` | $(1, 20)^T$ | `[[7, 9], [2, 3]]` | $(7\cdot1+9\cdot20=187;\ 2\cdot1+3\cdot20=62)$ | $(5, 10)^T$ | **`FK`** | Vigener & Hill (19); Bổ sung (23); Quizit PDF (tr.7) |
| Câu 24 | `so` | $(18, 14)^T$ | `[[7, 2], [3, 3]]` | $(7\cdot18+2\cdot14=154;\ 3\cdot18+3\cdot14=96)$ | $(24, 18)^T$ | **`YS`** | Vigener & Hill (20); Bổ sung (24); Quizit PDF (tr.8 - ghi 'sô') |
| Câu 25 | `ve` | $(21, 4)^T$ | `[[7, 1], [2, 1]]` | $(7\cdot21+1\cdot4=151;\ 2\cdot21+1\cdot4=46)$ | $(21, 20)^T$ | **`VU`** | Vigener & Hill (21); Bổ sung (25); Quizit PDF (tr.8) |
| Câu 26 | `ry` | $(17, 24)^T$ | `[[7, 1], [2, 1]]` | $(7\cdot17+1\cdot24=143;\ 2\cdot17+1\cdot24=58)$ | $(13, 6)^T$ | **`NG`** | Vigener & Hill (22); Bổ sung (26); Quizit PDF (tr.8) |
| Câu 27 | `le` | $(11, 4)^T$ | `[[6, 5], [1, 2]]` | $(6\cdot11+5\cdot4=86;\ 1\cdot11+2\cdot4=19)$ | $(8, 19)^T$ | **`IT`** | Vigener & Hill (23); Bổ sung (27) |
| Câu 28 | `la` | $(11, 0)^T$ | `[[8, 11], [1, 2]]` | $(8\cdot11+11\cdot0=88;\ 1\cdot11+2\cdot0=11)$ | $(10, 11)^T$ | **`KL`** | Vigener & Hill (24); Bổ sung (28); Quizit PDF (tr.9) |
| Câu 29 | `qt` | $(16, 19)^T$ | `[[3, 2], [8, 7]]` | $(3\cdot16+2\cdot19=86;\ 8\cdot16+7\cdot19=261)$ | $(8, 1)^T$ | **`IB`** | Vigener & Hill (25); Bổ sung (29); Quizit PDF (tr.9) |
| Câu 30 | `hy` | $(7, 24)^T$ | `[[8, 1], [11, 2]]` | $(8\cdot7+1\cdot24=80;\ 11\cdot7+2\cdot24=125)$ | $(2, 21)^T$ | **`CV`** | Vigener & Hill (26); Bổ sung (30); Quizit PDF (tr.10) |
| Câu 31 | `ka` | $(10, 0)^T$ | `[[9, 7], [3, 4]]` | $(9\cdot10+7\cdot0=90;\ 3\cdot10+4\cdot0=30)$ | $(12, 4)^T$ | **`ME`** | Vigener & Hill (27); Bổ sung (31); Quizit PDF (tr.10, 11) |
| Câu 32 | `hi` | $(7, 8)^T$ | `[[8, 1], [5, 1]]` | $(8\cdot7+1\cdot8=64;\ 5\cdot7+1\cdot8=43)$ | $(12, 17)^T$ | **`MR`** | Vigener & Hill (28); Bổ sung (32) |
| Câu 33 | `gx` | $(6, 23)^T$ | `[[8, 3], [5, 3]]` | $(8\cdot6+3\cdot23=117;\ 5\cdot6+3\cdot23=99)$ | $(13, 21)^T$ | **`NV`** | Vigener & Hill (29); Bổ sung (33); Quizit PDF (tr.12) |
| Câu 34 | `hp` | $(7, 15)^T$ | `[[8, 5], [3, 4]]` | $(8\cdot7+5\cdot15=131;\ 3\cdot7+4\cdot15=81)$ | $(1, 3)^T$ | **`BD`** | Vigener & Hill (30); Bổ sung (34); Quizit PDF (tr.13) |
| Câu 35 | `le` | $(11, 4)^T$ | `[[7, 1], [2, 1]]` | $(7\cdot11+1\cdot4=81;\ 2\cdot11+1\cdot4=26)$ | $(3, 0)^T$ | **`DA`** | Vigener & Hill (31); Bổ sung (35); Quizit PDF (tr.13) |
| Câu 36 | `jo` | $(9, 14)^T$ | `[[9, 3], [5, 2]]` | $(9\cdot9+3\cdot14=123;\ 5\cdot9+2\cdot14=73)$ | $(19, 21)^T$ | **`TV`** | Vigener & Hill (Câu 31); Bổ sung (36); Quizit PDF (tr.13) |
| Câu 37 | `ga` | $(6, 0)^T$ | `[[8, 5], [3, 3]]` | $(8\cdot6+5\cdot0=48;\ 3\cdot6+3\cdot0=18)$ | $(22, 18)^T$ | **`WS`** | Vigener & Hill (Câu 32); Bổ sung (37); Quizit PDF (tr.13–14) |
| Câu 38 | `ju` | $(9, 20)^T$ | `[[9, 3], [2, 1]]` | $(9\cdot9+3\cdot20=141;\ 2\cdot9+1\cdot20=38)$ | $(11, 12)^T$ | **`LM`** | Vigener & Hill (Câu 33); Bổ sung (38); Quizit PDF (tr.15) |
| Câu 39 | `na` | $(13, 0)^T$ | `[[11, 2], [3, 1]]` | $(11\cdot13+2\cdot0=143;\ 3\cdot13+1\cdot0=39)$ | $(13, 13)^T$ | **`NN`** | Vigener & Hill (Câu 34); Bổ sung (39); Quizit PDF (tr.15) |
| Câu 40 | `fi` | $(5, 8)^T$ | `[[10, 1], [3, 1]]` | $(10\cdot5+1\cdot8=58;\ 3\cdot5+1\cdot8=23)$ | $(6, 23)^T$ | **`GX`** | Vigener & Hill (Câu 35); Bổ sung (40); Quizit PDF (tr.15) |
| Câu 41 | `hd` | $(7, 3)^T$ | `[[2, 3], [3, 9]]` | $(2\cdot7+3\cdot3=23;\ 3\cdot7+9\cdot3=48)$ | $(23, 22)^T$ | **`XW`** | Vigener & Hill (Câu 36); Bổ sung (41); Quizit PDF (tr.16) |
| Câu 42 | `ky` | $(10, 24)^T$ | `[[8, 3], [1, 1]]` | $(8\cdot10+3\cdot24=152;\ 1\cdot10+1\cdot24=34)$ | $(22, 8)^T$ | **`WI`** | Vigener & Hill (Câu 37); Bổ sung (42); Luyện 26/09 (42); Quizit PDF (tr.16 - ghi nhầm MI) |
| Câu 43 | `ie` | $(8, 4)^T$ | `[[3, 1], [1, 2]]` | $(3\cdot8+1\cdot4=28;\ 1\cdot8+2\cdot4=16)$ | $(2, 16)^T$ | **`CQ`** | Vigener & Hill (Câu 38); Bổ sung (43); Luyện 26/09 (43); Quizit PDF (tr.16) |
| Câu 44 | `ro` | $(17, 14)^T$ | `[[8, 5], [1, 2]]` | $(8\cdot17+5\cdot14=206;\ 1\cdot17+2\cdot14=45)$ | $(24, 19)^T$ | **`YT`** | Vigener & Hill (Câu 39); Bổ sung (44); Luyện 26/09 (44); Quizit PDF (tr.16–17) |
| Câu 45 | `ko` | $(10, 14)^T$ | `[[8, 3], [1, 1]]` | $(8\cdot10+3\cdot14=122;\ 1\cdot10+1\cdot14=24)$ | $(18, 24)^T$ | **`SY`** | Vigener & Hill (Câu 40); Bổ sung (45); Luyện 26/09 (45); Quizit PDF (tr.17) |
| Câu 46 | `ma` | $(12, 0)^T$ | `[[7, 2], [8, 3]]` | $(7\cdot12+2\cdot0=84;\ 8\cdot12+3\cdot0=96)$ | $(6, 18)^T$ | **`GS`** | Vigener & Hill (Câu 41); Bổ sung (46); Luyện 26/09 (46); Quizit PDF (tr.17) |
| Câu 47 | `zu` | $(25, 20)^T$ | `[[6, 3], [5, 5]]` | $(6\cdot25+3\cdot20=210;\ 5\cdot25+5\cdot20=225)$ | $(2, 17)^T$ | **`CR`** | Vigener & Hill (Câu 42); Bổ sung (47); Luyện 26/09 (47); Quizit PDF (tr.17) |
| PDF+1 | `al` | $(0, 11)^T$ | `[[8, 11], [1, 2]]` | $(8\cdot0+11\cdot11=121;\ 1\cdot0+2\cdot11=22)$ | $(17, 22)^T$ | **`RW`** | Quizit PDF (tr.10–11) |
| PDF+2 | `ta` | $(19, 0)^T$ | `[[3, 2], [8, 7]]` | $(3\cdot19+2\cdot0=57;\ 8\cdot19+7\cdot0=152)$ | $(5, 22)^T$ | **`FW`** | Quizit PDF (tr.11) |
| PDF+3 | `ip` | $(8, 15)^T$ | `[[8, 5], [3, 4]]` | $(8\cdot8+5\cdot15=139;\ 3\cdot8+4\cdot15=84)$ | $(9, 6)^T$ | **`JG`** | Quizit PDF (tr.14) |
| PDF+4 | `bu` | $(1, 20)^T$ | `[[2, 3], [7, 9]]` | $(2\cdot1+3\cdot20=62;\ 7\cdot1+9\cdot20=187)$ | $(10, 5)^T$ | **`KF`** | Quizit PDF (tr.8 - hoán đổi 2 hàng của khóa bài 'bu', PDF ghi nhầm MF) |

**Giải thích các câu đặc biệt trong nhóm Hill 2×2:**
- **Câu 31 (`ka` với $K = [[9,7],[3,4]]$):** Quizit PDF (tr.11) hỏi riêng vectơ tích *trước khi lấy modulo 26* $\Rightarrow$ $(9\times 10 + 7\times 0,\; 3\times 10 + 4\times 0)^T = \mathbf{(90, 30)^T}$, sau khi lấy $\bmod 26$ được $(12, 4)^T \rightarrow$ **`ME`**.
- **Câu 34 (`hp` với $K = [[8,5],[3,4]]$):** $y_1 = 8\times 7 + 5\times 15 = 131 \equiv 1 \pmod{26}$ (`B`); $y_2 = 3\times 7 + 4\times 15 = 81 \equiv 3 \pmod{26}$ (`D`) $\Rightarrow$ **`BD`**. Đây cũng là cơ sở cho câu hỏi Quizit PDF tr.14 (*"Học sinh tính hàng 1 ra 131 rồi không lấy modulo 26"*).
- **Câu 36 (`jo` với $K = [[9,3],[5,2]]$):** Vectơ sau khi lấy $\bmod 26$ là **$(19, 21)^T$** (Quizit PDF tr.13), đổi sang chữ cái là **`TV`**.
- **Câu 42 (`ky` với $K = [[8,3],[1,1]]$):** $y_1 = 8\times 10 + 3\times 24 = 152 = 5\times 26 + 22 \equiv 22$ (`W`); $y_2 = 10 + 24 = 34 \equiv 8$ (`I`) $\Rightarrow$ Đáp án toán học đúng là **`WI`** (*Quizit PDF tr.16 ghi nhầm là `MI` do nhẩm nhầm $152 \bmod 26 = 12$*).
- **PDF+4 (Hoán đổi 2 hàng của khóa bài `bu`):** Khóa gốc $[[7,9],[2,3]]$ cho `bu` $\to$ `FK` ($187 \equiv 5$, $62 \equiv 10$). Khi hoán đổi hai hàng thành $[[2,3],[7,9]]$, hai thành phần kết quả cũng hoán đổi cho nhau: $(62, 187)^T \equiv (10, 5)^T \rightarrow$ **`KF`** (*Quizit PDF tr.8 ghi nhầm `MF`!*).

### 6.3. Hệ mã Hill 3×3 — 2 bài (từ `Quizit PDF`, tr.27–28)

Từ khóa **`GYBNQKURP`** (9 chữ cái) được xếp theo hàng thành ma trận khóa $3 \times 3$:
$$K = \begin{pmatrix} G & Y & B \\ N & Q & K \\ U & R & P \end{pmatrix} = \begin{pmatrix} 6 & 24 & 1 \\ 13 & 16 & 10 \\ 20 & 17 & 15 \end{pmatrix}$$

#### Hill 3×3 — Bài 1: Mã hóa bản rõ `SAN` với từ khóa `GYBNQKURP`
- **Nguồn:** `Answers - Quizit.online.pdf` (tr.28)
- **Đáp án:** **`RAJ`**
- **Các bước tính:** Bản rõ `SAN` $\rightarrow x = (18, 0, 13)^T$.
  - $y_1 = (6\times 18 + 24\times 0 + 1\times 13) \bmod 26 = (108 + 0 + 13) \bmod 26 = 121 \bmod 26 = 17 \rightarrow$ **`R`**
  - $y_2 = (13\times 18 + 16\times 0 + 10\times 13) \bmod 26 = (234 + 0 + 130) \bmod 26 = 364 \bmod 26 = 0 \rightarrow$ **`A`**
  - $y_3 = (20\times 18 + 17\times 0 + 15\times 13) \bmod 26 = (360 + 0 + 195) \bmod 26 = 555 \bmod 26 = 9 \rightarrow$ **`J`**

#### Hill 3×3 — Bài 2: Giải mã bản mã `YGQ` với từ khóa `GYBNQKURP`
- **Nguồn:** `Answers - Quizit.online.pdf` (tr.27)
- **Đáp án toán học chuẩn:** **`SEC`** *(đáp án trong Quizit PDF ghi **`SECRET`** vì đề gốc lấy 3 chữ đầu của từ "SECRET")*
- **Các bước tính:**
  - Ta tính định thức $\det(K) = 6(16\cdot 15 - 10\cdot 17) - 24(13\cdot 15 - 10\cdot 20) + 1(13\cdot 17 - 16\cdot 20) = 6(70) - 24(-5) + (-99) = 441 \equiv 25 \equiv -1 \pmod{26}$, suy ra $(\det K)^{-1} \equiv 25 \pmod{26}$.
  - Ma trận nghịch đảo: $K^{-1} \equiv \begin{pmatrix} 8 & 5 & 10 \\ 21 & 8 & 21 \\ 21 & 12 & 8 \end{pmatrix} \pmod{26}$.
  - Với bản mã `YGQ` $\rightarrow y = (24, 6, 16)^T$:
    - $x_1 = (8\cdot 24 + 5\cdot 6 + 10\cdot 16) \bmod 26 = 382 \bmod 26 = 18 \rightarrow$ **`S`**
    - $x_2 = (21\cdot 24 + 8\cdot 6 + 21\cdot 16) \bmod 26 = 888 \bmod 26 = 4 \rightarrow$ **`E`**
    - $x_3 = (21\cdot 24 + 12\cdot 6 + 8\cdot 16) \bmod 26 = 704 \bmod 26 = 2 \rightarrow$ **`C`**
  - Kiểm chứng ngược: mã hóa `SEC` $(18, 4, 2)^T$ với $K$ ra $(6\cdot 18 + 24\cdot 4 + 2,\; 13\cdot 18 + 16\cdot 4 + 20,\; 20\cdot 18 + 17\cdot 4 + 30) = (206, 318, 458) \equiv (24, 6, 16) =$ **`YGQ`**.

---

## 7. Hệ mã Playfair — 2 bài

**Nguồn:** `Answers - Quizit.online.pdf` (tr.33–34). Cả 2 bài đều dùng từ khóa **`SECRET`** với quy ước gộp `J` vào `I`.

**Bước 0 — Lập bảng khóa Playfair $5 \times 5$ từ từ khóa `SECRET`:**
Bỏ chữ `E` lặp lại $\rightarrow$ `S, E, C, R, T`, sau đó điền tiếp các chữ cái còn lại của bảng chữ cái (không có `J`):

| | Cột 0 | Cột 1 | Cột 2 | Cột 3 | Cột 4 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **Hàng 0** | **S** | **E** | **C** | **R** | **T** |
| **Hàng 1** | A | B | D | F | G |
| **Hàng 2** | H | I/J | K | L | M |
| **Hàng 3** | N | O | P | Q | U |
| **Hàng 4** | V | W | X | Y | Z |

### Playfair 1: Mã hóa bản rõ `SANFOUNDRY` với khóa `SECRET`
- **Đáp án:** **`AHQAPNPAFR`**
- **Lời giải từng cặp:** Chia `SANFOUNDRY` thành 5 cặp (không có cặp chữ trùng nhau): `SA`, `NF`, `OU`, `ND`, `RY`.
  1. **`SA`**: `S(0,0)` và `A(1,0)` $\rightarrow$ **cùng cột 0** $\rightarrow$ lấy chữ ngay bên dưới mỗi chữ: `S` $\to$ `A(1,0)`, `A` $\to$ `H(2,0)` $\Rightarrow$ **`AH`**.
  2. **`NF`**: `N(3,0)` và `F(1,3)` $\rightarrow$ **hình chữ nhật** $\rightarrow$ lấy `(3,3)=Q` và `(1,0)=A` $\Rightarrow$ **`QA`**.
  3. **`OU`**: `O(3,1)` và `U(3,4)` $\rightarrow$ **cùng hàng 3** $\rightarrow$ lấy chữ ngay bên phải (vòng tròn): `O` $\to$ `P(3,2)`, `U` $\to$ `N(3,0)` $\Rightarrow$ **`PN`**.
  4. **`ND`**: `N(3,0)` và `D(1,2)` $\rightarrow$ **hình chữ nhật** $\rightarrow$ lấy `(3,2)=P` và `(1,0)=A` $\Rightarrow$ **`PA`**.
  5. **`RY`**: `R(0,3)` và `Y(4,3)` $\rightarrow$ **cùng cột 3** $\rightarrow$ lấy chữ ngay bên dưới (vòng tròn): `R` $\to$ `F(1,3)`, `Y` $\to$ `R(0,3)` $\Rightarrow$ **`FR`**.
- Ghép lại: **`AH` + `QA` + `PN` + `PA` + `FR` = `AHQAPNPAFR`**.

### Playfair 2: Giải mã bản mã `BPKYFS` với khóa `SECRET`
- **Đáp án trong đề gốc / Quizit PDF:** **`DOLLAR`** *(giải mã trực tiếp ra **`DOLXAR`**)*
- **Lời giải từng cặp:** Chia `BPKYFS` thành 3 cặp: `BP`, `KY`, `FS`.
  1. **`BP`**: `B(1,1)` và `P(3,2)` $\rightarrow$ **hình chữ nhật** $\rightarrow$ `(1,2)=D`, `(3,1)=O` $\Rightarrow$ **`DO`**.
  2. **`KY`**: `K(2,2)` và `Y(4,3)` $\rightarrow$ **hình chữ nhật** $\rightarrow$ `(2,3)=L`, `(4,2)=X` $\Rightarrow$ **`LX`**.
  3. **`FS`**: `F(1,3)` và `S(0,0)` $\rightarrow$ **hình chữ nhật** $\rightarrow$ `(1,0)=A`, `(0,3)=R` $\Rightarrow$ **`AR`**.
- Ghép lại thu được **`DOLXAR`**. Vì trong bài toán gốc (Sanfoundry), ký tự đệm `X` được dùng thay cho chữ `L` thứ hai của cặp chữ giống nhau `LL`, nên bản rõ có nghĩa tương ứng là **`DOLLAR`**.

---

## 8. Hệ mã RSA & Chữ ký số RSA — 25 bài

### 8.1. Nhóm bài tạo cặp khóa, tìm số mũ bí mật $d$ và quy trình mã – ký (7 bài)

#### RSA-01: Tìm khóa công khai và khóa bí mật với $p = 17, q = 3, e = 5$
- **Nguồn:** Bài tập RSA.docx (Bài 1, 8); Luyện 26/09 (Câu 20); Quizit PDF (tr.24)
- **Đáp án:** Khóa công khai **`PU = (51, 5)`**, khóa bí mật **`PR = (51, 13)`**
- **Lời giải chi tiết:**
  1. Tính $n = p \times q = 17 \times 3 = 51$.
  2. Tính $\varphi(n) = (p - 1)(q - 1) = 16 \times 2 = 32$.
  3. Kiểm tra $\gcd(e, \varphi(n)) = \gcd(5, 32) = 1$ (hợp lệ) $\Rightarrow$ Khóa công khai $PU = (n, e) = (51, 5)$.
  4. Tìm $d = 5^{-1} \bmod 32$ bằng Euclid mở rộng:
     - 32 = 6×5 + 2 (t = 0 - 6×(1) = -6)
     - 5 = 2×2 + 1 (t = 1 - 2×(-6) = 13)
     - 2 = 2×1 + 0 (t = -6 - 2×(13) = -32)
     Suy ra $d = 13$ (kiểm tra: $5 \times 13 = 65 = 2 \times 32 + 1 \equiv 1 \pmod{32}$) $\Rightarrow$ Khóa bí mật $PR = (51, 13)$.

#### RSA-02: Sơ đồ mã trước ký sau RSA (A gửi tin $m = 10$ cho B)
- **Nguồn:** Bài tập RSA.docx (Bài 2)
- **Đề bài:** Người A có khóa $(p_A, q_A, e_A) = (17, 3, 5)$; Người B có khóa $(p_B, q_B, e_B) = (11, 5, 13)$. A mã bản tin $m = 10$ gửi cho B theo quy trình **mã trước, ký sau**. Hỏi A sử dụng khóa nào để mã?
- **Đáp án:** A sử dụng **khóa công khai của B**: **`PU_B = (n_B, e_B) = (55, 13)`**
- **Lời giải chi tiết:**
  1. **Nguyên tắc bảo mật:** Để chỉ duy nhất người nhận B có thể giải mã đọc được bản tin, người gửi A bắt buộc phải mã hóa bằng **khóa công khai của người nhận B**:
     - $n_B = p_B \times q_B = 11 \times 5 = 55$; $e_B = 13 \Rightarrow PU_B = (55, 13)$.
  2. *(Tính thêm bản mã để hiểu rõ quy trình)*: $c = 10^{13} \bmod 55$.
     - Phân tích số mũ: $13 = 1 + 4 + 8$.
  - Các lũy thừa bậc $2^k \pmod{55}$: $10^{1} \equiv 10$, $10^{2} \equiv 45$, $10^{4} \equiv 45$, $10^{8} \equiv 45$.
  - Suy ra: $10^{13} \equiv 10 \times 45 \times 45 \equiv \mathbf{10} \pmod{55}$.
  3. *(Bước ký sau đó)*: Sau khi có bản mã $c$, A sẽ dùng **khóa bí mật của chính A** để ký lên $c$ (hoặc hàm băm $H(c)$): $n_A = 17 \times 3 = 51$, $\varphi(n_A) = 32$, $d_A = 5^{-1} \bmod 32 = 13 \Rightarrow PR_A = (51, 13)$.

#### RSA-17: Tìm khóa RSA với $p = 11, q = 7, e = 17$
- **Nguồn:** Quizit PDF (tr.35–36 - PDF ghi nhầm (187,23)/(187,17))
- **Đáp án toán học chuẩn:** Khóa công khai **`(77, 17)`**, khóa bí mật **`(77, 53)`** (số mũ bí mật $d = 53$)
- **Lời giải chi tiết:**
  1. $n = 11 \times 7 = 77$.
  2. $\varphi(n) = (11 - 1)(7 - 1) = 10 \times 6 = 60$.
  3. Tìm $d = 17^{-1} \bmod 60$ bằng Euclid mở rộng:
     - 60 = 3×17 + 9 (t = 0 - 3×(1) = -3)
     - 17 = 1×9 + 8 (t = 1 - 1×(-3) = 4)
     - 9 = 1×8 + 1 (t = -3 - 1×(4) = -7)
     - 8 = 8×1 + 0 (t = 4 - 8×(-7) = 60)
     Suy ra **$d = 53$** (kiểm tra: $17 \times 53 = 901 = 15 \times 60 + 1 \equiv 1 \pmod{60}$).
  - **Cảnh báo:** File Quizit PDF (tr.35–36) ghi nhầm đáp án thành `(187, 23)` và `(187, 17)` (thậm chí ngay cả với $n = 187 = 11\times 17$ thì $23 \times 17 \not\equiv 1 \pmod{160}$).

#### RSA-18: Tìm khóa RSA với $p = 13, q = 19, e = 7$
- **Nguồn:** Quizit PDF (tr.36 - PDF ghi nhầm d=103)
- **Đáp án toán học chuẩn:** Khóa công khai **`(247, 7)`**, khóa bí mật **`(247, 31)`** (số mũ bí mật $d = 31$)
- **Lời giải chi tiết:**
  1. $n = 13 \times 19 = 247$.
  2. $\varphi(n) = (13 - 1)(19 - 1) = 12 \times 18 = 216$.
  3. Tìm $d = 7^{-1} \bmod 216$ bằng Euclid mở rộng:
     - 216 = 30×7 + 6 (t = 0 - 30×(1) = -30)
     - 7 = 1×6 + 1 (t = 1 - 1×(-30) = 31)
     - 6 = 6×1 + 0 (t = -30 - 6×(31) = -216)
     Suy ra **$d = 31$** (kiểm tra: $7 \times 31 = 217 = 1 \times 216 + 1 \equiv 1 \pmod{216}$).
  - **Cảnh báo:** File Quizit PDF (tr.36) ghi nhầm $d = 103$, nhưng $7 \times 103 = 721 \equiv 73 \not\equiv 1 \pmod{216}$. Giá trị đúng là $d = 31$.

#### RSA-19: Tìm khóa RSA với $p = 41, q = 43, e = 17$
- **Nguồn:** Quizit PDF (tr.37)
- **Đáp án toán học chuẩn:** Khóa công khai **`(1763, 17)`**, khóa bí mật **`(1763, 593)`** (số mũ bí mật $d = 593$)
- **Lời giải chi tiết:**
  1. $n = 41 \times 43 = 1763$.
  2. $\varphi(n) = (41 - 1)(43 - 1) = 40 \times 42 = 1680$.
  3. Tìm $d = 17^{-1} \bmod 1680$ bằng Euclid mở rộng:
     - 1680 = 98×17 + 14 (t = 0 - 98×(1) = -98)
     - 17 = 1×14 + 3 (t = 1 - 1×(-98) = 99)
     - 14 = 4×3 + 2 (t = -98 - 4×(99) = -494)
     - 3 = 1×2 + 1 (t = 99 - 1×(-494) = 593)
     - 2 = 2×1 + 0 (t = -494 - 2×(593) = -1680)
     Suy ra **$d = 593$** (kiểm tra: $17 \times 593 = 10081 = 6 \times 1680 + 1 \equiv 1 \pmod{1680}$).

#### RSA-20: Tìm khóa RSA với $p = 59, q = 61, e = 37$
- **Nguồn:** Quizit PDF (tr.38)
- **Đáp án toán học chuẩn:** Khóa công khai **`(3599, 37)`**, khóa bí mật **`(3599, 1693)`** (số mũ bí mật $d = 1693$)
- **Lời giải chi tiết:**
  1. $n = 59 \times 61 = 3599$.
  2. $\varphi(n) = (59 - 1)(61 - 1) = 58 \times 60 = 3480$.
  3. Tìm $d = 37^{-1} \bmod 3480$ bằng Euclid mở rộng:
     - 3480 = 94×37 + 2 (t = 0 - 94×(1) = -94)
     - 37 = 18×2 + 1 (t = 1 - 18×(-94) = 1693)
     - 2 = 2×1 + 0 (t = -94 - 2×(1693) = -3480)
     Suy ra **$d = 1693$** (kiểm tra: $37 \times 1693 = 62641 = 18 \times 3480 + 1 \equiv 1 \pmod{3480}$).

#### RSA-25 (Phân tích 2 câu lỗi số liệu trong Quizit PDF tr.37–38): $p = 47, q = 53$
- **Nguồn:** `Answers - Quizit.online.pdf` (tr.37 và tr.38)
- **Phân tích toán học chuẩn:**
  - $n = 47 \times 53 = \mathbf{2491}$ *(không phải $2509$ như PDF tr.37 ghi)*.
  - $\varphi(n) = (47 - 1)(53 - 1) = 46 \times 52 = \mathbf{2392}$ *(không phải $2448$ như PDF tr.37–38 ghi)*.
  - Với $e = 29$: $\gcd(29, 2392) = 1 \Rightarrow$ cặp khóa công khai đúng phải là **`(2491, 29)`**.
  - Với câu hỏi tr.38 (*"vì sao $e = 19$ không phù hợp"*): Thực tế $\gcd(19, 2392) = 1$ và $\gcd(19, 2448) = 1$ (vì $2392 = 19 \times 125 + 17$ và $2448 = 19 \times 128 + 16$), nên **$e = 19$ hoàn toàn hợp lệ**! Lý thuyết tổng quát mà câu hỏi muốn kiểm tra là: *một giá trị $e$ không phù hợp khi và chỉ khi $\gcd(e, \varphi(n)) \neq 1$ (không nguyên tố cùng nhau với $\varphi(n)$)*.

### 8.2. Nhóm bài Mã hóa & Giải mã RSA (18 bài)

#### Bảng tóm tắt nhanh 18 bài Mã hóa / Giải mã RSA

| Mã bài | Dạng | Tham số đầu vào | $n$ | $\varphi(n)$ | Số mũ dùng | Kết quả | Nguồn |
|:---:|:---:|---|---:|---:|---:|:---:|---|
| RSA-03 | Mã hóa | $x = 20,\; e = 35$ | 161 | — | $e = 35$ | **`83`** | Bài tập RSA.docx (Bài 3) |
| RSA-04 | Giải mã | $y = 36,\; p=7, q=23, e=13$ | 161 | 132 | $d = 61$ | **`29`** | Bài tập RSA.docx (Bài 4) |
| RSA-05 | Mã hóa | $x = 22,\; e = 11$ | 265 | — | $e = 11$ | **`238`** | Bài tập RSA.docx (Bài 5) |
| RSA-06 | Mã hóa | $x = 25,\; e = 37$ | 221 | — | $e = 37$ | **`77`** | Bài tập RSA.docx (Bài 6); Luyện 26/09 (Câu 18); Quizit PDF (tr.23) |
| RSA-07 | Giải mã | $y = 77,\; p=13, q=17, e=37$ | 221 | 192 | $d = 109$ | **`25`** | Bài tập RSA.docx (Bài 7); Luyện 26/09 (Câu 19); Quizit PDF (tr.23–24) |
| RSA-08 | Giải mã | $y = 168,\; p=13, q=17, e=7$ | 221 | 192 | $d = 55$ | **`25`** | Bài tập RSA.docx (Bài 9); Luyện 26/09 (Câu 21); Quizit PDF (tr.24) |
| RSA-09 | Mã hóa | $x = 12,\; e = 7$ | 77 | — | $e = 7$ | **`12`** | Bài tập RSA.docx (Bài 10); Luyện 26/09 (Câu 22); Quizit PDF (tr.24 - ghi nhầm 24) |
| RSA-10 | Giải mã | $y = 12,\; p=13, q=7, e=7$ | 91 | 72 | $d = 31$ | **`12`** | Bài tập RSA.docx (Bài 11); Luyện 26/09 (Câu 23); Quizit PDF (tr.25) |
| RSA-11 | Giải mã | $y = 2,\; p=3, q=7, e=5$ | 21 | 12 | $d = 5$ | **`11`** | Bài tập RSA.docx (Bài 12); Luyện 26/09 (Câu 24); Quizit PDF (tr.25) |
| RSA-12 | Mã hóa | $x = 11,\; e = 5$ | 21 | — | $e = 5$ | **`2`** | Bài tập RSA.docx (Bài 13); Luyện 26/09 (Câu 25); Quizit PDF (tr.25) |
| RSA-13 | Giải mã | $y = 15,\; p=3, q=7, e=5$ | 21 | 12 | $d = 5$ | **`15`** | Bài tập RSA.docx (Bài 14); Luyện 26/09 (Câu 26); Quizit PDF (tr.26) |
| RSA-14 | Mã hóa | $x = 15,\; e = 5$ | 21 | — | $e = 5$ | **`15`** | Bài tập RSA.docx (Bài 15); Luyện 26/09 (Câu 27); Quizit PDF (tr.26) |
| RSA-15 | Giải mã | $y = 20,\; p=3, q=11, e=7$ | 33 | 20 | $d = 3$ | **`14`** | Bài tập RSA.docx (Bài 16); Luyện 26/09 (Câu 28); Quizit PDF (tr.26) |
| RSA-16 | Mã hóa | $x = 14,\; e = 7$ | 33 | — | $e = 7$ | **`20`** | Bài tập RSA.docx (Bài 17); Luyện 26/09 (Câu 29); Quizit PDF (tr.26–27) |
| RSA-21 | Mã hóa | $x = 7,\; e = 7$ $(p=11, q=13)$ | 143 | 120 | $e = 7$ | **`6`** | Quizit PDF (tr.40 - thiếu e, bổ sung e=7 theo Stallings) |
| RSA-22 | Mã hóa | $x = 2,\; e = 7$ $(p=17, q=31)$ | 527 | 480 | $e = 7$ | **`128`** | Quizit PDF (tr.40 - thiếu e, bổ sung e=7 theo Stallings) |
| RSA-23 | Mã hóa | $x = 5,\; e = 3$ $(p=3, q=11)$ | 33 | 20 | $e = 3$ | **`26`** | Quizit PDF (tr.40 - thiếu e, bổ sung e=3 theo Stallings) |
| RSA-24 | Mã hóa | $x = 8,\; e = 17$ $(p=7, q=11)$ | 77 | 60 | $e = 17$ | **`57`** | Quizit PDF (tr.40–41 - thiếu e, bổ sung e=17 theo Stallings) |

#### Lời giải chi tiết từng bài Mã hóa / Giải mã RSA

- **RSA-03 (Mã hóa):** Bản rõ $x = 20$, khóa công khai $(n, e) = (161, 35)$ $\Rightarrow$ Bản mã **`y = 83`**
  - Tính $y = 20^{35} \bmod 161$. Phân tích số mũ: $35 = 1 + 2 + 32$.
  - Các lũy thừa bậc $2^k \pmod{161}$: $20^{1} \equiv 20$, $20^{2} \equiv 78$, $20^{4} \equiv 127$, $20^{8} \equiv 29$, $20^{16} \equiv 36$, $20^{32} \equiv 8$.
  - Suy ra: $20^{35} \equiv 20 \times 78 \times 8 \equiv \mathbf{83} \pmod{161}$.
- **RSA-04 (Giải mã):** Bản mã $y = 36$, khóa riêng từ $p = 7, q = 23, e = 13$ $\Rightarrow$ Bản rõ **`x = 29`**
  - **Bước 1:** $n = 7 \times 23 = 161$; $\varphi(n) = 6 \times 22 = 132$.
  - **Bước 2 (Tìm $d = 13^{-1} \bmod 132$):** 132 = 10×13 + 2 (t = 0 - 10×(1) = -10) | 13 = 6×2 + 1 (t = 1 - 6×(-10) = 61) | 2 = 2×1 + 0 (t = -10 - 2×(61) = -132) $\Rightarrow \mathbf{d = 61}$ (vì $13\times 61 = 793 \equiv 1 \pmod{132}$).
  - **Bước 3 (Tính $x = 36^{61} \bmod 161$):** Phân tích số mũ: $61 = 1 + 4 + 8 + 16 + 32$.
  - Các lũy thừa bậc $2^k \pmod{161}$: $36^{1} \equiv 36$, $36^{2} \equiv 8$, $36^{4} \equiv 64$, $36^{8} \equiv 71$, $36^{16} \equiv 50$, $36^{32} \equiv 85$.
  - Suy ra: $36^{61} \equiv 36 \times 64 \times 71 \times 50 \times 85 \equiv \mathbf{29} \pmod{161}$.
- **RSA-05 (Mã hóa):** Bản rõ $x = 22$, khóa công khai $(n, e) = (265, 11)$ $\Rightarrow$ Bản mã **`y = 238`**
  - Tính $y = 22^{11} \bmod 265$. Phân tích số mũ: $11 = 1 + 2 + 8$.
  - Các lũy thừa bậc $2^k \pmod{265}$: $22^{1} \equiv 22$, $22^{2} \equiv 219$, $22^{4} \equiv 261$, $22^{8} \equiv 16$.
  - Suy ra: $22^{11} \equiv 22 \times 219 \times 16 \equiv \mathbf{238} \pmod{265}$.
- **RSA-06 (Mã hóa):** Bản rõ $x = 25$, khóa công khai $(n, e) = (221, 37)$ $\Rightarrow$ Bản mã **`y = 77`**
  - Tính $y = 25^{37} \bmod 221$. Phân tích số mũ: $37 = 1 + 4 + 32$.
  - Các lũy thừa bậc $2^k \pmod{221}$: $25^{1} \equiv 25$, $25^{2} \equiv 183$, $25^{4} \equiv 118$, $25^{8} \equiv 1$, $25^{16} \equiv 1$, $25^{32} \equiv 1$.
  - Suy ra: $25^{37} \equiv 25 \times 118 \times 1 \equiv \mathbf{77} \pmod{221}$.
- **RSA-07 (Giải mã):** Bản mã $y = 77$, khóa riêng từ $p = 13, q = 17, e = 37$ $\Rightarrow$ Bản rõ **`x = 25`**
  - **Bước 1:** $n = 13 \times 17 = 221$; $\varphi(n) = 12 \times 16 = 192$.
  - **Bước 2 (Tìm $d = 37^{-1} \bmod 192$):** 192 = 5×37 + 7 (t = 0 - 5×(1) = -5) | 37 = 5×7 + 2 (t = 1 - 5×(-5) = 26) | 7 = 3×2 + 1 (t = -5 - 3×(26) = -83) | 2 = 2×1 + 0 (t = 26 - 2×(-83) = 192) $\Rightarrow \mathbf{d = 109}$ (vì $37\times 109 = 4033 \equiv 1 \pmod{192}$).
  - **Bước 3 (Tính $x = 77^{109} \bmod 221$):** Phân tích số mũ: $109 = 1 + 4 + 8 + 32 + 64$.
  - Các lũy thừa bậc $2^k \pmod{221}$: $77^{1} \equiv 77$, $77^{2} \equiv 183$, $77^{4} \equiv 118$, $77^{8} \equiv 1$, $77^{16} \equiv 1$, $77^{32} \equiv 1$, $77^{64} \equiv 1$.
  - Suy ra: $77^{109} \equiv 77 \times 118 \times 1 \times 1 \times 1 \equiv \mathbf{25} \pmod{221}$.
- **RSA-08 (Giải mã):** Bản mã $y = 168$, khóa riêng từ $p = 13, q = 17, e = 7$ $\Rightarrow$ Bản rõ **`x = 25`**
  - **Bước 1:** $n = 13 \times 17 = 221$; $\varphi(n) = 12 \times 16 = 192$.
  - **Bước 2 (Tìm $d = 7^{-1} \bmod 192$):** 192 = 27×7 + 3 (t = 0 - 27×(1) = -27) | 7 = 2×3 + 1 (t = 1 - 2×(-27) = 55) | 3 = 3×1 + 0 (t = -27 - 3×(55) = -192) $\Rightarrow \mathbf{d = 55}$ (vì $7\times 55 = 385 \equiv 1 \pmod{192}$).
  - **Bước 3 (Tính $x = 168^{55} \bmod 221$):** Phân tích số mũ: $55 = 1 + 2 + 4 + 16 + 32$.
  - Các lũy thừa bậc $2^k \pmod{221}$: $168^{1} \equiv 168$, $168^{2} \equiv 157$, $168^{4} \equiv 118$, $168^{8} \equiv 1$, $168^{16} \equiv 1$, $168^{32} \equiv 1$.
  - Suy ra: $168^{55} \equiv 168 \times 157 \times 118 \times 1 \times 1 \equiv \mathbf{25} \pmod{221}$.
- **RSA-09 (Mã hóa):** Bản rõ $x = 12$, khóa công khai $(n, e) = (77, 7)$ $\Rightarrow$ Bản mã **`y = 12`**
  - Tính $y = 12^{7} \bmod 77$. Phân tích số mũ: $7 = 1 + 2 + 4$.
  - Các lũy thừa bậc $2^k \pmod{77}$: $12^{1} \equiv 12$, $12^{2} \equiv 67$, $12^{4} \equiv 23$.
  - Suy ra: $12^{7} \equiv 12 \times 67 \times 23 \equiv \mathbf{12} \pmod{77}$.
  - **Kiểm chứng nhanh bằng Định lý nhỏ Fermat + Trung Hoa (CRT):** Vì $77 = 7 \times 11$: $12^7 \equiv 5^7 = 5^6 \cdot 5 \equiv 5 \pmod 7$ và $12^7 \equiv 1^7 = 1 \pmod{11}$. Số duy nhất $\bmod 77$ thỏa đồng thời hai đồng dư là **`12`**! *(Cảnh báo: Quizit PDF tr.24 ghi nhầm là `24`)*.
- **RSA-10 (Giải mã):** Bản mã $y = 12$, khóa riêng từ $p = 13, q = 7, e = 7$ $\Rightarrow$ Bản rõ **`x = 12`**
  - **Bước 1:** $n = 13 \times 7 = 91$; $\varphi(n) = 12 \times 6 = 72$.
  - **Bước 2 (Tìm $d = 7^{-1} \bmod 72$):** 72 = 10×7 + 2 (t = 0 - 10×(1) = -10) | 7 = 3×2 + 1 (t = 1 - 3×(-10) = 31) | 2 = 2×1 + 0 (t = -10 - 2×(31) = -72) $\Rightarrow \mathbf{d = 31}$ (vì $7\times 31 = 217 \equiv 1 \pmod{72}$).
  - **Bước 3 (Tính $x = 12^{31} \bmod 91$):** Phân tích số mũ: $31 = 1 + 2 + 4 + 8 + 16$.
  - Các lũy thừa bậc $2^k \pmod{91}$: $12^{1} \equiv 12$, $12^{2} \equiv 53$, $12^{4} \equiv 79$, $12^{8} \equiv 53$, $12^{16} \equiv 79$.
  - Suy ra: $12^{31} \equiv 12 \times 53 \times 79 \times 53 \times 79 \equiv \mathbf{12} \pmod{91}$.
- **RSA-11 (Giải mã):** Bản mã $y = 2$, khóa riêng từ $p = 3, q = 7, e = 5$ $\Rightarrow$ Bản rõ **`x = 11`**
  - **Bước 1:** $n = 3 \times 7 = 21$; $\varphi(n) = 2 \times 6 = 12$.
  - **Bước 2 (Tìm $d = 5^{-1} \bmod 12$):** 12 = 2×5 + 2 (t = 0 - 2×(1) = -2) | 5 = 2×2 + 1 (t = 1 - 2×(-2) = 5) | 2 = 2×1 + 0 (t = -2 - 2×(5) = -12) $\Rightarrow \mathbf{d = 5}$ (vì $5\times 5 = 25 \equiv 1 \pmod{12}$).
  - **Bước 3 (Tính $x = 2^{5} \bmod 21$):** Phân tích số mũ: $5 = 1 + 4$.
  - Các lũy thừa bậc $2^k \pmod{21}$: $2^{1} \equiv 2$, $2^{2} \equiv 4$, $2^{4} \equiv 16$.
  - Suy ra: $2^{5} \equiv 2 \times 16 \equiv \mathbf{11} \pmod{21}$.
- **RSA-12 (Mã hóa):** Bản rõ $x = 11$, khóa công khai $(n, e) = (21, 5)$ $\Rightarrow$ Bản mã **`y = 2`**
  - Tính $y = 11^{5} \bmod 21$. Phân tích số mũ: $5 = 1 + 4$.
  - Các lũy thừa bậc $2^k \pmod{21}$: $11^{1} \equiv 11$, $11^{2} \equiv 16$, $11^{4} \equiv 4$.
  - Suy ra: $11^{5} \equiv 11 \times 4 \equiv \mathbf{2} \pmod{21}$.
- **RSA-13 (Giải mã):** Bản mã $y = 15$, khóa riêng từ $p = 3, q = 7, e = 5$ $\Rightarrow$ Bản rõ **`x = 15`**
  - **Bước 1:** $n = 3 \times 7 = 21$; $\varphi(n) = 2 \times 6 = 12$.
  - **Bước 2 (Tìm $d = 5^{-1} \bmod 12$):** 12 = 2×5 + 2 (t = 0 - 2×(1) = -2) | 5 = 2×2 + 1 (t = 1 - 2×(-2) = 5) | 2 = 2×1 + 0 (t = -2 - 2×(5) = -12) $\Rightarrow \mathbf{d = 5}$ (vì $5\times 5 = 25 \equiv 1 \pmod{12}$).
  - **Bước 3 (Tính $x = 15^{5} \bmod 21$):** Phân tích số mũ: $5 = 1 + 4$.
  - Các lũy thừa bậc $2^k \pmod{21}$: $15^{1} \equiv 15$, $15^{2} \equiv 15$, $15^{4} \equiv 15$.
  - Suy ra: $15^{5} \equiv 15 \times 15 \equiv \mathbf{15} \pmod{21}$.
- **RSA-14 (Mã hóa):** Bản rõ $x = 15$, khóa công khai $(n, e) = (21, 5)$ $\Rightarrow$ Bản mã **`y = 15`**
  - Tính $y = 15^{5} \bmod 21$. Phân tích số mũ: $5 = 1 + 4$.
  - Các lũy thừa bậc $2^k \pmod{21}$: $15^{1} \equiv 15$, $15^{2} \equiv 15$, $15^{4} \equiv 15$.
  - Suy ra: $15^{5} \equiv 15 \times 15 \equiv \mathbf{15} \pmod{21}$.
- **RSA-15 (Giải mã):** Bản mã $y = 20$, khóa riêng từ $p = 3, q = 11, e = 7$ $\Rightarrow$ Bản rõ **`x = 14`**
  - **Bước 1:** $n = 3 \times 11 = 33$; $\varphi(n) = 2 \times 10 = 20$.
  - **Bước 2 (Tìm $d = 7^{-1} \bmod 20$):** 20 = 2×7 + 6 (t = 0 - 2×(1) = -2) | 7 = 1×6 + 1 (t = 1 - 1×(-2) = 3) | 6 = 6×1 + 0 (t = -2 - 6×(3) = -20) $\Rightarrow \mathbf{d = 3}$ (vì $7\times 3 = 21 \equiv 1 \pmod{20}$).
  - **Bước 3 (Tính $x = 20^{3} \bmod 33$):** Phân tích số mũ: $3 = 1 + 2$.
  - Các lũy thừa bậc $2^k \pmod{33}$: $20^{1} \equiv 20$, $20^{2} \equiv 4$.
  - Suy ra: $20^{3} \equiv 20 \times 4 \equiv \mathbf{14} \pmod{33}$.
- **RSA-16 (Mã hóa):** Bản rõ $x = 14$, khóa công khai $(n, e) = (33, 7)$ $\Rightarrow$ Bản mã **`y = 20`**
  - Tính $y = 14^{7} \bmod 33$. Phân tích số mũ: $7 = 1 + 2 + 4$.
  - Các lũy thừa bậc $2^k \pmod{33}$: $14^{1} \equiv 14$, $14^{2} \equiv 31$, $14^{4} \equiv 4$.
  - Suy ra: $14^{7} \equiv 14 \times 31 \times 4 \equiv \mathbf{20} \pmod{33}$.
- **RSA-21 (Mã hóa):** Bản rõ $x = 7$, khóa công khai $(n, e) = (143, 7)$ $\Rightarrow$ Bản mã **`y = 6`**
  - Tính $y = 7^{7} \bmod 143$. Phân tích số mũ: $7 = 1 + 2 + 4$.
  - Các lũy thừa bậc $2^k \pmod{143}$: $7^{1} \equiv 7$, $7^{2} \equiv 49$, $7^{4} \equiv 113$.
  - Suy ra: $7^{7} \equiv 7 \times 49 \times 113 \equiv \mathbf{6} \pmod{143}$.
  - *Ghi chú:* Trong `Quizit PDF` (tr.40–41), tham số $e$ bị khuyết trong đề; giá trị $e = 7$ được khôi phục theo bài tập chuẩn của giáo trình William Stallings để khớp chính xác đáp án `6`.
- **RSA-22 (Mã hóa):** Bản rõ $x = 2$, khóa công khai $(n, e) = (527, 7)$ $\Rightarrow$ Bản mã **`y = 128`**
  - Tính $y = 2^{7} \bmod 527$. Phân tích số mũ: $7 = 1 + 2 + 4$.
  - Các lũy thừa bậc $2^k \pmod{527}$: $2^{1} \equiv 2$, $2^{2} \equiv 4$, $2^{4} \equiv 16$.
  - Suy ra: $2^{7} \equiv 2 \times 4 \times 16 \equiv \mathbf{128} \pmod{527}$.
  - *Ghi chú:* Trong `Quizit PDF` (tr.40–41), tham số $e$ bị khuyết trong đề; giá trị $e = 7$ được khôi phục theo bài tập chuẩn của giáo trình William Stallings để khớp chính xác đáp án `128`.
- **RSA-23 (Mã hóa):** Bản rõ $x = 5$, khóa công khai $(n, e) = (33, 3)$ $\Rightarrow$ Bản mã **`y = 26`**
  - Tính $y = 5^{3} \bmod 33$. Phân tích số mũ: $3 = 1 + 2$.
  - Các lũy thừa bậc $2^k \pmod{33}$: $5^{1} \equiv 5$, $5^{2} \equiv 25$.
  - Suy ra: $5^{3} \equiv 5 \times 25 \equiv \mathbf{26} \pmod{33}$.
  - *Ghi chú:* Trong `Quizit PDF` (tr.40–41), tham số $e$ bị khuyết trong đề; giá trị $e = 3$ được khôi phục theo bài tập chuẩn của giáo trình William Stallings để khớp chính xác đáp án `26`.
- **RSA-24 (Mã hóa):** Bản rõ $x = 8$, khóa công khai $(n, e) = (77, 17)$ $\Rightarrow$ Bản mã **`y = 57`**
  - Tính $y = 8^{17} \bmod 77$. Phân tích số mũ: $17 = 1 + 16$.
  - Các lũy thừa bậc $2^k \pmod{77}$: $8^{1} \equiv 8$, $8^{2} \equiv 64$, $8^{4} \equiv 15$, $8^{8} \equiv 71$, $8^{16} \equiv 36$.
  - Suy ra: $8^{17} \equiv 8 \times 36 \equiv \mathbf{57} \pmod{77}$.
  - *Ghi chú:* Trong `Quizit PDF` (tr.40–41), tham số $e$ bị khuyết trong đề; giá trị $e = 17$ được khôi phục theo bài tập chuẩn của giáo trình William Stallings để khớp chính xác đáp án `57`.

---

## 9. Cảnh báo & Đính chính các lỗi sai/thiếu đề trong `Answers - Quizit.online.pdf`

Trong quá trình kiểm chứng 150 thẻ câu hỏi của `Answers - Quizit.online.pdf`, phát hiện một số lỗi hiển thị, thiếu dữ kiện và sai kết quả toán học. Sinh viên cần đặc biệt lưu ý để không bị nhầm khi ôn thi:

| Vị trí trong PDF | Nội dung bị lỗi trong PDF | Giá trị / Giải thích toán học chính xác |
|---|---|---|
| Trang 7–17 (Hill 2×2) | Toàn bộ ma trận khóa $K$ bị mất trắng do lỗi xuất KaTeX sang PDF | Đã khôi phục đầy đủ 100% ma trận từ `baitapbosungca_ma_Affine_hash_2627.docx` và `Bài tập mã Vigener và mã hill guiSV namhoc2627.docx` (xem Mục 6.2) |
| Trang 7 (Hill `hi` $\to$ `ZV`) | Đề ghi bản rõ là `"hi"` nhưng đáp án là `ZV` | Đây là lỗi chép nhầm từ bài **`"ha"`** với $K = [[11,8],[3,7]] \to \mathbf{ZV}$. Với `"hi"` và $K = [[8,1],[5,1]]$ (Câu 32 `.docx`), bản mã là **`MR`** |
| Trang 8 (Hill `bu` hoán đổi hàng) | Đáp án ghi `MF` | Khóa gốc $[[7,9],[2,3]]$ cho `bu` $\to$ `FK`. Đổi 2 hàng thành $[[2,3],[7,9]]$ phải ra **`KF`**, không phải `MF` |
| Trang 11 (Hill `qt` thay hàng 2) | Bị mất hoàn toàn ma trận gốc và hàng 2 mới | Với `qt` $= (16, 19)^T$, hàng 1 $(3,2)$ cho $86 \equiv 8$ (`I`). Để ra `IE` (`E=4`), hàng 2 mới $(a,b)$ phải thỏa $16a + 19b \equiv 4 \pmod{26}$ |
| Trang 16 (Hill `ky`) | Đáp án ghi `MI` | Với `ky` $= (10,24)^T$ và $K=[[8,3],[1,1]]$: $y_1 = 80+72 = 152 \equiv 22$ (`W`), $y_2 = 34 \equiv 8$ (`I`) $\Rightarrow$ Đáp án đúng là **`WI`** |
| Trang 24 (RSA $x=12, n=77, e=7$) | Đáp án ghi `24` | $12^7 \bmod 77 = \mathbf{12}$ (kiểm chứng trực tiếp & qua Fermat–CRT), không phải `24` |
| Trang 27 (Hill 3×3 `YGQ`) | Đáp án ghi `SECRET` (6 chữ) dù bản mã `YGQ` chỉ có 3 chữ | Giải mã `YGQ` với khóa `GYBNQKURP` thu được **`SEC`** (3 chữ đầu của `SECRET`) |
| Trang 33 (Playfair `BPKYFS`) | Đáp án ghi `DOLLAR` | Giải mã từng cặp `BP, KY, FS` cho **`DOLXAR`** (quy ước thay chữ `L` thứ hai bằng `X` để tránh cặp trùng `LL`) |
| Trang 34–35 (`bản mã là gì?`) | Đáp án: *"Một thuật toán thực hiện mã hóa hoặc giải mã"* | Lỗi dịch từ tiếng Anh (*cipher* = hệ mật mã / thuật toán mật mã bị dịch thành *bản mã*) |
| Trang 35–36 (RSA $p=11, q=7, e=17$) | Đáp án ghi `(187, 23)` và `(187, 17)` | $n = 11\times 7 = 77$, $\varphi(n) = 60$, $d = 17^{-1} \bmod 60 = 53 \Rightarrow$ **`PU=(77, 17), PR=(77, 53)`** |
| Trang 36 (RSA $p=13, q=19, e=7$) | Đáp án ghi `PR = (247, 103)` | $\varphi(247) = 12\times 18 = 216$; $7 \times 31 = 217 \equiv 1 \pmod{216} \Rightarrow$ **`d = 31`**, không phải `103` |
| Trang 37–38 (RSA $p=47, q=53$) | Ghi $\varphi(n)=2448$, $n=2509$ và bảo $e=19$ không nguyên tố cùng nhau | $n = 47\times 53 = \mathbf{2491}$, $\varphi(n) = 46\times 52 = \mathbf{2392}$, và $\gcd(19, 2392) = 1$ (hoàn toàn nguyên tố cùng nhau!) |
| Trang 40–41 (4 câu RSA Stallings) | Thiếu tham số $e$ trong đề bài | Đã bổ sung $e$ tương ứng theo giáo trình Stallings: $e=7$ (ra `6`), $e=7$ (ra `128`), $e=3$ (ra `26`), $e=17$ (ra `57`) |
