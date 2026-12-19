# AI Chat

Repo của app AI Chat - Chat With Character. Hiện có design token: các biến thiết kế của app (Android, khung 360 × 800), lấy từ trang Foundation trong tệp Figma "AI CHAT - A005". Lấy ngày 19/12/2026.

| Tệp | Dùng để |
|---|---|
| `design-tokens/tokens.json` | Nguồn gốc, giữ nguyên tên biến trong Figma. Sửa ở đây. |
| `design-tokens/tokens.css` | Biến CSS, tự sinh từ `tokens.json`. Không sửa tay. |
| `design-tokens/build.mjs` | Sinh lại `tokens.css` và báo lỗi nếu token trỏ sai. |

## Chọn token nào

Màu chia 2 cấp, cấp sau trỏ về cấp trước:

```
palette            semantic
Polar Green/400 →  surface/brand/primary
#b1fa63            nền màu thương hiệu (xanh chanh)
```

1. Trên màn hình, dùng token **semantic** theo vai trò: surface là nền, text & icon là chữ và icon, stroke là viền, state là trạng thái.
2. Không dùng thẳng **palette**. Palette chỉ để semantic trỏ vào.
3. Tệp Figma chưa có token component, nên nút, bong bóng chat, chip... cũng dùng semantic.

Khoảng cách dùng `gap & margin`, bo góc dùng `corner radius`, không dùng `root`. Chữ dùng cả kiểu chữ (ví dụ `body/14px/regular`), không ghép lẻ cỡ chữ với chiều cao dòng.

```css
@import './design-tokens/tokens.css';

.send-button {
  background: var(--ac-surface-brand-primary);
  color: var(--ac-text-icon-primary-inverse);
  padding: var(--ac-gap-margin-12) var(--ac-gap-margin-16);
  border-radius: var(--ac-corner-radius-full);
}
```

App chỉ có giao diện tối, nên bộ semantic có một mode duy nhất. `tokens.css` không kèm font, dự án cần tự nạp Archivo.

## Cập nhật khi Figma đổi

1. Sửa giá trị trong `tokens.json`.
2. Chạy `node design-tokens/build.mjs` (không cần cài gói nào).
3. Sửa bảng dưới đây nếu thêm, xoá hoặc đổi giá trị token, rồi commit cả ba tệp.

Cách viết trong `tokens.json`: `{palette.neutral.900}` là trỏ tới token khác. Màu có `$extensions.mix` là màu gốc nhân độ mờ, `$value` là kết quả đã tính.

## Semantic (57)

Cột "Có trên màn" đánh dấu token đã gắn vào ít nhất một lớp ngoài trang Foundation. Ô trống nghĩa là đã khai báo nhưng chưa thấy gắn.

