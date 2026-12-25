# Session 03 - Build dApp (MeshJS)

- **Student:** Đỗ Duy Hiếu
- **GitHub:** [@dhyeu04](https://github.com/dhyeu04)
- **Submitted:** 2026-12-25
- **Commit:** https://github.com/dhyeu04/Bootcamp_Phase2/commit/f3f190a6366beed1c5ec79a1f1ffb726aa82c61e

---

## 1. Summary

Buổi 03 đưa lý thuyết UTxO và ví CIP-30 từ hai buổi trước vào thực hành xây dựng một ứng dụng **dApp Cardano** hoàn chỉnh bằng **Next.js 16 (App Router)** và **MeshJS (`@meshsdk/core@1.9.1`)**. Nội dung chính xoay quanh luồng chuyển **3 tADA** trên mạng thử nghiệm **Preprod** từ đầu đến cuối: cách giao dịch chọn đầu vào UTxO và tính tiền thừa, cách trình duyệt kết nối ví **Eternl** theo chuẩn **CIP-30**, cách server route (`/api/pay`) dựng giao dịch chưa ký bằng `MeshTxBuilder`, cách ví ký và phát tán giao dịch, cũng như cách đối chiếu kết quả trên **Cardanoscan Preprod**.

---

## 2. Topic Notes

### 2.1. Luồng một giao dịch chuyển tADA theo mô hình UTxO

- Trên Cardano, số dư ví là tổng giá trị các **UTxO** (Unspent Transaction Output) mà ví có thể chi tiêu.
- Đơn vị nhỏ nhất là **lovelace** (`1 tADA = 1.000.000 lovelace`).
- Ví dụ: An có 1 UTxO trị giá `10 tADA` (`10.000.000 lovelace`), gửi `3 tADA` (`3.000.000 lovelace`) cho Bình với phí ước tính `169.813 lovelace`:
  ```text
  Tiền thừa = 10.000.000 - 3.000.000 - 169.813 = 6.830.187 lovelace
  ```
- Mỗi đầu ra được tham chiếu bằng cặp `TxHash#Index` (chỉ số bắt đầu từ `0`). Vì thứ tự output có thể thay đổi, cần đối chiếu cả **địa chỉ nhận** lẫn **số tiền** trước khi ghi nhận chỉ số output của người nhận.

### 2.2. Khởi tạo dự án Next.js & Cố định phiên bản MeshJS

- Môi trường khuyến nghị: **Node.js 24** và pin phiên bản `@meshsdk/core` là `1.9.1` (do hệ sinh thái MeshJS cần theo dõi tình trạng tương thích sau đợt nâng cấp **Dijkstra**).
- Các lệnh chạy dự án mẫu `pay-demo`:
  ```bash
  npm ci
  npm run check   # Kiểm tra kiểu TypeScript
  npm run demo    # Mô phỏng 2 ví tạm & 1 UTxO giả định ngay trên máy (không gửi lên chuỗi)
  npm run dev     # Chạy dApp tại http://127.0.0.1:3000
  ```
- Tự khởi tạo dự án mới bằng Next.js 16 (App Router):
  ```bash
  npx create-next-app@16 pay-demo --ts --app --use-npm --webpack
  cd pay-demo
  npm install --save-exact @meshsdk/core@1.9.1
  ```

### 2.3. Tách biệt Frontend (Ví CIP-30) và Backend (`MeshTxBuilder`)

- **Phía trình duyệt (`app/page.tsx` — `"use client"`):**
  - Xin quyền kết nối ví Eternl theo chuẩn **CIP-30** (`BrowserWallet.enable("eternl")`).
  - Đọc `getNetworkId()` (cả **Preview** và **Preprod** đều trả về `0`, vì vậy phải kiểm tra trực tiếp tên mạng `Preprod` trong ví).
  - Lấy `getChangeAddress()` và `getUtxos()` rồi gửi kèm địa chỉ người nhận lên `/api/pay`. **Khóa ký luôn nằm trong ví của người dùng.**
  ```ts
  const { BrowserWallet } = await import("@meshsdk/core")
  const wallet = await BrowserWallet.enable("eternl")
  const network = await wallet.getNetworkId()
  const from = await wallet.getChangeAddress()
  const utxos = await wallet.getUtxos()
  ```
- **Phía máy chủ (`app/api/pay/route.ts`):**
  - Kiểm tra dữ liệu đầu vào rồi dùng `MeshTxBuilder` dựng giao dịch chưa ký (không cần tài khoản provider API riêng nếu chỉ chuyển tADA vì ví đã cấp đủ UTxO):
  ```ts
  const txb = new MeshTxBuilder({})
  const unsigned = await txb
    .setNetwork("preprod")
    .txOut(to, [{ unit: "lovelace", quantity: "3000000" }])
    .changeAddress(from)
    .selectUtxosFrom(utxos)
    .complete()
  ```
  - Lưu ý: `quantity` là chuỗi tính bằng **lovelace** (`"3000000"` = `3 tADA`; nếu truyền `"3"` sẽ chỉ là 3 lovelace).
- **Ký và gửi giao dịch (tại trình duyệt):**
  ```ts
  const signed = await wallet.signTx(unsigned)
  const hash = await wallet.submitTx(signed)
  ```
  - Kết nối (`enable`), ký (`signTx`) và gửi (`submitTx`) là **3 bước độc lập**. Chỉ khi giao dịch được đóng gói vào block trên `preprod.cardanoscan.io` mới được xem là hoàn tất.

---

## 3. Work Completed

```text
1. Nghiên cứu tài liệu Session 03 (dApp-MeshJS.docx — Xây dựng dApp với Next.js và MeshJS).
2. Phân tích cơ chế chọn UTxO đầu vào, tính tiền thừa (change) và tham chiếu output TxHash#Index.
3. Nắm quy trình dựng giao dịch Next.js 16 + @meshsdk/core@1.9.1 (BrowserWallet CIP-30 + MeshTxBuilder).
4. Kiểm tra các lưu ý vận hành trên Preprod (phân biệt Preview/Preprod dù networkId cùng bằng 0, kiểm tra tương thích Dijkstra).
5. Hoàn thiện ghi chú, devlog 3-1 và trả lời đầy đủ 6 câu hỏi ôn tập Session 03.
```

### Bằng chứng thực hành (Mô phỏng & Preprod Explorer)

| Tác vụ | Kết quả / Link | Ghi chú |
| --- | --- | --- |
| Mô phỏng `npm run demo` (10 tADA -> 3 tADA) | Input `10.000.000` lovelace; Output `3.000.000`; Phí `169.813`; Change `6.830.187` | Mô phỏng off-chain bằng 2 ví tạm |
| Gửi 3 tADA qua dApp trên Preprod | `<cập nhật TxHash & output index từ preprod.cardanoscan.io sau khi chạy ví thật>` | Kiểm tra địa chỉ nhận & 3.000.000 lovelace |

---

## 4. Devlog (3 điều học được & 1 điều thắc mắc)

### 3 điều học được

1. **Nguyên tắc bảo mật khi tách rời dựng giao dịch và ký giao dịch:** Backend (`/api/pay`) chỉ cần địa chỉ tiền thừa và danh sách UTxO để dựng giao dịch chưa ký bằng `MeshTxBuilder`, còn private key không bao giờ rời khỏi ví Eternl.
2. **Kết nối, ký và gửi là 3 bước riêng biệt:** Việc kết nối ví thành công không đồng nghĩa tiền đã rời ví; ngoài ra cần kiểm tra lịch sử ví / Cardanoscan trước khi bấm gửi lại nếu mạng chập chờn để tránh gửi trùng hai lần.
3. **Cẩn trọng với `networkId === 0` và đơn vị `lovelace`:** Cả Preview và Preprod đều có mã mạng `0` và tiền tố `addr_test1`, nên phải xác minh đúng tên mạng trong ví. Trong `MeshTxBuilder`, `quantity` luôn phải truyền chuỗi theo đơn vị lovelace.

### 1 điều còn thắc mắc

- Khi ứng dụng mở rộng sang tương tác **smart contract** (ví dụ đọc `Datum` từ script ở Buổi 04–06) hoặc cần đánh giá phí động khi mạng nâng cấp lên **Dijkstra**, mình cần cấu hình thêm provider (Blockfrost/Koios) và evaluator nào trong `MeshTxBuilder` để không phải phụ thuộc vào tham số mặc định của `@meshsdk/core@1.9.1`?

---

## 5. Trả lời câu hỏi ôn tập

1. **An đồng ý kết nối ví rồi đóng cửa sổ ký. Bình đã nhận tiền chưa?**
   - **Chưa.** Việc đồng ý kết nối (`enable`) mới chỉ cho phép dApp đọc thông tin công khai (networkId, địa chỉ, UTxO). Giao dịch chưa được An ký (`signTx`) và gửi lên mạng (`submitTx`).

2. **Vì sao địa chỉ bắt đầu bằng `addr_test1` và mã mạng bằng `0` vẫn chưa đủ để xác nhận Preprod?**
   - Vì cả **Preview** và **Preprod** đều là mạng thử nghiệm nên dùng chung tiền tố `addr_test1` và mã `networkId = 0`. Phải kiểm tra trực tiếp tên mạng đang chọn trong ví Eternl và đối chiếu đúng trình khám phá (`preprod.cardanoscan.io`).

3. **Ví An chỉ có hai UTxO trị giá 3 và 4 tADA. Nếu chuyển 5 tADA với phí giả định 0,18 tADA, An dùng những đầu vào nào và nhận lại bao nhiêu?**
   - Phải gom **cả hai UTxO** (`3 + 4 = 7 tADA`) vì không có UTxO lẻ nào đủ `5 tADA`.
   - Số tiền thừa nhận lại: `7 − 5 − 0,18 = 1,82 tADA` (`1.820.000 lovelace`).

4. **Hai đầu ra cùng có giá trị 3 tADA. Bình cần xem thêm gì để xác định khoản của mình?**
   - Cần đối chiếu **địa chỉ nhận** của từng đầu ra, sau đó mới ghi nhận cặp **mã giao dịch (TxHash) và chỉ số đầu ra (output index)** tương ứng với địa chỉ ví của mình.

5. **Ứng dụng đã trả về mã giao dịch nhưng trình khám phá chưa thấy giao dịch trong khối. Có nên bấm nút gửi lần nữa ngay không?**
   - **Không.** Có thể giao dịch đang chờ được đóng gói vào block hoặc trình khám phá chưa đồng bộ kịp. Bấm gửi lại ngay có nguy cơ làm Bình nhận tiền hai lần; cần kiểm tra lại lịch sử ví và tra cứu TxHash trước.

6. **Có thể dùng kết quả của `npm run demo` làm bằng chứng Bình đã nhận tiền trên Preprod không?**
   - **Không.** `npm run demo` chỉ tạo ví tạm và UTxO giả định ngay trên máy cục bộ, không phát tán giao dịch lên blockchain. Bằng chứng hợp lệ phải là giao dịch đã nằm trong block trên **Preprod** (`preprod.cardanoscan.io`).

---

## 6. Blockers & Takeaway

- **Blockers:** Cần bổ sung link Transaction Hash và output index thực tế trên `preprod.cardanoscan.io` sau khi thực hành gửi 3 tADA trực tiếp từ ví Eternl trên Preprod; đồng thời theo dõi ghi chú tương thích Dijkstra của `@meshsdk/core`.
- **Takeaway:** Hoàn thành Buổi 03 giúp nắm chắc cách tầng off-chain (Next.js + MeshJS + CIP-30) lắp ráp và gửi giao dịch UTxO, sẵn sàng bước sang Buổi 04 học ngôn ngữ **Aiken** để viết logic kiểm tra on-chain (validator).
