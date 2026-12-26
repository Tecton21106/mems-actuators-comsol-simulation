# Mô phỏng Vi chấp hành MEMS bằng COMSOL Multiphysics 6.3

Mô phỏng phần tử hữu hạn (FEM 3D) và đối chiếu giải tích cho hai vi chấp hành MEMS polysilicon trên **COMSOL Multiphysics 6.3**:

1. **Vi chấp hành tĩnh điện (Chương 5):** Dầm công-xôn polysilicon 3D (tham chiếu COMSOL Model ID 444), $L = 300\ \mu\text{m}$, $W = 20\ \mu\text{m}$, $t = 2\ \mu\text{m}$, $g_0 = 2\ \mu\text{m}$.
   - Lưới Normal (1.008 phần tử): $V_{PI} > 6,10\text{ V}$ (mẫu 6,1–6,2 V), $u_{\text{tip}} = 0,8578\ \mu\text{m}$ ($42,89\%\ g_0$) tại $6,10\text{ V}$, điện dung tăng từ $36,08\text{ fF}$ ($1\text{ V}$) lên $42,85\text{ fF}$ ($6,10\text{ V}$).
2. **Vi chấp hành nhiệt nhánh nóng–nhánh lạnh (Chương 6):** Cấu hình `noa = 2` (tham chiếu COMSOL Model ID 16357), $t = 2\ \mu\text{m}$, $L = 240\ \mu\text{m}$, $L_2 = 205\ \mu\text{m}$, $d = 3\ \mu\text{m}$, $d_w = 15\ \mu\text{m}$, khe khí $g = 2\ \mu\text{m}$.
   - Tại $\Delta V = 5\text{ V}$ (lưới Finer, 37.802 phần tử): $u_{\text{tip}} = 3,2687\ \mu\text{m}$, $T_{\max} = 807,79\text{ K}$ ($\approx 535\ ^\circ\text{C}$), $I = 3,875\text{ mA}$, $P = 19,376\text{ mW}$, $\sigma_{\text{vM},\max} = 197,57\text{ MPa}$, $\sigma_{1,\max} = 205,86\text{ MPa}$.

## Tài liệu trong repo

- `report/BaoCao_MoPhong.pdf`: Toàn văn báo cáo (đọc trực tiếp trên GitHub).
- `report/BaoCao_MoPhong.docx`: Bản gốc Word.