| Token Figma | Biến CSS | Giá trị | Có trên màn |
|---|---|---|---|
| surface/neutral/primary | `--ac-surface-neutral-primary` | `neutral/900` `#1a1a1a` | ✓ |
| surface/neutral/second | `--ac-surface-neutral-second` | `neutral/800` `#2f2f2f` | ✓ |
| surface/neutral/tertiary | `--ac-surface-neutral-tertiary` | `neutral/500` `#767676` | ✓ |
| surface/neutral/inverse | `--ac-surface-neutral-inverse` | `neutral/0` `#ffffff` | ✓ |
| surface/neutral/light-overlay | `--ac-surface-neutral-light-overlay` | `neutral/0` × 8% `#ffffff14` | ✓ |
| surface/neutral/dark-overlay | `--ac-surface-neutral-dark-overlay` | `neutral/900` × 24% `#1a1a1a3d` | ✓ |
| surface/brand/primary | `--ac-surface-brand-primary` | `Polar Green/400` `#b1fa63` | ✓ |
| surface/brand/secondary | `--ac-surface-brand-secondary` | `volcano/500` `#ff7a45` | ✓ |
| surface/brand/subtle | `--ac-surface-brand-subtle` | `brand/200` `#d1ede0` |  |
| surface/brand/overlay | `--ac-surface-brand-overlay` | `Polar Green/500` × 20% `#90de3933` | ✓ |
| surface/brand/danger | `--ac-surface-brand-danger` | `red/600` `#f5222d` | ✓ |
| surface/state/success | `--ac-surface-state-success` | `Polar Green/600` `#6fbd2a` |  |
| surface/state/success-subtle | `--ac-surface-state-success-subtle` | `Polar Green/100` `#f3ffe8` |  |
| surface/state/warning | `--ac-surface-state-warning` | `Calendula Gold/600` `#faad14` |  |
| surface/state/warning-subtle | `--ac-surface-state-warning-subtle` | `Calendula Gold/100` `#fffbe6` |  |
| surface/state/error | `--ac-surface-state-error` | `red/600` `#f5222d` |  |
| surface/state/error-subtle | `--ac-surface-state-error-subtle` | `red/100` `#fff1f0` |  |
| surface/state/info | `--ac-surface-state-info` | `brand/600` `#02a262` |  |
| surface/state/info-subtle | `--ac-surface-state-info-subtle` | `brand/100` `#e8f6ef` |  |
| surface/overlay/scrim | `--ac-surface-overlay-scrim` | `neutral/900` × 60% `#1a1a1a99` | ✓ |
| surface/overlay/brand | `--ac-surface-overlay-brand` | `Polar Green/400` × 16% `#b1fa6329` | ✓ |
| surface/overlay/danger | `--ac-surface-overlay-danger` | `red/600` × 16% `#f5222d29` | ✓ |
| surface/overlay/success | `--ac-surface-overlay-success` | `brand/500` × 16% `#3dba8229` | ✓ |
| surface/overlay/info | `--ac-surface-overlay-info` | `Geek Blue/500` × 16% `#597ef729` | ✓ |
| text & icon/primary/primary | `--ac-text-icon-primary-primary` | `neutral/100` `#e2e2e2` | ✓ |
| text & icon/primary/secondary | `--ac-text-icon-primary-secondary` | `neutral/200` `#c6c6c6` | ✓ |
| text & icon/primary/tertiary | `--ac-text-icon-primary-tertiary` | `neutral/400` `#909090` | ✓ |
| text & icon/primary/inverse | `--ac-text-icon-primary-inverse` | `neutral/900` `#1a1a1a` | ✓ |
| text & icon/primary/strong | `--ac-text-icon-primary-strong` | `neutral/0` `#ffffff` | ✓ |
| text & icon/state/success | `--ac-text-icon-state-success` | `brand/500` `#3dba82` | ✓ |
| text & icon/state/warning | `--ac-text-icon-state-warning` | `volcano/600` `#fa541c` | ✓ |
| text & icon/state/error | `--ac-text-icon-state-error` | `red/600` `#f5222d` | ✓ |
| text & icon/state/info | `--ac-text-icon-state-info` | `Geek Blue/500` `#597ef7` | ✓ |
| text & icon/brand/primary | `--ac-text-icon-brand-primary` | `Polar Green/400` `#b1fa63` | ✓ |
| text/brand/primary | `--ac-text-brand-primary` | `brand/700` `#028451` |  |
| text/brand/secondary | `--ac-text-brand-secondary` | `gold/500` `#b79124` |  |
| icon/primary/primary | `--ac-icon-primary-primary` | `neutral/900` `#1a1a1a` |  |
| icon/primary/secondary | `--ac-icon-primary-secondary` | `neutral/700` `#454545` |  |
| icon/primary/tertiary | `--ac-icon-primary-tertiary` | `neutral/500` `#767676` |  |
| icon/primary/inverse | `--ac-icon-primary-inverse` | `neutral/0` `#ffffff` |  |
| icon/brand/primary | `--ac-icon-brand-primary` | `brand/500` `#3dba82` |  |
| icon/brand/secondary | `--ac-icon-brand-secondary` | `gold/500` `#b79124` |  |
| icon/state/info | `--ac-icon-state-info` | `brand/600` `#02a262` |  |
| icon/state/error | `--ac-icon-state-error` | `red/600` `#f5222d` |  |
| icon/state/warning | `--ac-icon-state-warning` | `Calendula Gold/600` `#faad14` |  |
| icon/state/success | `--ac-icon-state-success` | `Polar Green/600` `#6fbd2a` |  |
| stroke/neutral/primary | `--ac-stroke-neutral-primary` | `neutral/800` `#2f2f2f` | ✓ |
| stroke/neutral/second | `--ac-stroke-neutral-second` | `neutral/700` `#454545` | ✓ |
| stroke/neutral/inverse | `--ac-stroke-neutral-inverse` | `neutral/0` `#ffffff` | ✓ |
| stroke/neutral/overlay-primary | `--ac-stroke-neutral-overlay-primary` | `neutral/0` × 16% `#ffffff29` | ✓ |
| stroke/neutral/overlay-secondary | `--ac-stroke-neutral-overlay-secondary` | `neutral/200/a80` `#edededcc` |  |
| stroke/brand/primary | `--ac-stroke-brand-primary` | `brand/600` `#02a262` | ✓ |
| stroke/brand/secondary | `--ac-stroke-brand-secondary` | `gold/500` `#b79124` |  |
| stroke/state/success | `--ac-stroke-state-success` | `Polar Green/600` `#6fbd2a` | ✓ |
| stroke/state/warning | `--ac-stroke-state-warning` | `Calendula Gold/600` `#faad14` |  |
| stroke/state/error | `--ac-stroke-state-error` | `red/600` `#f5222d` | ✓ |
| stroke/state/info | `--ac-stroke-state-info` | `brand/600` `#02a262` |  |

