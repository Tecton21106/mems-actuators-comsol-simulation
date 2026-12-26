# Mô phỏng Vi chấp hành MEMS bằng COMSOL Multiphysics 6.3

Mô phỏng phần tử hữu hạn (FEM 3D) và đối chiếu giải tích cho hai vi chấp hành MEMS polysilicon trên **COMSOL Multiphysics 6.3**.

## 1. Vi chấp hành tĩnh điện (Chương 5)

- **Mô hình:** Dầm công-xôn polysilicon 3D (tham chiếu COMSOL Model ID 444), $L = 300\ \mu\text{m}$, $W = 20\ \mu\text{m}$, $t = 2\ \mu\text{m}$, $g_0 = 2\ \mu\text{m}$.
- **Kết quả chính (lưới Normal — 1.008 phần tử):** $V_{PI} > 6,10\text{ V}$ (mẫu 6,1–6,2 V), $u_{\text{tip}} = 0,8578\ \mu\text{m}$ ($42,89\%\ g_0$) tại $6,10\text{ V}$, điện dung tăng từ $36,08\text{ fF}$ ($1\text{ V}$) lên $42,85\text{ fF}$ ($6,10\text{ V}$).

![Hình 5.1 - Trường chuyển vị và điện trường 3D](figures/fig5_1_electrostatic_fields.png)
![Hình 5.2 - Đặc tuyến chuyển vị và điện dung theo điện áp](figures/fig5_2_electrostatic_curves.png)

## 2. Vi chấp hành nhiệt nhánh nóng–nhánh lạnh (Chương 6)

- **Mô hình:** Cấu hình `noa = 2` (tham chiếu COMSOL Model ID 16357), $t = 2\ \mu\text{m}$, $L = 240\ \mu\text{m}$, $L_2 = 205\ \mu\text{m}$, $d = 3\ \mu\text{m}$, $d_w = 15\ \mu\text{m}$, khe khí $g = 2\ \mu\text{m}$.
- **Kết quả tại $\Delta V = 5\text{ V}$ (lưới Finer — 37.802 phần tử):** $u_{\text{tip}} = 3,2687\ \mu\text{m}$, $T_{\max} = 807,79\text{ K}$ ($\approx 535\ ^\circ\text{C}$), $I = 3,875\text{ mA}$, $P = 19,376\text{ mW}$, $\sigma_{\text{vM},\max} = 197,57\text{ MPa}$, $\sigma_{1,\max} = 205,86\text{ MPa}$.

![Hình 6.1 - Sơ đồ hình học cấu hình hai nhánh](figures/fig6_1_thermal_geometry.png)

| Nhiệt độ cực đại $T_{\max}(\Delta V)$ | Chuyển vị đầu nhánh $u_{\text{tip}}(\Delta V)$ |
| :---: | :---: |
| ![Hình 6.2](figures/fig6_2_thermal_tmax_vs_v.png) | ![Hình 6.3](figures/fig6_3_thermal_utip_vs_v.png) |

![Hình 6.4 - Phân bố nhiệt độ, chuyển vị và ứng suất tại 5 V](figures/fig6_4_thermal_fields.png)

## Cấu trúc kho lưu trữ

- `report/BaoCao_MoPhong.pdf`: Toàn văn báo cáo (đọc trực tiếp trên GitHub).
- `report/BaoCao_MoPhong.docx`: Bản gốc Word.
- `models/electrostatically_actuated_cantilever.mph`: Mô hình COMSOL vi chấp hành tĩnh điện.
- `models/thermal_actuator_simplified.mph`: Mô hình COMSOL vi chấp hành nhiệt.
- `figures/`: Toàn bộ ảnh trường vật lý và đồ thị trích xuất từ báo cáo.
