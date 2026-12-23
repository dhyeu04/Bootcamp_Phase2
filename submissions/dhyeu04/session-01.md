# Session 01 - Deep Diving in Cardano

- **Student:** Đỗ Duy Hiếu
- **GitHub:** [@dhyeu04](https://github.com/dhyeu04)
- **Submitted:** 2026-12-23
- **Commit:** https://github.com/dhyeu04/Bootcamp_Phase2/commit/53edda2bf8b8688b376a707bcee11855ef4350ba

---

## 1. Summary

Buổi mở đầu Phase 2 tập trung mổ xẻ nền tảng kỹ thuật đứng sau **Cardano** — một blockchain Layer-1 thế hệ thứ ba đi theo hướng **nghiên cứu hàn lâm trước, triển khai mã nguồn sau** (peer-reviewed research & formal methods), chính thức chạy mainnet từ tháng 09/2017. Thay vì tiếp cận theo mô hình tài khoản (Account-based) như Ethereum, Cardano mở rộng mô hình UTXO của Bitcoin thành **EUTXO** kết hợp cùng cơ chế đồng thuận Proof of Stake **Ouroboros Praos** (liquid staking, không slashing), bộ công cụ nâng cấp không gián đoạn **Hard Fork Combinator (HFC)** và hệ sinh thái lập trình dApp gồm **Next.js + MeshJS + Aiken**. Buổi học cũng cập nhật bối cảnh giao thức mới nhất với **PV11 (van Rossem)** và định hướng mở rộng **PV12 (Dijkstra — Leios & Peras)**.

---

## 2. Topic Notes

### 2.1. Hệ sinh thái tổ chức, 5 kỷ nguyên & Kiến trúc Node

- **Các tổ chức cốt lõi trong hệ sinh thái:**
  - **Input Output (IO):** Đơn vị nghiên cứu và kỹ thuật xây dựng giao thức lõi.
  - **Cardano Foundation:** Tổ chức phi lợi nhuận tại Thụy Sĩ thúc đẩy chuẩn hóa, cộng đồng và ứng dụng thực tế.
  - **EMURGO:** Nhánh thương mại hóa, ươm tạo và hỗ trợ doanh nghiệp xây dựng trên Cardano.
  - **Intersect & PRAGMA:** Các tổ chức thành viên và mã nguồn mở giúp điều phối quản trị cộng đồng và phát triển công cụ lõi.
- **5 giai đoạn phát triển (triển khai song song, không tách rời cứng nhắc):**
  1. **Byron:** Khởi tạo mạng lưới và đồng ADA.
  2. **Shelley:** Chuyển giao sản xuất block về tay cộng đồng Stake Pool Operators (SPOs).
  3. **Goguen:** Đưa Native Token và Smart Contract (Plutus) lên chuỗi.
  4. **Basho:** Tối ưu khả năng mở rộng, thông lượng và khả năng tương tác.
  5. **Voltaire:** Hoàn thiện quản trị phi tập trung on-chain theo CIP-1694 và kho bạc cộng đồng.
- **Cấu trúc 4 tầng của Cardano Node:**
  ```text
  [ Network (P2P) ] -> [ Consensus (Ouroboros) ] -> [ Ledger (EUTXO / Staking / Gov) ] -> [ Plutus / UPLC ]
  ```
- **Hard Fork Combinator (HFC):** Cơ chế cho phép node hiểu đồng thời cả quy tắc cũ và quy tắc mới, chuyển đổi mượt mà sang Protocol Version kế tiếp tại ranh giới epoch mà không cần dừng chuỗi hay khởi chạy lại mạng.

### 2.2. Đồng thuận Ouroboros Praos & Cơ chế Staking

- **Khung thời gian của mạng:**
  - `1 slot = 1 giây`
  - `1 epoch = 432.000 slots = 5 ngày`
  - Hệ số active slot `f = 5%` -> trung bình cứ ~20 giây có 1 block mới được tạo.
- **Cơ chế bảo mật bầu chọn block:**
  - **VRF (Verifiable Random Function):** Mỗi pool tự tính xem mình có trúng quyền tạo block ở slot đó hay không một cách bí mật; người khác chỉ xác minh được sau khi block đã phát tán. Điều này triệt tiêu nguy cơ tấn công DDoS có chủ đích vào slot leader trước giờ tạo block.
  - **KES (Key Evolving Signature):** Khóa ký block tự tiến hóa theo chu kỳ và xóa khóa cũ, bảo vệ lịch sử chuỗi khỏi nguy cơ bị viết lại ngay cả khi khóa hiện tại bị lộ.
- **Đặc điểm Liquid Staking:**
  - ADA không bị khóa và không bao giờ rời khỏi ví người dùng khi delegate.
  - Không có cơ chế **slashing** (không bị phạt mất gốc khi pool ngừng hoạt động).
  - Chu kỳ nhận thưởng: đợt thưởng đầu tiên về sau khoảng 15–20 ngày (epoch `N+3`/`N+4`), sau đó trả đều đặn mỗi 5 ngày theo từng epoch.

### 2.3. Mô hình EUTXO so với Account Model & Kiến trúc dApp

| Tiêu chí | Account Model (Ethereum) | EUTXO Model (Cardano) |
| --- | --- | --- |
| Cách lưu trạng thái | Bảng trạng thái toàn cục (global mutable state) | Tập hợp các UTXO rời rạc (`Address + Value + Datum`) |
| Kiểm tra hợp đồng | Chạy tuần tự trên EVM, phụ thuộc trạng thái toàn cục lúc khớp lệnh | Validator thuần nhận `(Datum, Redeemer, ScriptContext)` trả về `True/False` |
| Tính dự đoán phí | Phí gas biến động, có thể thất bại on-chain nhưng vẫn mất gas | Xác thực cục bộ trước khi gửi, phí xác định trước (deterministic) |
| Đánh đổi thiết kế | Dễ chia sẻ state dùng chung | Cần thiết kế tránh tranh chấp đồng thời vào cùng một UTXO (contention) |

- **Luồng kiến trúc dApp chuẩn trong Bootcamp:**
  ```text
  Frontend (Next.js)
      -> Off-chain Builder (MeshJS)
          -> Blockchain Provider (Blockfrost / Koios)
              -> Browser Wallet CIP-30 (Lace / Eternl)
                  -> On-chain Validator (Aiken -> UPLC)
  ```

### 2.4. Lộ trình giao thức 2026–2027

- **PV11 — van Rossem (kích hoạt 18/07/2026):** Cột mốc lịch sử khi lần đầu tiên một đợt nâng cấp hard fork trên mainnet được đề xuất, bỏ phiếu và thông qua hoàn toàn bằng hệ thống quản trị on-chain (CIP-1694), đi kèm các hàm built-in mới giúp tối ưu hiệu năng Plutus.
- **PV12 — Dijkstra (2026–2027):** Hướng đến bước nhảy vọt về hiệu năng với **Linear Leios (CIP-164)** nhằm tăng mạnh thông lượng xử lý giao dịch và **Peras (CIP-140)** nhằm rút ngắn thời gian đạt tính cuối cùng (faster finality).

---

## 3. Work Completed

```text
1. Nghiên cứu toàn bộ tài liệu Session 01 (Deep Diving in Cardano).
2. Phân tích so sánh cơ chế hoạt động giữa mô hình Account (EVM) và EUTXO (Cardano).
3. Hệ thống hóa luồng kiến trúc 5 thành phần của dApp Cardano (Next.js, MeshJS, Provider, CIP-30, Aiken).
4. Hoàn thiện ghi chú, devlog 3-1 và trả lời đầy đủ bộ câu hỏi ôn tập Session 01.
5. Chuẩn bị môi trường trình duyệt để cài đặt ví Preprod (Lace/Eternl) cho Session 02.
```

---

## 4. Devlog (3 điều học được & 1 điều thắc mắc)

### 3 điều học được

1. **Tính xác định (Determinism) của EUTXO giải quyết bài toán "mất phí oan":** Do validator trên Cardano chỉ đọc các input UTXO và `ScriptContext` cố định thay vì trạng thái toàn cục thay đổi liên tục, giao dịch có thể được đánh giá chính xác ở phía off-chain trước khi ký gửi, giúp biết trước chi phí và kết quả thực thi.
2. **Bảo mật chủ động nhờ kết hợp VRF + KES và Liquid Staking:** Việc giấu danh tính slot leader cho đến lúc phát block (VRF) kết hợp khóa xoay vòng (KES) vừa chống DDoS vừa bảo vệ lịch sử chuỗi, trong khi người dùng thông thường tham gia bảo mật mạng lưới mà không lo bị khóa thanh khoản hay mất gốc do slashing.
3. **Hard Fork Combinator & quản trị on-chain thực sự vận hành ở PV11:** Nâng cấp giao thức trên Cardano không còn chỉ là quyết định kỹ thuật từ đội ngũ sáng lập mà đã trở thành quy trình tự trị trên chuỗi (van Rossem), mở đường cho các nâng cấp lớn hơn như Leios và Peras ở PV12.

### 1 điều còn thắc mắc

- Khi triển khai **Linear Leios (CIP-164)** ở PV12 để tăng thông lượng block, liệu mô hình lập trình validator trên **Aiken** hay cách xây dựng giao dịch bằng **MeshJS** ở tầng ứng dụng có cần thay đổi để thích nghi với cơ chế xử lý song song mới không, hay toàn bộ sự thay đổi sẽ được ẩn ở tầng Consensus/Ledger?

---

## 5. Trả lời câu hỏi ôn tập

1. **Một epoch Cardano dài bao nhiêu slot và bao nhiêu ngày?**
   - Một epoch gồm **432.000 slots**, tương ứng chính xác **5 ngày** (vì mỗi slot kéo dài 1 giây).

2. **Vì sao Cardano dùng VRF để chọn slot leader thay vì công bố danh sách trước?**
   - Nếu danh sách slot leader bị công bố trước, kẻ xấu có thể dễ dàng tấn công DDoS vào đúng node sắp đến lượt tạo block để làm tê liệt mạng. VRF giúp quá trình bầu chọn diễn ra bí mật tại từng pool và chỉ được công khai kèm bằng chứng toán học ngay tại thời điểm block được phát ra.

3. **Bạn delegate 1.000 ADA cho một pool và pool đó offline cả epoch. Bạn có mất ADA không?**
   - **Không.** Cardano áp dụng liquid staking và không có cơ chế slashing. Toàn bộ 1.000 ADA vẫn nằm an toàn trong ví của bạn; hệ quả duy nhất là bạn không nhận được phần thưởng staking cho epoch mà pool đó không tạo được block.

4. **Datum, Redeemer và ScriptContext khác nhau thế nào? Cho một ví dụ.**
   - **Datum:** Trạng thái dữ liệu được đính kèm vào UTXO khi khóa tài sản vào địa chỉ smart contract.
   - **Redeemer:** Dữ liệu đầu vào / hành động mà người muốn mở khóa UTXO truyền vào lúc tạo giao dịch chi tiêu.
   - **ScriptContext:** Toàn bộ thông tin ngữ cảnh của giao dịch (danh sách input, output, danh sách chữ ký, khoảng thời gian hợp lệ, phí...) do ledger cung cấp cho validator.
   - *Ví dụ (Học bổng mở khóa theo thời gian):* Quỹ học bổng khóa 500 ADA vào script với **Datum** ghi `{nguoi_nhan: "SinhVienA", han_mo_khoa: 2026-12-31}`. Đến năm 2027, SinhVienA tạo giao dịch gửi kèm **Redeemer** là `RutHocBong`. Validator sẽ đọc **ScriptContext** để xác minh đồng thời hai điều kiện: giao dịch có chữ ký của `SinhVienA` và mốc thời gian hợp lệ của giao dịch đã vượt qua `2026-12-31`.

5. **Hard fork van Rossem đặc biệt ở điểm nào so với các hard fork trước?**
   - **van Rossem (PV11)** là đợt hard fork đầu tiên trên mainnet Cardano được khởi xướng và phê chuẩn **hoàn toàn thông qua cơ chế quản trị on-chain (CIP-1694)** thay vì các cơ chế chuyển tiếp cũ, đồng thời bổ sung các hàm Plutus built-in mới giúp giảm chi phí và tăng tốc độ chạy smart contract.

---

## 6. Blockers & Takeaway

- **Blockers:** Chưa gặp vướng mắc kỹ thuật ở buổi lý thuyết; cần thực hành trực tiếp với ví và transaction trên Preprod để nhìn rõ cấu trúc UTXO thực tế.
- **Takeaway:** Nắm vững EUTXO, chu kỳ epoch và kiến trúc dApp ở Buổi 01 là nền tảng trực tiếp để bước sang Buổi 02 thực hành quản lý ví non-custodial, Native Token và quản trị CIP-1694 trên mạng testnet Preprod.