## Palette (143)

Không dùng thẳng trên màn hình, chỉ để token semantic trỏ vào. Biến CSS dạng `--ac-polar-green-400`.

| Dải | 0 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 | 1000 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| brand |  | `#e8f6ef` | `#d1ede0` | `#a9dec5` | `#79cda5` | `#3dba82` | `#02a262` | `#028451` | `#016541` | `#01452d` |  |
| gold |  | `#fbf7ea` | `#f5eacb` | `#ead69b` | `#d7b85e` | `#b79124` | `#94731f` | `#725719` | `#513d12` | `#30240b` |  |
| red |  | `#fff1f0` | `#ffccc7` | `#ffa39e` | `#ff7875` | `#ff4d4f` | `#f5222d` | `#cf1322` | `#a8071a` | `#820014` | `#5c0011` |
| volcano |  | `#fff2e8` | `#ffd8bf` | `#ffbb96` | `#ff9c6e` | `#ff7a45` | `#fa541c` | `#d4380d` | `#ad2102` | `#871400` | `#610800` |
| orange |  | `#fff7e6` | `#ffe7ba` | `#ffd591` | `#ffc069` | `#ffa940` | `#fa8c16` | `#d46b08` | `#ad4e00` | `#873800` | `#612500` |
| Calendula Gold |  | `#fffbe6` | `#fff1b8` | `#ffe58f` | `#ffd666` | `#ffc53d` | `#faad14` | `#d48806` | `#ad6800` | `#874d00` | `#613400` |
| Yellow |  | `#feffe6` | `#ffffb8` | `#fffb8f` | `#fff566` | `#ffec3d` | `#fadb14` | `#d4b106` | `#ad8b00` | `#876800` | `#614700` |
| Lime |  | `#fcffe6` | `#f4ffb8` | `#eaff8f` | `#d3f261` | `#bae637` | `#a0d911` | `#7cb305` | `#5b8c00` | `#3f6600` | `#254000` |
| Polar Green |  | `#f3ffe8` | `#e2ffc7` | `#caff95` | `#b1fa63` | `#90de39` | `#6fbd2a` | `#519821` | `#37741d` | `#215215` | `#0f320c` |
| Cyan |  | `#e6fffb` | `#b5f5ec` | `#87e8de` | `#5cdbd3` | `#36cfc9` | `#13c2c2` | `#08979c` | `#006d75` | `#00474f` | `#002329` |
| Geek Blue |  | `#f0f5ff` | `#d6e4ff` | `#adc6ff` | `#85a5ff` | `#597ef7` | `#2f54eb` | `#1d39c4` | `#10239e` | `#061178` | `#030852` |
| Golden Purple |  | `#f9f0ff` | `#efdbff` | `#d3adf7` | `#b37feb` | `#9254de` | `#722ed1` | `#531dab` | `#391085` | `#22075e` | `#120338` |
| Magenta |  | `#fff0f6` | `#ffd6e7` | `#ffadd2` | `#ff85c0` | `#f759ab` | `#eb2f96` | `#c41d7f` | `#9e1068` | `#780650` | `#520339` |
| neutral | `#ffffff` | `#e2e2e2` | `#c6c6c6` | `#aaaaaa` | `#909090` | `#767676` | `#5d5d5d` | `#454545` | `#2f2f2f` | `#1a1a1a` |  |

Màu có độ mờ sẵn: `gold/400/a20` `#d7b85e33`, `neutral/100/a50` `#f7f7f780`, `neutral/900/a16` `#1a1a1a29`, `neutral/0/a80` `#ffffffcc`, `neutral/200/a80` `#edededcc`.

## Kích thước (61)

