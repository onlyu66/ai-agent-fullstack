# Hướng dẫn thực hành: Làm nhiều màn hình song song

Tài liệu này hướng dẫn **cụ thể từng bước** để làm nhiều màn hình cùng lúc (ví dụ **`Orders`** và **`Receipts`**) theo đúng luồng Git **`main` ← `develop` ← `feat/*` (tạo PR vào `develop`)**, giữ toàn bộ dự án gọn bên trong thư mục repo Frontend của bạn (`<frontend-repo>/`, đổi tên từ template `vite-project` theo dự án thật).

---

## 1. Hiểu nhanh trong 30 giây: Có 2 cách, khác nhau ở đâu?

| Tiêu chí | Cách A: Gõ `/teamwork` | Cách B: `git worktree` (`.worktrees/`) |
| :--- | :--- | :--- |
| **Số cửa sổ Antigravity cần mở** | **1 cửa sổ duy nhất** tại `<frontend-repo>/` | **2 cửa sổ** (`<frontend-repo>/.worktrees/orders` và `.../receipts`) |
| **Luồng PR vào `develop`** | Gộp các màn hình về **1 nhánh chung `feat/...`** → tạo **1 PR** | Mỗi màn hình ở **1 nhánh riêng (`feat/orders`, `feat/receipts`)** → tạo **2 PR riêng** |
| **Ai tạo bản sao thư mục?** | **Antigravity tự tạo ngầm** cho từng AI worker | **Bạn tự tạo** trong `.worktrees/` bằng `git worktree add` |
| **Xem giao diện trình duyệt** | Đợi điều phối gộp xong rồi chạy `pnpm dev` | Vừa làm vừa mở sẵn 2 port (`5173` và `5174`) xem trực tiếp từng màn |
| **Nên dùng khi nào?** | Nối API (`/connect-api`), dựng CRUD theo spec (`/build-feature`), viết test | Dựng UI từ Figma (`/figma-screen`), chỉnh giao diện (`/figma-polish`) cần nhìn mắt nhiều |

---

## 2. Bước 0: Chuẩn bị nền trên `develop` (Làm 1 lần duy nhất)

Tại thư mục gốc dự án `<frontend-repo>/` đang đứng ở nhánh **`develop`**:

1. Đảm bảo đã có khung codebase Vite dùng chung (`package.json`, `vite.config.*`, `tsconfig.json`, `src/lib/` HTTP client, `src/components/ui/` cơ bản, layout cha `_authenticated.tsx`).
2. Đã điền **Section 0 (`Repo Config`)** trong [`.agents/rules/frontend.md`](../.agents/rules/frontend.md) và chốt **`Chế độ Contract`** trong [`api-contract-standards.md`](./api-contract-standards.md) trên `develop` trước khi chia nhánh song song (tránh 2 worker cùng sửa file này gây conflict).
3. Chặn `.worktrees/` và `.handoff/` khỏi Git và bộ lint/format, rồi commit lên `develop`:
   - Thêm `.worktrees/` và `.handoff/` vào **`.gitignore`**.
   - Loại trừ `.worktrees/` và `.handoff/` (cùng `src/routeTree.gen.ts`, file codegen và `"**/*.md"` ở `.oxfmtrc.json`) trong `ignorePatterns` của **`.oxlintrc.json`** / **`.oxfmtrc.json`**, `exclude` của **`tsconfig`**, và `test.exclude` của **`Vitest`** (mặc định Vitest không bỏ qua `.worktrees/`).
   - Đẩy `develop` lên remote:
     ```bash
     git add .gitignore .oxlintrc.json .oxfmtrc.json tsconfig.json .agents/ docs/   # kèm vite.config.* / vitest.config.* nếu có sửa test.exclude
     git commit -m "chore: configure .worktrees/.handoff ignores and .agents workflow"
     git push origin develop
     ```

> [!IMPORTANT]
> **Quy tắc vàng để không conflict khi chạy song song:**
> - Trước khi tách luồng song song, làm xong sẵn **Sidebar menu** (trong `_authenticated.tsx` / `_app.tsx`) và các **primitive dùng chung** (`Button`, `DataTable`, `FormField`) trên `develop`.
> - Trong lúc chạy song song:
>   - Luồng 1 **chỉ sửa** `src/features/orders/` và `src/routes/_authenticated/orders.tsx`.
>   - Luồng 2 **chỉ sửa** `src/features/receipts/` và `src/routes/_authenticated/receipts.tsx`.

---

## 3. Cách B: Làm song song với `.worktrees/` + PR riêng vào `develop`

### Bước 1: Tạo 2 worktree gọn bên trong `<frontend-repo>/.worktrees/`
Đứng ở `<frontend-repo>/` (đang ở nhánh `develop`, đã `git pull origin develop` mới nhất) và chạy:

