# Website (Docusaurus) — cấu trúc npm

Dự án dùng [Docusaurus](https://docusaurus.io/) để tạo website tĩnh.

## Yêu cầu
- Node.js >= 20 (theo engines trong package.json)
- npm đã cài sẵn

## Cài đặt

```bash
npm install
```

## Phát triển (local)

```bash
npm run start
```

Server dev sẽ mở ở http://localhost:3000 và tự động reload khi chỉnh sửa.

## Build sản phẩm

```bash
npm run build
```

Sinh static vào thư mục `build/` để phục vụ bằng bất kỳ dịch vụ hosting tĩnh nào.

## Phục vụ nội bộ (xem bản build)

```bash
npm run serve
```

Phục vụ nội dung trong `build/` tại http://localhost:3000.

## Triển khai GitHub Pages

Sử dụng SSH:

```bash
USE_SSH=true npm run deploy
```

Không dùng SSH:

```bash
GIT_USER=<your-github-username> npm run deploy
```

Lệnh deploy sẽ build và đẩy nội dung lên nhánh `gh-pages`.

## Scripts có sẵn
- `npm run start` — chạy dev server
- `npm run build` — build production
- `npm run serve` — phục vụ thư mục `build/`
- `npm run deploy` — triển khai lên GitHub Pages
- `npm run clear` — xoá cache Docusaurus
- `npm run swizzle` — tuỳ biến theme/plugin
- `npm run write-translations` — xuất bản dịch
- `npm run write-heading-ids` — sinh heading IDs
- `npm run typecheck` — kiểm tra type TypeScript