| Nhóm | Token | Giá trị |
|---|---|---|
| root | `0`, `1`, `2`, `4`, `6`, `8`, `10`, `12`, `14`, `16`, `20`, `24`, `28`, `32`, `36`, `40`, `48`, `56`, `64`, `72`, `80`, `96` | 0px, 1px, 2px, 4px, 6px, 8px, 10px, 12px, 14px, 16px, 20px, 24px, 28px, 32px, 36px, 40px, 48px, 56px, 64px, 72px, 80px, 96px |
| gap & margin | `2`, `4`, `6`, `8`, `12`, `16`, `20`, `24`, `32`, `40`, `48`, `64` | 2px, 4px, 6px, 8px, 12px, 16px, 20px, 24px, 32px, 40px, 48px, 64px |
| corner radius | `4`, `6`, `8`, `12`, `16`, `20`, `24`, `full` | 4px, 6px, 8px, 12px, 16px, 20px, 24px, 999px |
| border | `1`, `2` | 1px, 2px |
| opacity | `3`, `8`, `12`, `16`, `24`, `32`, `48`, `64`, `72` | 0.03, 0.08, 0.12, 0.16, 0.24, 0.32, 0.48, 0.64, 0.72 |
| layout/android-360 | `width`, `height` | 360px, 800px |
| layout/android | `status-bar`, `header`, `navigation-bar`, `system-navigation`, `grid-margin`, `grid-gutter` | 24px, 64px, 80px, 24px, 16px, 16px |

## Biến chữ (27)

| Nhóm | Token | Giá trị |
|---|---|---|
| font-family | `base` | Archivo |
| font-style | `regular`, `medium`, `bold`, `Black Italic` | Regular, Medium, Bold, Black Italic |
| font-size | `10`, `12`, `14`, `16`, `18`, `24`, `32`, `48`, `56`, `64`, `20` | 10px, 12px, 14px, 16px, 18px, 24px, 32px, 48px, 56px, 64px, 20px |
| line-height | `14`, `18`, `20`, `24`, `26`, `32`, `40`, `56`, `64`, `72`, `28` | 14px, 18px, 20px, 24px, 26px, 32px, 40px, 56px, 64px, 72px, 28px |

## Kiểu chữ (33)

Font Archivo. Dùng class theo kiểu chữ, ví dụ `.ac-body-14-regular`.

| Style Figma | Class CSS | Cỡ / dòng | Đậm | Có trên màn |
|---|---|---|---|---|
| heading/64px/bold.Ag | `.ac-heading-64-bold` | 64px / 72px | 700 |  |
| heading/64px/medium.Ag | `.ac-heading-64-medium` | 64px / 72px | 500 | ✓ |
| heading/56px/bold.Ag | `.ac-heading-56-bold` | 56px / 64px | 700 |  |
| heading/56px/medium.Ag | `.ac-heading-56-medium` | 56px / 64px | 500 |  |
| heading/48px/bold.Ag | `.ac-heading-48-bold` | 48px / 56px | 700 | ✓ |
| heading/48px/medium.Ag | `.ac-heading-48-medium` | 48px / 56px | 500 |  |
| heading/32px/bold.Ag | `.ac-heading-32-bold` | 32px / 40px | 700 | ✓ |
| heading/32px/medium.Ag | `.ac-heading-32-medium` | 32px / 40px | 500 |  |
| heading/18px/bold.ag | `.ac-heading-18-bold` | 18px / 26px | 700 | ✓ |
| heading/18px/medium.Ag | `.ac-heading-18-medium` | 18px / 26px | 500 | ✓ |
| body/24px/regular.ag | `.ac-body-24-regular` | 24px / 32px | 400 |  |
| body/24px/medium.ag | `.ac-body-24-medium` | 24px / 32px | 500 | ✓ |
| body/24px/bold.ag | `.ac-body-24-bold` | 24px / 32px | 700 | ✓ |
| body/16px/regular.ag | `.ac-body-16-regular` | 16px / 24px | 400 | ✓ |
| body/16px/medium.ag | `.ac-body-16-medium` | 16px / 24px | 500 | ✓ |
| body/16px/bold.ag | `.ac-body-16-bold` | 16px / 24px | 700 | ✓ |
| body/14px/regular.ag | `.ac-body-14-regular` | 14px / 20px | 400 | ✓ |
| body/14px/medium.ag | `.ac-body-14-medium` | 14px / 20px | 500 | ✓ |
| body/14px/bold.ag | `.ac-body-14-bold` | 14px / 20px | 700 | ✓ |
| body/12px/regular.ag | `.ac-body-12-regular` | 12px / 18px | 400 | ✓ |
| body/12px/medium.ag | `.ac-body-12-medium` | 12px / 18px | 500 | ✓ |
| body/12px/bold.ag | `.ac-body-12-bold` | 12px / 18px | 700 | ✓ |
| body/10px/regular.ag | `.ac-body-10-regular` | 10px / 14px | 400 | ✓ |
| body/10px/medium.ag | `.ac-body-10-medium` | 10px / 14px | 500 | ✓ |
| body/10px/bold.ag | `.ac-body-10-bold` | 10px / 14px | 700 | ✓ |
| button/18px/bold.ag | `.ac-button-18-bold` | 18px / 26px | 800 nghiêng | ✓ |
| button/18px/medium.ag | `.ac-button-18-medium` | 18px / 26px | 500 | ✓ |
| button/18px/bold-italic.ag | `.ac-button-18-bold-italic` | 18px / 26px | 700 nghiêng | ✓ |
| button/20px/bold.ag | `.ac-button-20-bold` | 20px / 28px | 700 | ✓ |
| button/14px/bold-italic.ag | `.ac-button-14-bold-italic` | 14px / 20px | 700 nghiêng |  |
| token/18px.BI.AG | `.ac-token-18-black-italic` | 18px / 26px | 900 nghiêng | ✓ |
| token/10px.BI.AG | `.ac-token-12-black-italic` | 12px / 14px | 900 nghiêng | ✓ |
| token/10px.BI.AG | `.ac-token-10-black-italic` | 10px / 14px | 900 nghiêng | ✓ |