```bash
git check-ignore -q .worktrees/ && git check-ignore -q .handoff/ && echo "IGNORED_OK"
git worktree add .worktrees/orders -b feat/orders develop
git worktree add .worktrees/receipts -b feat/receipts develop
```

Cấu trúc thư mục trên máy bạn lúc này:

```text
<frontend-repo>/                   <-- Repo chính, LUÔN giữ sạch ở nhánh develop
├── .git/
├── .gitignore                     <-- Có dòng: .worktrees/ và .handoff/
├── .agents/
├── src/                           <-- Code hiện tại của develop
└── .worktrees/                    <-- Thư mục tạm trên máy bạn (Git bỏ qua, xóa sau PR)
    ├── orders/                    <-- Nhánh feat/orders (Cửa sổ 1 mở folder này)
    │   ├── package.json
    │   ├── .agents/
    │   └── src/features/orders/...
    └── receipts/                  <-- Nhánh feat/receipts (Cửa sổ 2 mở folder này)
        ├── package.json
        ├── .agents/
        └── src/features/receipts/...
```

> [!NOTE]
> **Giải đáp thắc mắc thường gặp:**
> - **Vì sao `<frontend-repo>/` vẫn giữ ở `develop`?** Vì Git không cho phép 2 thư mục cùng mở chung 1 nhánh. Để `<frontend-repo>/` đứng yên ở `develop`, bạn luôn có bản `develop` sạch để `git pull`.
> - **Khi tạo PR, code có dính chữ `.worktrees/` không?** **KHÔNG.** Bên trong `.worktrees/orders/` chính là gốc làm việc của nhánh `feat/orders`. Khi bạn `git push` từ `.worktrees/orders/`, PR trên GitHub/GitLab chỉ hiện đường dẫn sạch `src/features/orders/...` và `src/routes/_authenticated/orders.tsx`.

### Bước 2: Cài dependencies & chạy dev server riêng port
Mở terminal vào từng thư mục worktree để cài `node_modules` (với `pnpm` rất nhanh vì link từ store chung):

```bash
cd .worktrees/orders && pnpm install
cd ../receipts && pnpm install
```

Chạy dev server ở 2 port khác nhau để xem trực tiếp cùng lúc:
- Cửa sổ 1 (`orders`): `pnpm dev --port 5173` → mở `http://localhost:5173/orders`
- Cửa sổ 2 (`receipts`): `pnpm dev --port 5174` → mở `http://localhost:5174/receipts`

### Bước 3: Mở 2 cửa sổ Antigravity làm việc độc lập
- **Cửa sổ 1:** Open Folder trỏ thẳng vào **`<frontend-repo>/.worktrees/orders`** (vì sandbox chỉ sửa file trong workspace đang mở). Chạy `/figma-screen` → `/figma-polish` → `/connect-api` cho `orders`.
- **Cửa sổ 2:** Open Folder trỏ thẳng vào **`<frontend-repo>/.worktrees/receipts`**. Chạy `/figma-screen` (hoặc `/build-feature`) cho `receipts`.
- *(Mỗi worktree giữ file `.handoff/<feature>.md` riêng của mình, nên nếu hết token giữa chừng và đổi tài khoản, chỉ cần mở lại đúng worktree đó rồi bảo AI đọc `.handoff/<feature>.md` + `git status` để làm tiếp.)*

### Bước 4: Audit, Push nhánh & Tạo PR vào `develop`
1. **Tại Cửa sổ 1 (`<frontend-repo>/.worktrees/orders`):**
   - Mở 1 chat mới chạy [`/fe-review`](../.agents/skills/fe-review/SKILL.md) (ghi rõ `So với nhánh develop`). Nếu có Blocker thì chạy `/fe-review fix`.
   - Commit và push nhánh `feat/orders` từ bên trong `.worktrees/orders/`:
     ```bash
     git add .
     git commit -m "feat(orders): implement orders screen"
     git push -u origin feat/orders
     ```
   - Lên GitHub/GitLab mở **PR `feat/orders` → `develop`**.
2. **Tại Cửa sổ 2 (`<frontend-repo>/.worktrees/receipts`):** Làm tương tự để mở **PR `feat/receipts` → `develop`**.

### Bước 5: Sau khi PR được Merge vào `develop` → Kéo code về `<frontend-repo>/` & Dọn dẹp
```text
.worktrees/orders   (feat/orders)   ── git push ──▶ origin/feat/orders   ── PR ──┐
                                                                                  ▼
.worktrees/receipts (feat/receipts) ── git push ──▶ origin/feat/receipts ── PR ──▶ origin/develop
                                                                                        │
<frontend-repo>/    (develop)      ◀────────────────── git pull ────────────────────────┘
```

