# Session 02 - Wallet, Token & Governance on Cardano

- **Student:** Đỗ Duy Hiếu
- **GitHub:** [@dhyeu04](https://github.com/dhyeu04)
- **Submitted:** 2026-12-23
- **Commit:** https://github.com/dhyeu04/Bootcamp_Phase2/commit/72f729ef09866adb17b37cfc80cabd0f862615b0

---

## 1. Summary

Buổi 02 chuyển từ lý thuyết hạ tầng sang góc độ tương tác thực tế của người dùng và lập trình viên trên Cardano. Trọng tâm buổi học gồm 3 mảnh ghép chính: (1) giải phẫu cấu trúc địa chỉ ví Cardano với sự tách biệt giữa **Payment credential** và **Stake credential** cùng thực hành ví non-custodial trên mạng **Preprod**; (2) cơ chế **Native Token** nằm trực tiếp ở tầng ledger và sự khác biệt giữa hai chuẩn NFT **CIP-25** và **CIP-68**; (3) mô hình quản trị phi tập trung **CIP-1694** với 3 nhánh quyền lực kiểm soát lẫn nhau (**CC**, **DReps**, **SPOs**) và cách ủy quyền staking tách biệt với ủy quyền biểu quyết.

---

## 2. Topic Notes

### 2.1. Cấu trúc địa chỉ & Ví Non-custodial

- **Giải phẫu Base Address:** Một địa chỉ chuẩn trên Cardano ghép hai phần khóa độc lập:
  - **Payment credential:** Xác định quyền chi tiêu các UTXO tại địa chỉ đó.
  - **Stake credential:** Xác định quyền tính stake, nhận thưởng staking và quyền biểu quyết quản trị.
  - *Lợi ích thực tế:* Ví HD có thể sinh ra hàng chục địa chỉ nhận tiền khác nhau để tăng tính riêng tư, nhưng tất cả vẫn tự động gom chung về một **stake key** duy nhất khi tính phần thưởng.
- **Quy ước tiền tố địa chỉ:**
  - `addr1...` (Mainnet payment/base address) vs `addr_test1...` (Testnet như Preprod/Preview).
  - `stake1...` (Mainnet stake/reward address) vs `stake_test1...` (Testnet stake/reward address).
- **Ví phổ biến cho lập trình & người dùng:**
  - **Lace:** Do Input Output phát triển, giao diện tối giản, thân thiện cho người mới.
  - **Eternl:** Do cộng đồng phát triển, giàu tính năng chuyên sâu (quản lý UTXO chi tiết, nhiều tài khoản, cấu hình governance).
  - Cả hai đều tuân thủ **CIP-30** (giao tiếp ví–dApp) và **CIP-95** (mở rộng API cho quản trị on-chain).

### 2.2. Native Token & Chuẩn NFT (CIP-25 vs CIP-68)

- **Native Token là công dân hạng nhất (First-class ledger asset):**
  - Định danh duy nhất bằng cặp `(Policy ID, Asset Name)`, trong đó `Policy ID` là mã băm của kịch bản đúc/đốt (minting policy).
  - Khi chuyển token giữa các ví, ledger tự kiểm tra cân bằng giá trị (kèm mức `min-UTXO` khoảng 1–2 ADA theo kích thước UTXO) mà **không cần gọi smart contract**, từ đó loại bỏ nhóm lỗi phổ biến ở chuẩn ERC-20 và giảm đáng kể chi phí giao dịch.
- **So sánh CIP-25 và CIP-68:**

| Đặc điểm | CIP-25 | CIP-68 |
| --- | --- | --- |
| Nơi lưu metadata | Transaction metadata (nhãn `721`) lúc mint | Lưu trực tiếp trong **Datum** của Reference token on-chain |
| Cấu trúc cặp token | 1 token duy nhất | Cặp **Reference token (`100`)** khóa ở script + **User token (`222` NFT / `333` FT / `444` RFT)** |
| Smart contract có đọc được không? | Không đọc được trực tiếp on-chain | Đọc được thông qua **Reference Input** |
| Khả năng cập nhật | Phải mint lại giao dịch metadata mới | Cập nhật Datum linh hoạt theo đúng luật của validator script |
| Phù hợp cho | Bộ sưu tập ảnh tĩnh, NFT nghệ thuật đơn giản | Vật phẩm game nâng cấp, vé/chứng chỉ động, RWA cần cập nhật trạng thái |

### 2.3. Staking, DRep & Mô hình quản trị CIP-1694

- **Tách biệt quyền Stake và quyền Vote:**
  - Ủy quyền stake cho một **Stake Pool (SPO)** để sinh lợi nhuận và ủy quyền phiếu bầu cho **DRep** (hoặc chọn `Always Abstain` / `Always No Confidence`) là hai thao tác hoàn toàn độc lập.
  - Lần đầu đăng ký stake key cần ký quỹ **2 ADA** (được hoàn lại nếu hủy đăng ký); ADA vẫn nằm trong ví và có thể đổi pool hoặc đổi DRep bất kỳ lúc nào.
- **Quy định rút thưởng:** Từ kỷ nguyên Plomin (PV10), ví cần thực hiện ủy quyền vote (chọn DRep hoặc `Always Abstain`/`Always No Confidence`) mới có thể rút phần thưởng staking (đề xuất CIP-181 ở Dijkstra phase 1 dự kiến sẽ gỡ bỏ ràng buộc này).
- **Tam quyền phân lập trong CIP-1694:**
  - **Constitutional Committee (CC):** Bảo vệ tính hợp hiến của các đề xuất.
  - **Delegated Representatives (DReps):** Đại diện trực tiếp cho cộng đồng người nắm giữ ADA.
  - **Stake Pool Operators (SPOs):** Đại diện cho hạ tầng vận hành mạng lưới.
  - Ba nhánh này cùng tham gia phê duyệt 7 nhóm Governance Actions (trong đó có Hard Fork Initiation như đợt van Rossem PV11 ngày 18/07/2026).

---

## 3. Work Completed

```text
1. Nghiên cứu tài liệu Session 02 (Wallet, Token & Governance on Cardano).
2. Thiết lập ví non-custodial (Lace/Eternl) ở chế độ Preprod Testnet và lưu trữ seed phrase ngoại tuyến an toàn.
3. Nhận tADA từ Cardano Preprod Faucet và kiểm tra số dư UTXO trên preprod.cardanoscan.io.
4. Thực hành gửi thử 5 tADA trên Preprod để quan sát cấu trúc Inputs, Outputs, tiền thối (change) và phí giao dịch.
5. Thực hành delegate stake cho một pool Preprod và chọn DRep trên Preprod để kiểm nghiệm luồng CIP-1694.
6. Kiểm tra phiên bản Node.js LTS và giữ tối thiểu 100 tADA trên Preprod sẵn sàng cho Buổi 03 (MeshJS).
```

### Bằng chứng thực hành (Preprod Explorer)

| Tác vụ | Transaction Hash / Link Explorer | Ghi chú |
| --- | --- | --- |
| Gửi 5 tADA trên Preprod | `<cập nhật link preprod.cardanoscan.io sau khi hoàn tất giao dịch>` | Kiểm tra inputs, outputs, change & fee |
| Delegate Stake / DRep trên Preprod | `<cập nhật link preprod.cardanoscan.io sau khi hoàn tất giao dịch>` | Kiểm tra chứng chỉ đăng ký stake & DRep |

---

## 4. Devlog (3 điều học được & 1 điều thắc mắc)

### 3 điều học được

1. **Thiết kế Base Address tách Payment và Stake rất thực dụng:** Nhờ tách riêng hai credential, người dùng vừa có thể đổi địa chỉ nhận tiền thường xuyên để tăng quyền riêng tư, vừa không phải quản lý hay delegate lại từng địa chỉ lẻ vì tất cả tự động gom vào cùng một stake key.
2. **Hiểu rõ ranh giới ứng dụng giữa CIP-25 và CIP-68:** CIP-25 đủ gọn nhẹ cho NFT tĩnh, nhưng bất kỳ ứng dụng Web3 nào cần smart contract đọc hoặc thay đổi thuộc tính tài sản on-chain (như game, membership động) đều cần đến kiến trúc cặp Reference Token (`100`) + User Token (`222`) của CIP-68.
3. **Quản trị CIP-1694 trao quyền kiểm soát liên tục cho người nắm ADA:** Việc ủy quyền cho DRep không làm mất quyền sở hữu ADA và không ảnh hưởng tới staking; nếu DRep biểu quyết trái mong muốn, người dùng có thể chuyển sang DRep khác hoặc chọn `Always Abstain` ngay lập tức.

### 1 điều còn thắc mắc

- Khi thiết kế một dApp dùng chuẩn **CIP-68** cho phép người dùng nâng cấp NFT liên tục, làm thế nào để quản lý quyền cập nhật **Reference Token (`100`)** an toàn (tránh việc admin lạm quyền sửa metadata tùy tiện nhưng vẫn đảm bảo người dùng có thể tự kích hoạt nâng cấp hợp lệ theo luật game/smart contract)?

---

## 5. Trả lời câu hỏi ôn tập

1. **Payment credential và Stake credential khác nhau thế nào?**
   - **Payment credential** kiểm soát quyền sở hữu và chi tiêu tài sản (ADA, Native Token) gắn với địa chỉ đó.
   - **Stake credential** kiểm soát quyền ủy quyền staking, nhận phần thưởng epoch và biểu quyết quản trị. Nhiều địa chỉ có Payment credential khác nhau nhưng dùng chung một Stake credential sẽ được tính gộp tổng số dư vào chung một quyền stake.

2. **Vì sao việc chuyển Native Token trên Cardano ít rủi ro hơn smart contract?**
   - Vì Native Token được hỗ trợ trực tiếp ở tầng giao thức (ledger) tương tự ADA. Việc gửi/nhận token chỉ chạy qua quy tắc kiểm toán gốc của Cardano node chứ không gọi mã nguồn smart contract do bên thứ ba viết, nên tránh được các lỗ hổng bảo mật hoặc lỗi logic trong hợp đồng token.

3. **Làm game có vũ khí NFT nâng cấp được thì nên chọn chuẩn nào?**
   - Nên chọn **CIP-68**. Chuẩn này lưu chỉ số vũ khí trong **Datum** của Reference token (`100`) nằm ở địa chỉ script, cho phép validator đọc thông số qua reference input và cập nhật chỉ số mới một cách minh bạch khi người chơi thực hiện nâng cấp.

4. **Nếu DRep bỏ phiếu ngược ý mình thì phải làm sao?**
   - Bạn có thể đổi ủy quyền biểu quyết sang một DRep khác phù hợp hơn (hoặc chuyển sang trạng thái `Always Abstain` / `Always No Confidence`) bất cứ lúc nào. Thao tác này chỉ tốn phí giao dịch thông thường, có hiệu lực từ epoch tiếp theo và hoàn toàn không ảnh hưởng đến phần thưởng staking.

5. **3 nhánh nào cần cùng thông qua một hard fork trên Cardano?**
   - Ba nhánh quyền lực trong CIP-1694 cần cùng phê chuẩn gồm: **Constitutional Committee (CC)**, **Delegated Representatives (DReps)** và **Stake Pool Operators (SPOs)**.

---

## 6. Blockers & Takeaway

- **Blockers:** Cần bổ sung link Transaction Hash thực tế trên `preprod.cardanoscan.io` sau khi chạy giao dịch trực tiếp từ ví Preprod cá nhân để hoàn tất 100% evidence.
- **Takeaway:** Việc nắm vững cấu trúc địa chỉ, UTXO, Native Token và chuẩn ví CIP-30 ở Buổi 02 là bước đệm trực tiếp để sang Buổi 03 dùng **MeshJS** kết nối ví, đọc UTXO và tự xây dựng giao dịch từ ứng dụng web.