## Hiệu ứng (4)

| Style Figma | Class CSS | Gồm | Có trên màn |
|---|---|---|---|
| background blur | `.ac-effect-background-blur` | blur nền 24px | ✓ |
| intershadown/primary | `.ac-effect-intershadown-primary` | bóng trong 0px 0px blur 3.63px `#ffffffa6` |  |
| intershadown/accent | `.ac-effect-intershadown-accent` | bóng trong 0px 0px blur 3.63px `#ffffffa6`, blur nền 19.2px | ✓ |
| dropdown/accent | `.ac-effect-dropdown-accent` | bóng trong 0px 0px blur 5px `#ffffffa6`, bóng 0px 0px blur 3.67px `#d7ffa73d` |  |

## Điểm cần lưu ý trong tệp Figma

- **Nhãn trên trang Color Semantic không khớp biến thật.** Ví dụ thẻ `surface/neutral/primary` ghi `→ neutral/100` nhưng biến trỏ `neutral/900`; `surface/brand/primary` ghi `→ brand/600` nhưng biến trỏ `Polar Green/400` (xanh chanh); `surface/brand/secondary` ghi `→ gold/400/a20` nhưng biến trỏ `volcano/500` (cam). Repo này theo biến, không theo nhãn.
- **`brand/*` trong palette là xanh ngọc, còn màu thương hiệu thật trên màn là `Polar Green/400`.** Các token `text/brand/*`, `icon/*` và `surface/state/*` (đang trỏ `brand/*`) đều chưa gắn vào lớp nào.
- **Màu ghép độ mờ trỏ tới biến opacity của một thư viện khác**, không phải nhóm `opacity` trong tệp. Mình đọc giá trị đã tính trong tệp: `light-overlay` 8%, `dark-overlay` 24%, `stroke/neutral/overlay-primary` 16%.
- **`surface/overlay/success` trỏ `brand/500`** (xanh ngọc), trong khi `surface/state/success` trỏ `Polar Green/600`.
- **Màu có độ mờ sẵn lệch màu gốc:** `neutral/100/a50` là `#f7f7f7` chứ không phải `neutral/100` `#e2e2e2`; `neutral/200/a80` là `#ededed` chứ không phải `#c6c6c6`.
- **Tên giữ đúng như Figma, kể cả chỗ sai chính tả:** `intershadown/*` (inner shadow), `surface/neutral/second`.
- **Hai style cùng tên `token/10px.BI.AG`**, một cái thật ra là 12px. Ở đây đặt lại thành `token/12-black-italic` và `token/10-black-italic`. **`button/18px/bold.ag` thật ra là ExtraBold Italic.**
- **Trang Typography ghi "Roboto" nhưng mọi kiểu chữ dùng Archivo.** `body/10px/*` có dòng 14px, không phải 16px như thang `line-height`.
- **Còn bộ biến cũ `AI Chat / Color` và `AI Chat / Dimension`** (24 biến, không nằm trên trang Foundation) vẫn gắn trong vài component. Repo này không đưa vào; nên chuyển các lớp đó sang bộ mới rồi xoá bộ cũ.
- **`layout/android/grid-gutter` là 16px**, bằng lề, khác thông số thường gặp 12px.
- Các style cũ (`AI Chat/*`, `AI Chat v2/*`, `AI Chat v3/*`), style bàn phím G-Board và các style gradient `Pro gradient/*` chưa đưa vào đây.