1. **Khi PR 1 (`feat/orders`) đã merge vào `develop`:**
   Quay về thư mục gốc `<frontend-repo>/` (đang ở `develop`):
   ```bash
   git pull origin develop                 # Toàn bộ code orders chảy về <frontend-repo>/src/
   git worktree remove .worktrees/orders   # Nếu còn file nháp untracked chưa ignore, xóa file nháp hoặc thêm --force
   git branch -d feat/orders
   ```
2. **Cập nhật `develop` mới vào `receipts` (nếu `feat/receipts` vẫn đang làm hoặc bị conflict PR):**
   Đứng trong `<frontend-repo>/.worktrees/receipts/`:
   ```bash
   git merge develop
   ```
   - **Nếu Git báo conflict ở `src/routeTree.gen.ts`** (do cả 2 nhánh đều thêm route mới): **tuyệt đối không sửa tay file này**, chạy các lệnh sau để tái tạo trực tiếp qua Vite (tránh gọi `pnpm build` trước khi tái tạo vì `tsc` sẽ fail trước khi Vite kịp sinh lại file):
     ```bash
     git checkout --ours src/routeTree.gen.ts
     pnpm exec vite build        # Hoặc script route-gen của repo (tái tạo routeTree.gen.ts trước tsc)
     pnpm check                  # Chạy Verify Command ở Section 0
     git add src/routeTree.gen.ts
     git commit -m "chore: merge develop and regenerate routeTree"
     ```
   - Sau đó `git push` lại lên nhánh `feat/receipts` rồi merge PR 2 vào `develop`.
3. **Khi PR 2 merge xong:**
   ```bash
   cd <đường-dẫn>/<frontend-repo>
   git pull origin develop
   git worktree remove .worktrees/receipts   # Thêm --force nếu còn file nháp untracked bên trong
   git branch -d feat/receipts
   git worktree prune
   ```

---

## 4. Cách A: Làm song song với `/teamwork` (Gom chung 1 PR vào `develop`)

Phù hợp khi bạn muốn **nối API hàng loạt** hoặc **build nhiều màn CRUD rõ spec** trong 1 cửa sổ duy nhất và đẩy chung 1 PR vào `develop`.

### Bước 1: Tạo 1 nhánh `feat/*` từ `develop` tại `<frontend-repo>/`
Vì `/teamwork` gộp code của các worker về thẳng nhánh đang mở, **hãy tách nhánh trước để không gộp thẳng vào `develop` khi chưa qua PR**:

```bash
git checkout develop
git pull origin develop
git checkout -b feat/orders-and-receipts
```

### Bước 2: Gõ `/teamwork` kèm ranh giới file rõ ràng
Antigravity sẽ tự tạo bản sao cô lập ngầm cho từng worker (bạn không cần tạo `.worktrees/`):

