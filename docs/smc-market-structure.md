# SMC Market Structure Indicator — Tài Liệu Hướng Dẫn

> **Script**: [indicators/smc_market_structure.pine](../indicators/smc_market_structure.pine) (v2.1)
> **Library dùng chung**: [libraries/smc_core.pine](smc-core.md) (v1.3, `import anthonydang/smc_core/3 as smc`).
> **Lưu ý**: bản MTF (`smc_market_structure_mtf.pine`) đã bị xoá. Xu hướng đa khung thời gian dùng [smc_mtf_dashboard.pine](smc-mtf-dashboard.md).
> **Ngày tạo**: 2026-06-18 / **Cập nhật**: 2026-11-29
> **Pine Script**: v6
> **Loại**: Indicator (overlay)

---

## Mục Lục

1. [Tổng Quan](#tổng-quan)
2. [Khái Niệm SMC](#khái-niệm-smc)
3. [Tham Số Đầu Vào](#tham-số-đầu-vào)
4. [Kiến Trúc Hệ Thống](#kiến-trúc-hệ-thống)
5. [Luồng Hoạt Động](#luồng-hoạt-động)
6. [Các Tín Hiệu Trên Chart](#các-tín-hiệu-trên-chart)
7. [Imbalance Detection (FVG / OG / VI)](#imbalance-detection-fvg--og--vi)
8. [Order Blocks (OB)](#order-blocks-ob)
9. [Bảng Thống Kê (Dashboard)](#bảng-thống-kê-dashboard)
10. [Hướng Dẫn Sử Dụng](#hướng-dẫn-sử-dụng)
11. [Hạn Chế & Lưu Ý](#hạn-chế--lưu-ý)
12. [Multi-Timeframe (MTF) Trend](#multi-timeframe-mtf-trend--chỉ-có-trong-bản-mtf)
13. [Kế Hoạch Phát Triển](#kế-hoạch-phát-triển)

---

## Tổng Quan

**SMC Market Structure Indicator** là công cụ phân tích cấu trúc thị trường dựa trên phương pháp **Smart Money Concepts (SMC)** — một trường phái giao dịch tập trung vào việc theo dõi hành vi của "dòng tiền thông minh" (tổ chức, ngân hàng, quỹ đầu tư) thông qua cấu trúc giá.

Indicator tự động phát hiện và đánh dấu:

| Thành Phần | Ký Hiệu | Ý Nghĩa |
|---|---|---|
| **Higher High** | `HH` | Đỉnh cao hơn đỉnh trước — xác nhận xu hướng tăng |
| **Higher Low** | `HL` | Đáy cao hơn đáy trước — duy trì xu hướng tăng |
| **Lower Low** | `LL` | Đáy thấp hơn đáy trước — xác nhận xu hướng giảm |
| **Lower High** | `LH` | Đỉnh thấp hơn đỉnh trước — duy trì xu hướng giảm |
| **Break of Structure** | `BoS` | Phá vỡ cấu trúc cùng chiều xu hướng |
| **Change of Character** | `CHoCH` | Phá vỡ cấu trúc ngược chiều — tín hiệu đảo xu hướng |
| **Fair Value Gap** | `FVG` | Khoảng trống giá trị hợp lý (mô hình 3 nến) |
| **Opening Gap** | `OG` | Khoảng trống mở cửa giữa 2 nến liên tiếp |
| **Volume Imbalance** | `VI` | Mất cân bằng khối lượng giữa 2 nến |
| **Order Block** | `OB` | Vùng giá của nến gốc tạo ra imbalance |
| **luxOB** | `luxOB` | OB có nến gốc ngược chiều imbalance (v2.1) |
| **Pullback nông** | `HLw` / `LHw` | HL/LH chưa pullback tới ngưỡng của chặng trước, dễ bị CHoCH (v2.1) |
| **Vị trí Premium/Discount** | `% trong Swing` | Giá đang ở vùng Premium (>50%) hay Discount (<50%) |

---

## Khái Niệm SMC

### Cấu Trúc Thị Trường (Market Structure)

Trong SMC, thị trường vận động theo cấu trúc **sóng đỉnh-đáy**:

```
UPTREND (Xu hướng tăng):
    HH₂ ←───┐
   ╱        │
  ╱  HH₁    │  Đỉnh sau cao hơn đỉnh trước
 ╱  ╱       │
╱  ╱        │
  ╱  HL₂    │  Đáy sau cao hơn đáy trước
 ╱  ╱       │
╱  HL₁ ←────┘

DOWNTREND (Xu hướng giảm):
  LH₁ ←───┐
   ╲       │
    ╲ LH₂  │  Đỉnh sau thấp hơn đỉnh trước
     ╲ ╲   │
      ╲ ╲  │
      LL₁   │  Đáy sau thấp hơn đáy trước
       ╲ ╲ │
       LL₂←─┘
```

### Break of Structure (BoS)

**BoS** xảy ra khi giá phá vỡ một mức cấu trúc quan trọng **cùng chiều** với xu hướng hiện tại:
- **Uptrend**: Giá đóng cửa vượt qua HH trước đó → tiếp tục xu hướng tăng
- **Downtrend**: Giá đóng cửa vượt qua LL trước đó → tiếp tục xu hướng giảm

BoS là tín hiệu **tiếp diễn xu hướng** (continuation).

### Change of Character (CHoCH)

**CHoCH** xảy ra khi giá phá vỡ một mức cấu trúc **ngược chiều** với xu hướng hiện tại:
- **Uptrend**: Giá đóng cửa xuống dưới HL → cảnh báo xu hướng tăng yếu đi, có thể đảo chiều
- **Downtrend**: Giá đóng cửa vượt lên trên LH → cảnh báo xu hướng giảm yếu đi, có thể đảo chiều

CHoCH là tín hiệu **đảo chiều tiềm năng** (potential reversal).

### Premium & Discount

Trong SMC, mỗi Swing (đoạn giá từ Swing Low đến Swing High) được chia thành 2 vùng:

```
Swing High ──────────────────── 100% (Premium Zone)
    │
    │  Vùng Premium (>50%): Vùng giá đắt — tìm cơ hội BÁN
    │  Vùng Discount (<50%): Vùng giá rẻ — tìm cơ hội MUA
    │
Swing Low  ────────────────────   0% (Discount Zone)
```

### Imbalance & Order Blocks

**Imbalance** (mất cân bằng) là các vùng giá mà tại đó lực mua hoặc lực bán mạnh đến mức tạo ra khoảng trống giá (gap). Có 3 loại:

| Loại | Mô Hình | Ý Nghĩa |
|---|---|---|
| **FVG** (Fair Value Gap) | Mô hình 3 nến: nến 1 và 3 không chồng lấp | Vùng giá chưa được "giao dịch công bằng", giá có xu hướng quay lại lấp |
| **OG** (Opening Gap) | Khoảng trống giữa close nến trước và open nến sau | Gap mở cửa, thường thấy ở chứng khoán có thanh khoản thấp |
| **VI** (Volume Imbalance) | 2 nến chồng lấp nhưng quan hệ open/close bất thường | Dấu hiệu dòng tiền lớn đẩy giá đi xa |

**Order Block (OB)** là vùng giá của **nến đầu tiên (origin)** trước khi imbalance xảy ra — đây là nơi các tổ chức lớn đặt lệnh. OB có 2 trạng thái:

```
OB Active (chưa bị phá):
┌─────────────┐
│ origin bar  │ ═══════▶ kéo dài đến bar hiện tại (nét đứt, mờ)
└─────────────┘

OB Mitigated (đã bị phá):
┌─────────────┐
│ origin bar  │ ═══════▶ đến nến mitigation (nét liền, đậm hơn)
└─────────────┘
```

- **Bullish OB (Demand)**: Bị mitigation khi `low <= top` (giá quay lại chạm vùng OB từ trên xuống)
- **Bearish OB (Supply)**: Bị mitigation khi `high >= bottom` (giá quay lại chạm vùng OB từ dưới lên)

---

## Tham Số Đầu Vào

### Nhóm "Tham Số Chính"

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Seed Mode** | `string` | `"Pivot Seed"` | Phương pháp khởi tạo cấu trúc ban đầu |
| **Pivot Length** | `int` | `5` | Số bar trái/phải để xác định Pivot High/Low (2–50) |

#### Seed Mode: Pivot Seed

- Dùng `ta.pivothigh()` và `ta.pivotlow()` để tìm đỉnh/đáy đầu tiên
- Từ 2 pivot đó, suy ra xu hướng ban đầu (uptrend hay downtrend)
- **Phù hợp**: Mọi khung thời gian (kể cả Daily, Weekly)

#### Seed Mode: Session Seed

- Dùng bar đầu tiên của phiên giao dịch làm cấu trúc tham chiếu
- `trend = 0` (chưa xác định xu hướng), chờ breakout đầu tiên
- Tự động reset vào đầu mỗi phiên mới
- **Phù hợp**: Khung thời gian phút (1m, 5m, 15m, 30m, 1H)

### Nhóm "BoS" (Break of Structure)

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Hiển Thị** | `bool` | `true` | Bật/tắt đường BoS và label |
| **Tiêu Đề Label** | `string` | `"BoS"` | Text hiển thị trên label BoS |
| **Kiểu Đường** | `string` | `"Solid"` | `Solid` / `Dashed` / `Dotted` |
| **Màu Đường BoS Tăng** | `color` | `blue` | Màu BoS trong xu hướng tăng |
| **Màu Đường BoS Giảm** | `color` | `red` | Màu BoS trong xu hướng giảm |

### Nhóm "CHoCH" (Change of Character)

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Hiển Thị** | `bool` | `true` | Bật/tắt đường CHoCH và label |
| **Tiêu Đề Label** | `string` | `"CHoCH"` | Text hiển thị trên label CHoCH |
| **Kiểu Đường** | `string` | `"Dashed"` | `Solid` / `Dashed` / `Dotted` |
| **Màu Đường CHoCH** | `color` | `orange` | Màu đường và label CHoCH |

### Nhóm "Label Cấu Trúc"

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Hiển Thị** | `bool` | `true` | Bật/tắt label HH/HL/LL/LH |
| **Màu Label Bull (HH/HL)** | `color` | `blue` | Màu cho HH và HL |
| **Màu Label Bear (LL/LH)** | `color` | `red` | Màu cho LL và LH |
| **Hiển Thị Pivot Tạm (HL?/LH?)** | `bool` | `true` | Nhãn xám cho đáy/đỉnh tạm trong lúc đang săn |
| **Đánh Dấu HLw/LHw (Pullback Nông)** | `bool` | `true` | Đổi nhãn HL thành HLw, LH thành LHw khi pullback chưa đạt ngưỡng (v2.1) |
| **Ngưỡng Pullback (%)** | `float` | `50` | Độ sâu pullback tối thiểu so với chặng trước, 1–99 |
| **Độ Trong Suốt Label HLw/LHw** | `int` | `50` | 0–100, áp dụng cho nền và chữ của nhãn HLw/LHw |

### Nhóm "Dashboard"

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Hiển Thị** | `bool` | `true` | Bật/tắt bảng thống kê SMC |
| **Vị Trí** | `string` | `"Top Right"` | Góc đặt bảng |

### Nhóm "FVG" (Fair Value Gaps)

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Hiển Thị** | `bool` | `true` | Bật/tắt FVG |
| **Màu FVG Tăng** | `color` | `#2157f3` | Màu Bullish FVG |
| **Màu FVG Giảm** | `color` | `#ff1100` | Màu Bearish FVG |
| **Kéo Dài FVG** | `int` | `0` | Số bar kéo dài box FVG về phải |

### Nhóm "OG" (Opening Gaps)

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Hiển Thị** | `bool` | `true` | Bật/tắt OG |
| **Màu OG Tăng** | `color` | `#2157f3` | Màu Bullish OG |
| **Màu OG Giảm** | `color` | `#ff1100` | Màu Bearish OG |
| **Kéo Dài OG** | `int` | `0` | Số bar kéo dài box OG về phải |

### Nhóm "VI" (Volume Imbalance)

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Hiển Thị** | `bool` | `true` | Bật/tắt VI |
| **Màu VI Tăng** | `color` | `#2157f3` | Màu Bullish VI |
| **Màu VI Giảm** | `color` | `#ff1100` | Màu Bearish VI |
| **Kéo Dài VI** | `int` | `0` | Số bar kéo dài box VI về phải |

### Nhóm "OB" (Order Blocks)

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Hiển Thị OB** | `bool` | `true` | Bật/tắt OB |
| **Số OB Active Tối Đa** | `int` | `30` | Giới hạn số OB active hiển thị (0=không giới hạn) |
| **Bộ Lọc OB Đã Mitigated** | `string` | `"All"` | `All` / `Active` / `Mitigated` |
| **Màu OB Tăng (Demand)** | `color` | `#089981` | Màu Bullish OB |
| **Màu OB Giảm (Supply)** | `color` | `#f23645` | Màu Bearish OB |
| **Độ Trong Suốt OB Active** | `int` | `70` | 0–100, càng cao càng trong suốt |
| **Kiểu Viền OB Active** | `string` | `"Dashed"` | `Solid` / `Dashed` / `Dotted` / `None` (không viền) |
| **Độ Trong Suốt OB Mitigated** | `int` | `85` | 0–100, áp dụng cho OB đã mitigated |
| **Kiểu Viền OB Mitigated** | `string` | `"Solid"` | `Solid` / `Dashed` / `Dotted` / `None` (không viền) |
| **Hiển Thị OB Vừa Mitigated** | `bool` | `true` | OB mitigated gần nhất hiện theo checkbox này, không theo bộ lọc |
| **Màu Chữ Nhãn luxOB** | `color` | `white` | Màu chữ "luxOB" ở góc dưới phải box (v2.1) |

### Nhóm "Bộ Lọc Imbalance"

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Lọc Theo Độ Rộng** | `bool` | `false` | Bật lọc kích thước tối thiểu |
| **Độ Rộng Tối Thiểu** | `float` | `0` | Ngưỡng lọc |
| **Đơn Vị** | `string` | `"Points"` | `Points` / `%` / `ATR` |
| **Số Box Tối Đa Mỗi Loại (FVG/OG/VI)** | `int` | `100` | 10–130. Vượt giới hạn thì xoá box cũ nhất của loại đó (v2.1) |
| **Ẩn FVG/OG/VI Đã Lấp** | `bool` | `false` | Xoá box khi gap đã lấp hết. Không ảnh hưởng OB (v2.1) |

Checkbox "Hiển Thị" của FVG/OG/VI chỉ quyết định vẽ box và bắn alert. Imbalance luôn được phát hiện ngầm, nên tắt FVG không làm mất OB (v2.1).

### Nhóm "Lọc OB Theo Chặng" (v2.1)

| Tham Số | Loại | Mặc Định | Mô Tả |
|---|---|---|---|
| **Chỉ Hiển Thị OB Đúng Vùng Của Chặng Swing** | `bool` | `false` | Tắt: hiện tất cả OB. Bật: lọc theo chặng swing, xem [Lọc OB theo chặng swing](#lọc-ob-theo-chặng-swing-v21) |

---

## Kiến Trúc Hệ Thống

### Biến Trạng Thái (State Variables)

```
┌─────────────────────────────────────────────────────┐
│                    TREND STATE                       │
│  trend = 1  → UPTREND                               │
│  trend = -1 → DOWNTREND                             │
│  trend = 0  → INIT (chưa xác định)                  │
│                                                     │
│  SWING POINTS (điểm cấu trúc hiện tại)               │
│  ┌─────────────────┬─────────────────┐              │
│  │ Uptrend         │ Downtrend       │              │
│  ├─────────────────┼─────────────────┤              │
│  │ hh_bar/price    │ lh_bar/price    │  (đỉnh)      │
│  │ hl_bar/price    │ ll_bar/price    │  (đáy)       │
│  └─────────────────┴─────────────────┘              │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│                  CANDIDATE SYSTEM                    │
│  cand_type = 1  → Đang săn HIGHER HIGH              │
│  cand_type = -1 → Đang săn LOWER LOW                │
│  cand_type = 0  → Không hoạt động (IDLE)            │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│              ORDER BLOCK (OB) STATE                  │
│  ob_list: array<OrderBlock> — danh sách tất cả OB   │
│  ob_boxes: array<box> — pool box cho OB active       │
│  ob_bull_count / ob_bear_count — tổng OB mỗi loại    │
│  ob_bull_mitigated / ob_bear_mitigated — số đã lấp   │
└─────────────────────────────────────────────────────┘
```

### UDT `OrderBlock` (export từ `smc_core`, xem [docs/smc-core.md](smc-core.md))

```pinescript
export type OrderBlock
    int    bar_origin       // bar index của candle gốc
    float  top              // giá high của candle origin
    float  bottom           // giá low của candle origin
    bool   is_bullish       // true = Demand OB, false = Supply OB
    string source           // "FVG" | "OG" | "VI"
    bool   is_mitigated     // đã bị mitigation chưa
    int    bar_mitigation   // bar index lúc mitigation
```

---

## Luồng Hoạt Động

### Bước 1: Seeding (Khởi Tạo Cấu Trúc)

Script chạy một lần duy nhất (hoặc mỗi phiên nếu dùng Session Seed) để xác lập cấu trúc ban đầu:

**Pivot Seed**:
1. Dùng `ta.pivothigh()` và `ta.pivotlow()` với `pivotLength` để tìm pivot
2. Khi cả Pivot High và Pivot Low đều đã xuất hiện, so sánh `bar_index`
3. Gán giá trị cho các biến `hh/hl/ll/lh` tương ứng

**Session Seed**:
1. Nến đầu phiên: `hh = hl = ll = lh = bar_index`, H và L của nến này chỉ là mốc tạm, chưa phải cực trị. `trend = 0`
2. Nến đầu tiên đóng vượt H hoặc L quyết định trend:
   - Đóng trên H: L đầu được gán HL, vẽ BoS, bắt đầu săn HH. `trend = 1`
   - Đóng dưới L: H đầu được gán LH, vẽ BoS, bắt đầu săn LL. `trend = -1`
3. Sau khi trend đã xác định, các lần phá tiếp theo theo logic HH/HL/LL/LH thông thường

### Bước 2: State Machine (Máy Trạng Thái)

Sau khi seeded, mỗi bar mới đều được đánh giá qua máy trạng thái để săn HH, HL, LL, LH và phát hiện BoS/CHoCH. Xem sơ đồ chi tiết ở [phần Kiến Trúc Hệ Thống](#kiến-trúc-hệ-thống).

### Bước 3: Imbalance Detection

Mỗi bar, script kiểm tra 3 loại imbalance:

1. **FVG** (Fair Value Gaps): Mô hình 3 nến — `low > high[2]` (bullish) hoặc `high < low[2]` (bearish), không trùng với OG
2. **OG** (Opening Gaps): `low > high[1]` (bullish) hoặc `high < low[1]` (bearish)
3. **VI** (Volume Imbalance): Chồng lấp giữa 2 nến nhưng quan hệ open/close bất thường

Nếu bật bộ lọc độ rộng, imbalance chỉ được ghi nhận khi gap vượt ngưỡng (theo Points, %, hoặc ATR).

### Bước 4: Order Block Creation

Khi một imbalance (FVG/OG/VI) được phát hiện, OB được tạo từ **nến origin** (nến đầu tiên trước gap):

| Imbalance | Origin Bar |
|---|---|
| Bullish/Bearish FVG | `bar_index - 2` |
| Bullish/Bearish OG | `bar_index - 1` |
| Bullish/Bearish VI | `bar_index - 1` |

OB zone = `high[origin]` → `low[origin]`. Box được vẽ với border dashed và kéo dài đến bar hiện tại.

Cơ chế FIFO: nếu số OB vượt `max_ob_active`, OB cũ nhất bị xóa (cả khỏi chart và array).

### Bước 5: Mitigation Check

Mỗi bar, tất cả OB chưa mitigated được kiểm tra:
- **Bullish OB**: `low <= ob.top` → mitigated
- **Bearish OB**: `high >= ob.bottom` → mitigated

Khi mitigated: box đóng lại tại nến mitigation, border chuyển sang solid, màu đậm hơn.

### Bước 6: Bộ Lọc Hiển Thị OB

Dựa vào `ob_filter_mode`:
- **All**: Hiển thị cả OB active (dashed, mờ) và OB mitigated (solid, đậm)
- **Active**: Chỉ hiển thị OB chưa bị mitigation
- **Mitigated**: Chỉ hiển thị OB đã bị mitigation

---

## Các Tín Hiệu Trên Chart

### Cách Đọc Chart

```
                     HH ██
  BoS ─────────────────────── BoS ────────
    ╱               HL ▲           ╲
   ╱                                   ╲
  ╱                                     ╲ HH ██
 ╱            LH ██                       ╲
              ─ ─ ─ ─ CHoCH                ╲
                         ╲                   HL ▲
                          ╲
                           ╲ LL ▼
                    BoS ────────────────────
                                    LL ▼
```

| Ký Hiệu | Ý Nghĩa |
|---|---|
| `───` Solid line | BoS — phá vỡ cùng chiều xu hướng |
| `- - -` Dashed line | CHoCH — phá vỡ ngược chiều |
| `██` Label dưới bar | HH hoặc LH (đỉnh) |
| `▲` Label trên bar | HL (đáy trong uptrend) |
| `▼` Label trên bar | LL (đáy trong downtrend) |
| ▓▓ Box tô màu | FVG hoặc OG zone |
| ▯ Box viền dotted | VI zone |
| ▣ Box dashed | OB active |
| ▣ Box solid | OB mitigated |

### Ví Dụ Kịch Bản Giao Dịch

#### Kịch bản 1: Mua theo Uptrend + OB Demand + Discount

1. Dashboard hiển thị BULLISH → uptrend
2. OB Demand (bullish) xuất hiện → vùng cầu tiềm năng
3. Dashboard hiển thị vị trí Discount (<50%) → giá đang rẻ
4. → **Cân nhắc BUY** khi giá retest OB Demand ở vùng Discount

#### Kịch bản 2: Bán khi CHoCH + OB Supply + Premium

1. Đang trong uptrend, HL bị phá vỡ → xuất hiện CHoCH
2. Dashboard chuyển sang BEARISH
3. OB Supply (bearish) xuất hiện ở vùng Premium
4. → **Cân nhắc SELL** khi giá retest OB Supply

---

## Imbalance Detection (FVG / OG / VI)

### Fair Value Gaps (FVG)

**Bullish FVG**: `low[0] > high[2]` và `close[1] > high[2]`
```
Nến 1  Nến 2  Nến 3
  ┌─┐   ┌─┐
  │ │   │ │   ┌─┐
  │ │   │ │   │ │  ← gap giữa high[2] và low[0]
  │ │   │ │   │ │
  └─┘   │ │   │ │
        │ │   └─┘
        └─┘
  ← FVG zone (vùng giá chưa được giao dịch)
```
Vẽ: Box tô màu + đường midline, kéo dài `fvg_extend` bars.

**Bearish FVG**: `high[0] < low[2]` và `close[1] < low[2]`
```
Nến 1  Nến 2  Nến 3
        ┌─┐   ┌─┐
  ┌─┐   │ │   │ │
  │ │   │ │   │ │
  │ │   │ │   │ │  ← gap giữa low[2] và high[0]
  └─┘   │ │   └─┘
        └─┘
  ← FVG zone
```

### Opening Gaps (OG)

**Bullish OG**: `low[0] > high[1]` — giá mở cửa cao hơn toàn bộ nến trước
**Bearish OG**: `high[0] < low[1]` — giá mở cửa thấp hơn toàn bộ nến trước

Vẽ: Box tô màu với text "OG", kéo dài `og_extend` bars.

### Volume Imbalance (VI)

XYảy ra khi 2 nến chồng lấp nhưng có sự bất thường trong quan hệ open/close:

**Bullish VI**: `open > close[1]` và `high[1] > low` và `close > close[1]` và `open > open[1]` và `high[1] < min(close, open)`

**Bearish VI**: `open < close[1]` và `low[1] < high` và `close < close[1]` và `open < open[1]` và `low[1] > max(close, open)`

Vẽ: Box viền dotted (không tô nền), kéo dài `vi_extend` bars.

---

## Order Blocks (OB)

### Khái Niệm

OB là vùng giá của **nến origin** — nến đầu tiên trong chuỗi tạo ra imbalance. Đây là nơi các tổ chức lớn (smart money) đặt lệnh, tạo ra vùng cung/cầu mạnh.

### Vòng Đời OB

```
Imbalance xuất hiện
       │
       ▼
┌─────────────┐
│   ACTIVE    │  ← Box dashed, kéo dài đến bar hiện tại
└─────────────┘
       │  Khi wick chạm vùng OB
       ▼
┌─────────────┐
│  MITIGATED  │  ← Box solid, đóng tại nến mitigation
└─────────────┘
```

### OB Creation

| Loại Imbalance | Origin Candle | OB Zone |
|---|---|---|
| Bullish FVG | `bar_index - 2` | `high[2] → low[2]` |
| Bearish FVG | `bar_index - 2` | `high[2] → low[2]` |
| Bullish OG | `bar_index - 1` | `high[1] → low[1]` |
| Bearish OG | `bar_index - 1` | `high[1] → low[1]` |
| Bullish VI | `bar_index - 1` | `high[1] → low[1]` |
| Bearish VI | `bar_index - 1` | `high[1] → low[1]` |

### Mitigation Rules

| OB Type | Điều Kiện Mitigation |
|---|---|
| **Bullish (Demand)** | `low <= ob.top` |
| **Bearish (Supply)** | `high >= ob.bottom` |

### Bộ Lọc Hiển Thị

| Chế Độ | Active OB | Mitigated OB |
|---|---|---|
| **All** | Hiện (dashed, mờ) | Hiện (solid, đậm) |
| **Active** | Hiện | Ẩn |
| **Mitigated** | Ẩn | Hiện |

### luxOB (v2.1)

OB có nến gốc ngược chiều với hướng imbalance: OB Buy tạo từ nến giảm, OB Sell tạo từ nến tăng. Box có nhãn "luxOB" ở góc dưới bên phải.

### Lọc OB theo chặng swing (v2.1)

Bật bằng checkbox "Chỉ Hiển Thị OB Đúng Vùng Của Chặng Swing".

- **Chặng** là đoạn giữa 2 điểm swing liên tiếp đã xác nhận (các điểm có nhãn HH/HL/LL/LH trên chart). Chỉ hướng của chặng quan trọng, nhãn của điểm không ảnh hưởng.
- Mỗi OB thuộc chặng chứa nến gốc của nó. Nến gốc nằm đúng bar của một điểm swing thì tính vào chặng bắt đầu từ điểm đó.
- **Chặng tăng (L → H):** chỉ hiện OB có điểm giữa dưới 50% chặng (discount).
- **Chặng giảm (H → L):** chỉ hiện OB có điểm giữa trên 50% chặng (premium).
- **Luôn hiện:** luxOB, và OB đang hình thành (nến gốc sau điểm swing cuối). Khi điểm swing tiếp theo xác nhận, OB đang hình thành tự được lọc theo chặng mới.
- Không phân biệt OB Buy hay Sell. Bộ lọc All/Active/Mitigated vẫn áp dụng như cũ.

Danh sách điểm swing (`sw_bar`, `sw_price`) giữ tối đa 2000 điểm. Tìm chặng bằng tìm nhị phân trên bar.

### Quota Control

Indicator có giới hạn 500 boxes cho cả script. Để tránh vượt quota:
- `max_ob_active` (mặc định 30) giới hạn số OB. Khi vượt, OB cũ nhất bị xóa tự động (FIFO).
- "Số Box Tối Đa Mỗi Loại" (mặc định 100, tối đa 130) giới hạn box FVG/OG/VI. Ở mức tối đa, 3 × 130 + 100 OB = 490 box, dưới 500.
- Đặt `max_ob_active = 0` để tắt giới hạn OB (không khuyến nghị, có thể vượt 500 box).

---

## Bảng Thống Kê (Dashboard)

### Dashboard SMC

Hiển thị ở góc trên bên phải:

```
┌──────────────────────────┐
│ THÔNG SỐ SMC  │ BULLISH  │
├──────────────────────────┤
│ HH Price      │ 1,250.50 │  ← Swing High hiện tại
├──────────────────────────┤
│ HL Price      │ 1,180.00 │  ← Swing Low hiện tại
├──────────────────────────┤
│ Vị trí trong  │  32.45%  │  ← % kèm chữ Premium/Discount
│ Swing         │ Discount │     Màu xanh: Discount
│               │          │     Màu đỏ: Premium
└──────────────────────────┘
```

- Ô trạng thái hiện **CHƯA XÁC ĐỊNH** (nền xám) khi `trend = 0`, tức Session Seed chưa có breakout đầu tiên (v2.1).
- Chữ Premium/Discount và màu tính theo vị trí thật của giá trong swing: nửa trên là Premium, nửa dưới là Discount. Số % vẫn giữ cách hiển thị cũ (trend tăng đảo ngược: % cao = Discount).

### Cách Đọc Vị Trí Premium/Discount

| % | Ý Nghĩa | Hành Động |
|---|---|---|
| **0–25%** | Discount sâu (giá rẻ) | Cân nhắc BUY (trong uptrend) |
| **25–50%** | Discount (giá hợp lý) | Có thể BUY |
| **50%** | Midpoint (cân bằng) | Trung lập |
| **50–75%** | Premium (giá đắt) | Có thể SELL (trong downtrend) |
| **75–100%** | Premium sâu (giá rất đắt) | Cân nhắc SELL hoặc chốt lời BUY |

Dashboard Imbalance/OB (Tần Suất / Đã Lấp) đã bị bỏ ở v2.1.

Bảng sử dụng nền tối `#1e222d` (không transparency) để đảm bảo độ tương phản cao trên mọi nền chart (kể cả nền trắng).

### Alert Conditions

Indicator cung cấp các alert condition sau để tạo cảnh báo trên TradingView:

| Alert | Kích Hoạt Khi |
|---|---|
| **Bullish FVG** | Xuất hiện Fair Value Gap tăng |
| **Bearish FVG** | Xuất hiện Fair Value Gap giảm |
| **Bullish OG** | Xuất hiện Opening Gap tăng |
| **Bearish OG** | Xuất hiện Opening Gap giảm |
| **Bullish VI** | Xuất hiện Volume Imbalance tăng |
| **Bearish VI** | Xuất hiện Volume Imbalance giảm |
| **Bullish BoS** | Nến đóng vượt HH trong uptrend (v2.1). Chỉ bắn trên nến đã đóng |
| **Bearish BoS** | Nến đóng phá LL trong downtrend (v2.1). Chỉ bắn trên nến đã đóng |
| **Bullish CHoCH** | Nến đóng vượt LH, bắt đầu săn đảo chiều tăng. Chỉ bắn trên nến đã đóng |
| **Bearish CHoCH** | Nến đóng phá HL, bắt đầu săn đảo chiều giảm. Chỉ bắn trên nến đã đóng |

Alert FVG/OG/VI chỉ bắn khi checkbox "Hiển Thị" của loại đó đang bật.

---

## Hướng Dẫn Sử Dụng

### Bước 1: Chọn Khung Thời Gian

| Khung Thời Gian | Seed Mode Khuyên Dùng | Ghi Chú |
|---|---|---|
| **1m, 5m, 15m** | `Session Seed` | Phân tích intraday |
| **30m, 1H** | `Pivot Seed` hoặc `Session Seed` | Linh hoạt |
| **4H, Daily, Weekly** | `Pivot Seed` | Swing dài hạn |

### Bước 2: Điều Chỉnh Pivot Length

- `pivotLength = 3–5`: Nhạy, phát hiện nhiều cấu trúc nhỏ (scalping)
- `pivotLength = 7–10`: Trung bình (swing trade)
- `pivotLength = 15–30`: Chậm, chỉ bắt cấu trúc lớn (position trade)

### Bước 3: Đọc Tín Hiệu

1. **Xác định xu hướng** từ Dashboard và chuỗi HH/HL hoặc LL/LH
2. **Quan sát OB** mới hình thành — đây là vùng giá tiềm năng cho entry
3. **Kiểm tra vị trí Premium/Discount**:
   - Uptrend + OB Demand ở Discount = tín hiệu BUY mạnh
   - Downtrend + OB Supply ở Premium = tín hiệu SELL mạnh
4. **Theo dõi OB mitigation**: OB bị mitigated → vùng cung/cầu đã được hấp thụ

### Bước 4: Quản Lý Rủi Ro

- **Stop Loss**: Dưới HL gần nhất (uptrend) / Trên LH gần nhất (downtrend)
- **Take Profit**: Vùng Premium (uptrend) hoặc Discount (downtrend)
- **Không giao dịch**: Khi OB đã bị mitigated (vùng giá không còn hiệu lực)

---

## Hạn Chế & Lưu Ý

### Hạn Chế Kỹ Thuật

| Hạn Chế | Mô Tả | Cách Xử Lý |
|---|---|---|
| **Repainting** | `ta.pivothigh()`/`ta.pivotlow()` có độ trễ `pivotLength` bar | Dùng `barstate.isconfirmed` |
| **Giới hạn 500 boxes** | Box OB và FVG/OG/VI dùng chung quota | Từ v2.1 mỗi loại imbalance có giới hạn riêng (mặc định 100), tổng tối đa 490 box |
| **Giới hạn 500 lines** | FVG midline (tối đa 130) + BoS/CHoCH cùng chia sẻ quota. BoS/CHoCH chưa có giới hạn | Trên range dài, line cũ nhất bị TradingView tự xoá |
| **Giới hạn 500 labels** | HH/HL + BoS/CHoCH labels, chưa có giới hạn | Trên range dài, label cũ nhất bị TradingView tự xoá |
| **Không có historical labels** | Chỉ thấy cấu trúc từ lúc thêm indicator | Hạn chế cố hữu của Pine Script |

### Cạm Bẫy Thường Gặp

1. **CHoCH ≠ đảo chiều ngay**: CHoCH là cảnh báo sớm, thị trường có thể sideway trước khi đảo chiều.

2. **Không giao dịch chỉ dựa trên 1 tín hiệu**: Market Structure nên kết hợp với OB, volume, RSI divergence.

3. **Sideway market**: BoS và CHoCH xuất hiện liên tục → tín hiệu nhiễu.

4. **Khung thời gian thấp**: 1m-5m có nhiều nhiễu. Xác định trend trên H1/H4, tìm entry trên M5/M15.

5. **OB đã mitigated**: Vùng OB đã bị giá xuyên qua không còn hiệu lực làm hỗ trợ/kháng cự.

---

## Multi-Timeframe (MTF) Trend — Đã Chuyển Sang SMC MTF Dashboard

Bản MTF cũ (`smc_market_structure_mtf.pine`) đã bị xoá. Xu hướng đa khung thời gian hiện xem ở [smc_mtf_dashboard.pine](smc-mtf-dashboard.md), dùng `request.security` lấy nến đã đóng của từng khung rồi chạy state machine riêng.

### Cách Hoạt Động Của Bản MTF Cũ (v2.0 — Tham Khảo Lịch Sử)

> ⚠️ **Thay đổi quan trọng ở v2.0**: bản trước dùng "trend score" xấp xỉ từ 3 pivot (logic sai, dễ cho kết quả không khớp cấu trúc thật). Từ v2.0, MTF chạy **đúng state machine SMC** (`smc.f_process_bar` từ library [smc_core](smc-core.md)) bên trong `request.security()` cho từng khung thời gian, dùng wrapper pattern để tạo execution context độc lập trên TF đích.

```pinescript
f_run_smc(pivot_len, seed_mode) =>
    var smc.SwingState s = smc.f_init_state()
    if not s.seeded
        s := seed_mode == "Pivot Seed" ? smc.f_seed_pivot(...) : smc.f_seed_session(s)
    if s.seeded
        s := smc.f_process_bar(s)
    s

mtf_s1 := request.security(syminfo.tickerid, mtf_tf1, f_run_smc(pivotLength, seedMode), lookahead=barmerge.lookahead_off)
```

Bảng MTF hiển thị trend (BULL/BEAR/WAIT) thật từ `SwingState.trend` kèm HH/HL hoặc LL/LH hiện tại của từng khung thời gian (tối đa 3 TF, `mtf_tf1/2/3`, có thể đặt `"None"` để tắt).

### So Sánh 2 Phiên Bản

| | Base (v2.1) | Dashboard MTF |
|---|---|---|
| **File** | `indicators/smc_market_structure.pine` | `indicators/smc_mtf_dashboard.pine` |
| **State machine** | Dùng `smc_core` trực tiếp trên chart TF (không qua `request.security()`) | State machine riêng (không dùng `smc_core`), chạy trên nến đã đóng của từng khung |
| **Lọc OB theo chặng, HLw/LHw** | Có (v2.1) | Không |
| **request.security()** | 0 | 3 (mỗi khung một lần) |
| **Phù hợp** | Máy yếu, chart đơn giản | Phân tích đa khung thời gian |

---

## Kế Hoạch Phát Triển

### v2.1 (Đã Hoàn Thành — 2026-11-29)

Phát triển qua các bản 2.1.1 → 2.1.8, publish thành 2.1. Backup bản trước: `indicators/hist/smc_market_structure_v2.0.pine`.

- [x] **Lọc OB theo chặng swing**: checkbox mới, chặng L→H giữ OB discount, chặng H→L giữ OB premium, luxOB và OB đang hình thành luôn hiện. Xem [Lọc OB theo chặng swing](#lọc-ob-theo-chặng-swing-v21).
- [x] **luxOB**: nhãn cho OB có nến gốc ngược chiều, kèm input màu chữ.
- [x] **HLw/LHw**: uptrend HL1→HH1→HL2→HH2, nếu râu HL2 chưa xuống tới ngưỡng pullback (mặc định 50%) của chặng HL1–HH1 thì HL2 ghi là HLw. Downtrend tương tự cho LH2. Không xét cặp seed và cặp đầu tiên sau CHoCH. Có input ngưỡng và độ trong suốt nhãn.
- [x] **Sửa lỗi**: tắt "Hiển Thị" FVG/OG/VI làm mất luôn OB (lỗi có từ v2.0). Imbalance giờ luôn được phát hiện, checkbox chỉ quyết định vẽ box và alert. Hệ quả: FVG không còn trùng OG dù OG đang tắt.
- [x] **Quota box**: giới hạn số box mỗi loại FVG/OG/VI (mặc định 100, tối đa 130), midline FVG xoá theo box. Box OB không còn bị TradingView tự xoá.
- [x] **Ẩn FVG/OG/VI đã lấp**: tuỳ chọn xoá box khi gap đã lấp hết.
- [x] **Dashboard**: "CHƯA XÁC ĐỊNH" khi `trend = 0`, thêm chữ Premium/Discount ở dòng "Vị trí trong Swing".
- [x] **Alert**: thêm Bullish/Bearish BoS. Alert CHoCH đổi sang `barstate.isconfirmed and st.event == ±2`, bỏ 4 biến trung gian.
- [x] **Bỏ**: dashboard Tần Suất / Đã Lấp, nhóm input "Dashboard Imbalance", các bộ đếm OB chỉ dùng cho bảng này.
- [x] **Rút gọn**: kiểm tra `max_ob_active` gộp vào `add_ob()`, xử lý OB từ 4 vòng lặp còn 3, khối đặt style OB gộp lại. File giảm từ 864 xuống khoảng 780 dòng.

### v2.0 (Đã Hoàn Thành — 2026-11-24)

- [x] Migrate sang dùng library [`smc_core`](smc-core.md) (`import anthonydang/smc_core/3 as smc`) — trước đây file này tự chứa toàn bộ state machine riêng, tách biệt với bản MTF/strategy (xem ghi chú sai ở mục "v2.0 (2026-07-10)" bên dưới — lần migrate đó trên thực tế KHÔNG áp dụng cho file base).
- [x] Thay 13 biến `var` rời rạc (trend, hh_bar, hh_price, ...) bằng 1 UDT `smc.SwingState`.
- [x] Thay `type OrderBlock` viết tay bằng `smc.OrderBlock` (export từ `smc_core` v1.3) — trước đó bị lặp code y hệt với `strategies/smc_strategy.pine`.
- [x] Thay hàm `imbalance_detection`/`bull_filled`/`bear_filled`/`get_imb_text_size`/`get_line_style`/`get_dashboard_pos` viết tay bằng hàm export tương ứng của `smc_core`.
- [x] **Phát hiện và tránh 1 bug khi migrate**: UDT trong Pine là reference type — `smc.SwingState old_st = st` rồi `st := smc.f_process_bar(st)` chỉ alias cùng object, KHÔNG snapshot được giá trị trước khi chạy state machine (field nào bị hàm mutate thì đọc qua "old_st" vẫn ra giá trị MỚI). Khắc phục bằng cách snapshot từng field cần dùng ra biến nguyên thuỷ (int/float) trước khi gọi `smc.f_process_bar`. **Bug này vẫn còn tồn tại trong `smc_market_structure_mtf.pine` (tới v2.2)** — khiến nhánh vẽ label HH/HL/LL/LH khi swing mới được xác nhận không bao giờ chạy (điều kiện `old_st.cand_type != 0 and st.cand_type == 0` luôn sai). Chưa sửa trong lần làm việc này (ngoài phạm vi yêu cầu ban đầu — chỉ migrate base indicator); cần fix riêng ở `smc_market_structure_mtf.pine` sau — xem mục "v2.2 — Chỉ bản MTF" trong Changelog bên dưới (chỉ bump version import, không sửa bug này).
- [x] Giữ nguyên cơ chế cache tăng dần (`tp_scanned`) cho Temp Pivot — không đổi sang cách quét lại toàn range mỗi bar như bản MTF, để tránh tốn hiệu năng trên range dài (Pivot Seed trên timeframe lớn).
- [x] Backup bản trước khi sửa: `indicators/hist/smc_market_structure_v1.16.pine`.

### v1.16 (Đã Hoàn Thành — 2026-11-15)

- [x] Kiểu viền OB có thêm lựa chọn `None` cho cả trạng thái Active và Mitigated.
- [x] Nhãn BoS và CHoCH nằm ở giữa đường thay vì phía trên. Nền nhãn trong suốt, đường đi xuyên sau chữ.

### v1.15 (Đã Hoàn Thành — 2026-11-15)

- [x] Thêm nhóm input "Định Dạng OB": kiểu viền Active, độ trong suốt và kiểu viền Mitigated. Mặc định khớp hành vi cũ.

### v1.14 (Đã Hoàn Thành — 2026-11-15)

- [x] OB vừa mitigated hiện theo checkbox "Hiển Thị OB Vừa Mitigated" ở mọi bộ lọc, kể cả `Active`. Các OB mitigated khác vẫn theo bộ lọc.

### v1.13 (Đã Hoàn Thành — 2026-11-15)

- [x] Session Seed: H và L của nến đầu session là mốc tạm, chưa phải cực trị. Khi nến n đóng trên H, L đầu được gán HL và bắt đầu săn HH. Khi nến n đóng dưới L, H đầu được gán LH và bắt đầu săn LL. Pivot Seed không đổi.

### v1.12 (Đã Hoàn Thành — 2026-11-15)

- [x] Mỗi bar chỉ hiển thị một nhãn cấu trúc (HH/HL/LL/LH). Khi hai nhãn trùng bar, nhãn xác nhận sau sẽ thay nhãn cũ. Logic tìm đỉnh đáy không đổi.

### v1.11 (Đã Hoàn Thành — 2026-11-15)

- [x] Đưa `ta.pivothigh` / `ta.pivotlow` ra scope chung, không còn nằm trong block seeding có điều kiện.
- [x] Gộp 4 khối xác nhận HH/LL thành 2 nhánh: hai trend dùng chung logic săn, chỉ khác ở nhánh chưa săn.
- [x] Bỏ biến `last_mitigated_idx`. OB vừa mitigated được tìm bằng một lần quét mảng mỗi bar, hiển thị không đổi.
- [x] Gom 8 lệnh `table.cell` của bảng SMC bằng hàm `set_smc_row()`.
- [ ] Không làm: gate `ta.atr(200)` theo `imb_width_method`. `ta.atr` là RMA, chi phí O(1) mỗi bar nên lợi ích nhỏ. Đặt `ta` trong biểu thức điều kiện cũng có rủi ro về state, nên giữ nguyên.

### v1.10 (Đã Hoàn Thành — 2026-11-15)

- [x] Alert CHoCH chỉ bắn khi nến đóng (`barstate.isconfirmed`) và giá đóng vẫn vượt mức đã phá, giống BOS.
- [x] Temp pivot (HL?/LH?) cập nhật dần từng bar thay vì quét lại toàn bộ khoảng săn.
- [ ] Chưa làm: gom 4 khối xác nhận HH/LL, gom bảng dashboard, bỏ `last_mitigated_idx`.

### v1.9 (Đã Hoàn Thành — 2026-11-15)

- [x] Sửa alert CHoCH bị bắn lặp ở mọi bar sau lần đầu: cờ được reset mỗi bar.
- [x] Dashboard imbalance: các hàm đếm gap đã lấp chỉ chạy khi bật `Hiển Thị Dashboard`.
- [x] Box OB: kéo dài và đổi style chỉ tính ở bar cuối, giảm việc vẽ lại mỗi bar.
- [x] Gọn code: helper `add_ob()` và `evict_oldest_ob()` thay cho các khối lặp tạo/xoá OB.
- [x] Backup bản trước khi sửa: `indicators/hist/smc_market_structure_v1.8b.pine`.
- [ ] Chưa làm: quét lại temp pivot mỗi bar, gom khối xác nhận HH/LL, gom bảng dashboard, bỏ `last_mitigated_idx`.

### v2.2 — Chỉ bản MTF (Đã Hoàn Thành — 2026-11-24)

- [x] Đổi `import anthonydang/smc_core/2` → `anthonydang/smc_core/3` — `smc_core` publish lại (thêm `OrderBlock`, `f_imbalance_detection`,...) nên mọi file import phải cập nhật version theo quy định `.claude/CLAUDE.md`, dù file này không dùng các hàm mới. **KHÔNG sửa bug aliasing UDT** `old_st = st` (xem Changelog v2.0 bản base phía trên) — ngoài phạm vi lần làm việc này.
- [x] **Phát hiện và fix 1 lỗi compile có sẵn từ trước, không liên quan `smc_core`**: dòng continuation của ternary nhiều dòng (gán `pos_color_val`) có indent = 40 khoảng trắng — chia hết cho 4 — khiến Pine không nhận ra là dòng tiếp nối, báo lỗi "end of line without line continuation" khi validate qua `mcp-tv-validate-pine-script`. Đã kiểm chứng: lỗi xảy ra với indent chia hết cho 4 (8, 40), chạy đúng với indent không chia hết cho 4 (17, 34, 38) — xem mục "Cạm Bẫy Thường Gặp" mới trong `.claude/CLAUDE.md`. Sửa về indent 38 (giống cách hành văn đã dùng ở bản base).
- [x] Backup v2.1 tại `indicators/hist/smc_market_structure_mtf_v2.1.pine`.

### v2.1 — Chỉ bản MTF (Đã Hoàn Thành — 2026-11-22)

- [x] Đổi `import mrdungx2603/smc_core/1` → `anthonydang/smc_core/2` — gộp về 1 account TradingView duy nhất (theo yêu cầu người dùng, xem `.claude/CLAUDE.md` mục "Tài Khoản TradingView"). Base indicator không đổi (không import library).
- [x] Đồng thời nhận fix bug `trigger_bar` ở `smc_core` v1.1 (xem [docs/smc-core.md](smc-core.md#changelog)) — kết quả HH/HL/LL/LH tính chính xác hơn, không phải regression.
- [x] Backup bản trước khi sửa: `indicators/hist/smc_market_structure_mtf_v2.0.pine`.

### v2.0 — Chỉ MTF + Strategy (Đã Hoàn Thành — 2026-07-10)

- [x] Tách UDT `SwingState` + state machine (`f_process_bar`, `f_seed_pivot`, `f_seed_session`, `f_find_extreme`...) ra thư viện dùng chung [`smc_core`](smc-core.md), dùng lại ở cả `smc_strategy.pine` và bản MTF.
- [x] MTF: viết lại hoàn toàn — chạy **state machine SMC thật** qua `request.security()` wrapper cho từng timeframe, thay cho "trend score" xấp xỉ từ 3 pivot (logic sai ở bản cũ) — giảm ~254 dòng (751→497).
- [x] Backup các bản trước khi refactor vào `indicators/hist/` và `strategies/hist/`.
- ⚠️ **Đính chính (2026-11-24)**: mục này TRƯỚC ĐÂY ghi nhầm là base indicator (`smc_market_structure.pine`) cũng đã migrate sang `smc_core` ở v2.0 này — thực tế KHÔNG đúng, file base vẫn tự chứa state machine riêng cho tới v1.16. Việc migrate base indicator thực sự chỉ xảy ra ở mục "v2.0 (2026-11-24)" phía trên.

### v1.4 (Đã Hoàn Thành — 2026-06-21)

- [x] FVG (Fair Value Gap) detection + visualization
- [x] OG (Opening Gap) detection + visualization
- [x] VI (Volume Imbalance) detection + visualization
- [x] Order Block (OB) detection từ FVG/OG/VI
- [x] OB mitigation tracking + visualization
- [x] Bộ lọc hiển thị OB (All / Active / Mitigated)
- [x] Dashboard imbalance thống kê FVG + OG + VI + OB
- [x] Alert conditions cho FVG, OG, VI
- [x] Tối ưu giao diện bảng cho nền chart sáng
- [x] Cơ chế giới hạn drawing objects (max_ob_active)

### v1.5 (Dự Kiến)

- [ ] Chuyển đổi sang Strategy để backtest tín hiệu OB
- [ ] Liquidity sweep detection
- [ ] Tự động vẽ trendline nối các điểm cấu trúc
- [ ] Inducement (IDM) — cấu trúc phụ để tinh chỉnh entry
- [ ] Tín hiệu Buy/Sell dựa trên OB + Market Structure + Premium/Discount

### Ý Tưởng Xa Hơn

- [ ] ICT Killzone highlight (London Open, New York Open)
- [ ] Tích hợp Volume Profile
- [ ] Export thành Library để tái sử dụng

---

## Tham Khảo

- [Pine Script v6 Documentation](https://www.tradingview.com/pine-script-docs/en/v6/)
- Smart Money Concepts (SMC) — phương pháp giao dịch dựa trên hành vi của tổ chức lớn
- Imbalance Detector logic adapted from LuxAlgo (CC BY-NC-SA 4.0)