```text
/teamwork
Triển khai song song 2 tính năng độc lập trên workspace tách biệt cho từng worker, tuân thủ .agents/rules/frontend.md:

- Worker 1 (orders): Chạy /connect-api cho src/features/orders/ và src/routes/_authenticated/orders.tsx (xóa mock.ts).
  API: [dán endpoints + JSON mẫu + format lỗi 422 của orders]

- Worker 2 (receipts): Chạy /build-feature cho src/features/receipts/ và src/routes/_authenticated/receipts.tsx.
  Spec & API: [dán nghiệp vụ + endpoints + JSON mẫu + format lỗi 422 của receipts]

Ràng buộc bắt buộc:
- Mỗi worker chỉ sửa trong src/features/<feature>/ và route riêng của mình.
- Không sửa chung `_authenticated.tsx`, `src/components/ui/*`, CSS global tokens, `docs/api-contract-standards.md` hoặc `package.json`.
- Khi hợp nhất về nhánh hiện tại (nếu conflict `src/routeTree.gen.ts` thì `git checkout --ours src/routeTree.gen.ts` trước), chạy lại `route-gen` / `vite build` để tái tạo `src/routeTree.gen.ts` rồi chạy `Verify Command` ở Section 0.
```

### Bước 3: Hậu kiểm & Mở PR vào `develop`
1. Khi điều phối viên gộp code xong về nhánh `feat/orders-and-receipts`, mở **1 chat mới** tại `<frontend-repo>/` chạy [`/fe-review So với nhánh develop`](../.agents/skills/fe-review/SKILL.md).
2. Push nhánh `feat/orders-and-receipts` lên remote và tạo **1 PR → `develop`**.

---

## 5. Chia 1 chức năng lớn thành nhiều PR nhỏ theo màn con

Khi một chức năng quá lớn (VD: `orders` gồm Danh sách, Chi tiết, Form Tạo/Sửa), bạn có thể tách thành **3–4 PR nhỏ** vào `develop` để reviewer duyệt nhẹ nhàng:

### 5.1. Tổ chức thư mục con để không conflict file chung
Chỉ giữ 2 file nền dùng chung rất mỏng ở `src/features/orders/`, còn code từng màn tách vào thư mục con riêng (`list/`, `detail/`, `form/`):

```text
src/
├── routes/_authenticated/orders/
│   ├── index.tsx               # PR 1: Route Danh sách
│   ├── $orderId.tsx            # PR 2: Route Chi tiết
│   ├── new.tsx                 # PR 3: Route Tạo mới
│   └── $orderId.edit.tsx       # PR 3: Route Chỉnh sửa
└── features/orders/
    ├── types.ts                # Kiểu dữ liệu dùng chung (Order, OrderStatus...)
    ├── keys.ts                 # queryKey factory chung (ordersKeys)
    ├── list/                   # PR 1 chỉ sửa trong đây
    ├── detail/                 # PR 2 chỉ sửa trong đây
    └── form/                   # PR 3 chỉ sửa trong đây (đặt OrderFormValues ở đây)
```

### 5.2. Thứ tự tách PR & Quy tắc `<Link>` an toàn
1. **PR 1 (`feat/orders-list` → `develop`):** Dựng `types.ts`, `keys.ts`, màn `list/`, route `orders/index.tsx` và gắn menu Sidebar. *(Chưa gắn `<Link to="/orders/$orderId">` hay `/orders/new` vì route đích chưa tồn tại — tránh lỗi `tsc` ở PR 1.)* Merge vào `develop`.
2. **Làm tuần tự hoặc song song PR 2 (`detail/`) & PR 3 (`form/`) từ `develop` mới:**
   - Nếu chạy **tuần tự**: PR 2 gắn luôn nút sang Chi tiết, PR 3 gắn luôn nút sang Form.
   - Nếu chạy **song song 2 worktree** (`.worktrees/orders-detail` và `.worktrees/orders-form`): mỗi bên chỉ làm trong thư mục con của mình, test qua URL trực tiếp (`/orders/123`, `/orders/new`), merge lần lượt về `develop` (nếu conflict `src/routeTree.gen.ts` thì `pnpm exec vite build` hoặc script `route-gen` tái tạo lại), rồi mở **PR 4 nhỏ (~15 dòng)** gắn các nút `<Link>` nối chéo giữa 3 màn (hoặc nhúng `OrderFormModal` vào `OrdersListPage`).

### 5.3. Mẫu Prompt giới hạn phạm vi PR con
```text
/build-feature
Tính năng `orders` được chia thành nhiều PR nhỏ theo màn con.
Phạm vi PR này CHỈ làm màn Chi tiết:
- Chỉ tạo/sửa file trong `src/features/orders/detail/` và route `src/routes/_authenticated/orders/$orderId.tsx`.
- Dùng lại `types.ts` và `ordersKeys` từ `src/features/orders/`; KHÔNG sửa `src/features/orders/list/` hay tạo màn form.
```

---

## 6. Xử lý nhanh các tình huống thường gặp

| Tình huống | Cách xử lý |
| :--- | :--- |
| Cần dùng chung 1 component mới phát sinh giữa chừng ở cả 2 nhánh | Dừng nhẹ 1 bước: làm primitive đó trên 1 nhánh tạm bằng [`/extract-component`](../.agents/skills/extract-component/SKILL.md) → merge PR vào `develop` → các worktree chạy `git merge develop` để kéo về |
| AI trong `.worktrees/orders` báo lỗi không ghi được file | Cửa sổ Antigravity đang mở tại `<frontend-repo>/` thay vì mở trực tiếp thư mục `<frontend-repo>/.worktrees/orders/` |
| `oxlint` / `oxfmt` / `vitest` ở `<frontend-repo>/` quét nhầm code trong `.worktrees/` hoặc `.handoff/` | Đảm bảo `.worktrees/` và `.handoff/` có mặt trong `.gitignore`, `.oxlintrc.json`, `.oxfmtrc.json`, `tsconfig` (`exclude`) và `Vitest` (`test.exclude`) |
| Mở `localhost:5173` thấy UI của worktree kia | Truyền `--port 5174`, `5175` khi chạy `pnpm dev` ở các cửa sổ tiếp theo |
| Conflict `src/routeTree.gen.ts` khi kéo `develop` hoặc merge | Chạy `git checkout --ours src/routeTree.gen.ts && pnpm exec vite build` (hoặc script `route-gen`) để tái tạo tự động trước `tsc`/`pnpm check` |
