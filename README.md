# -*- coding: utf-8 -*-
"""
readme.py — 敘事版 README（可直接執行）
執行：python readme.py
"""

def main():
    print("\n" + "="*70)
    print("🏞️ 土地資產 GUI（Streamlit 版）說明文件")
    print("="*70)
    print("""
本文件以敘事方式說明此系統的用途、安裝方式、執行方式以及檔案結構。
執行方式：
    python readme.py
即可在任何電腦看到完整說明。

────────────────────────────────────────
📘【一、系統概要】
────────────────────────────────────────

此系統為一個『三層式地產視覺化 GUI』，由 Python + Streamlit 製作，
結合 Folium 地圖、Matplotlib 圖表與 Pandas 資料處理。

整體介面包含：

  1. 上層：分區比例圓餅圖（面積／總價）
  2. 中層：左側（清單 + 單價趨勢）＋ 右側（地圖）
  3. 下層：價格整理表（2020–2025 類似股票看盤）

並支援跨國資料（台灣、加拿大、美國），
以深棕主題打造一致的視覺風格。

────────────────────────────────────────
📁【二、資料夾結構】
────────────────────────────────────────

所有檔案需放在同一層目錄，包含：

    app.py           → Streamlit 主程式
    utils.py         → 工具程式（圖表、地圖、統計）
    land_data.py     → 土地資料主檔
    images/          → 本地土地照片（若 land_data 中使用本地圖片）
    readme.py        → 本文件
    README.md        → GitHub 版文件（可選）

目錄範例：

    土地資產GUI/
        app.py
        utils.py
        land_data.py
        images/
        readme.py
        README.md

────────────────────────────────────────
📦【三、必要套件安裝】
────────────────────────────────────────

請在此資料夾中安裝所需套件：

    pip install streamlit folium streamlit-folium matplotlib pandas

若在 Linux/Mac 使用並看到中文字不顯示，
需要安裝中文字型（NotoSansCJK）：

Ubuntu：

    sudo apt install fonts-noto-cjk

────────────────────────────────────────
🚀【四、啟動方式：務必使用此方式】
────────────────────────────────────────

請務必用這個方式啟動：

    python -m streamlit run app.py

不要使用：

    streamlit run app.py

因為部分電腦可能 PATH 不一致，使用 -m 可確保使用正確 Python 和 Streamlit。

────────────────────────────────────────
🗂【五、主要功能介紹】
────────────────────────────────────────

1. 📊 分區比例統計（圓餅圖）
   - 依照「分區類型」統計面積與總價
   - 以雙圓餅圖呈現

2. 📋 土地清單編輯器
   - 可勾選土地顯示多筆單價趨勢
   - 顯示面積、單價、總價、持分價格等資訊

3. 📈 多筆土地單價趨勢
   - Matplotlib 深棕主題
   - Y 軸可固定最大值
   - 可同時顯示多筆土地的單價走勢

4. 🗺 Folium 深棕主題地圖
   - 自動縮放至土地群組
   - 交互式 Popup（圖片 / 面積 / 總價 / 備註）
   - 海外地產可切換中心點

5. 💹 價格整理表（2020–2025）
   - 年增值％（2021–2025）
   - 總增值％
   - 總增值金額（含面積 × 持分）
   - 年均增值／月均增值

────────────────────────────────────────
📄【六、如何新增土地】
────────────────────────────────────────

只要修改 land_data.py：

    land_data = {
        "台灣": [...],
        "加拿大": [...],
        "美國": [...]
    }

每個物件包含：
    name, parcel_id, coords, zone, area_sqm,
    unit_price, share_kai, unit_price_history,
    owner, note, photo

所有介面會自動更新，不需改 app.py。

────────────────────────────────────────
🔧【七、技術堆疊】
────────────────────────────────────────

    - Python 3.9~3.12
    - Streamlit
    - Folium + Leaflet
    - Matplotlib
    - Pandas
    - GeoJSON

────────────────────────────────────────
📌【八、常見問題】
────────────────────────────────────────

Q1：地圖顯示過小？  
→ 可在 app.py 調整 st_folium 的 height：

    st_folium(m, height=800)

Q2：圖片沒出來？  
→ 確認 photo 是網址，或圖片放在 images/ 裡。

Q3：套件衝突？  
→ 重新安裝：

    pip install --upgrade streamlit folium streamlit-folium matplotlib pandas

────────────────────────────────────────
🤝【九、作者】
────────────────────────────────────────

KAI
Geoscientist | 地熱 / 地球物理 / 地震資料分析
跨國地產資訊整合研究

────────────────────────────────────────

感謝使用此系統！如需更多功能（PDF 報表 / 地圖更多圖層 / 自動 API），
隨時可於 readme.py 中加入更新內容。
""")

    print("="*70)
    print("結束。如需重新查看，請再次執行： python readme.py")
    print("="*70)


if __name__ == "__main__":
    main()



以下為英文

"""
readme_en.py — Narrative README (English Version)
Run with: python readme_en.py
"""


def main():
    print("\n" + "=" * 78)
    print("🌍  Land Asset GUI (Streamlit Version) — Documentation")
    print("=" * 78)
    print("""
This script provides a narrative-style documentation for the Land Asset GUI system.
To read this documentation, simply run:

    python readme_en.py

and everything will be displayed in the terminal.

──────────────────────────────────────────────────────────────
📘 1. Overview
──────────────────────────────────────────────────────────────

The Land Asset GUI is a three-layer real estate visualization system
built using Python, Streamlit, Folium, and Matplotlib.

The interface consists of:

  • Top Layer: Zoning pie charts (Area / Total Value)
  • Middle Layer:
        - Left: Land table + Unit Price Trend Chart
        - Right: Interactive Folium Map (Dark Brown Theme)
  • Bottom Layer: Price Analysis Table (2020–2025, Stock-Market Style)

The system supports multi-country datasets:
    - Taiwan
    - Canada
    - United States

and is designed with a consistent deep-brown theme suitable for land/
property research and asset dashboards.

──────────────────────────────────────────────────────────────
📁 2. Directory Structure
──────────────────────────────────────────────────────────────

All files must remain in the same folder:

    app.py             → Main Streamlit executable
    utils.py           → Tools: charts, GeoJSON generation, map functions
    land_data.py       → All land data (Taiwan / Canada / USA)
    images/            → Local photos (if used)
    readme.py          → Chinese narrative README
    readme_en.py       → English narrative README
    README.md          → GitHub-friendly documentation (optional)

Example folder:

    LandAssetGUI/
        app.py
        utils.py
        land_data.py
        images/
        readme.py
        readme_en.py
        README.md

──────────────────────────────────────────────────────────────
📦 3. Required Packages
──────────────────────────────────────────────────────────────

Install dependencies with:

    pip install streamlit folium streamlit-folium matplotlib pandas

For systems without CJK fonts (Linux, macOS):

    sudo apt install fonts-noto-cjk

This ensures Chinese labels render correctly in Matplotlib.

──────────────────────────────────────────────────────────────
🚀 4. How to Launch the System (IMPORTANT)
──────────────────────────────────────────────────────────────

To avoid PATH issues across different computers,
always launch Streamlit using:

    python -m streamlit run app.py

Do NOT use:

    streamlit run app.py

because this may accidentally use a different Python environment
or an outdated version of Streamlit.

──────────────────────────────────────────────────────────────
🗂 5. Key Features
──────────────────────────────────────────────────────────────

1. 📊 Zoning Proportion (Pie Charts)
   - Visualizes land area and total asset value by zone
   - Automatic color coding using ZONE_COLORS

2. 📋 Interactive Land Table
   - Select multiple lands to plot multiple trends
   - Displays area, unit price, total value, share value, etc.

3. 📈 Unit Price Trend Chart (Single / Multi)
   - Deep-brown themed Matplotlib plots
   - Supports fixed Y-axis range
   - Multiple curves plotted simultaneously

4. 🗺 Interactive Folium Map (Dark Brown Theme)
   - Auto center based on region
   - Rich popup (photo, total price, notes, owner, zone, etc.)
   - Supports Taiwan / Canada / U.S. datasets

5. 💹 Price Analysis Table (2020–2025)
   Includes:
   - Year-over-year % increase
   - Total appreciation rate
   - Total appreciation value (unit_diff × area × share)
   - Avg yearly and monthly returns

──────────────────────────────────────────────────────────────
📄 6. Adding New Land Items
──────────────────────────────────────────────────────────────

To add land entries, modify:

    land_data.py

Data automatically updates across:

    ✔ Pie charts  
    ✔ Map  
    ✔ Land list  
    ✔ Trend chart  
    ✔ Price analysis  

No need to modify app.py.

Each land item should include:

    name, parcel_id, coords, zone,
    area_sqm, unit_price, share_kai,
    unit_price_history, photo, owner, note

──────────────────────────────────────────────────────────────
🔧 7. Technology Stack
──────────────────────────────────────────────────────────────

    • Python 3.9 – 3.12
    • Streamlit (UI)
    • Folium + Leaflet (Map)
    • Matplotlib (Charts)
    • Pandas (Data Processing)
    • GeoJSON (Auto-generated)

──────────────────────────────────────────────────────────────
❓ 8. Frequently Asked Questions
──────────────────────────────────────────────────────────────

Q1. The map appears too small.  
A1. Increase map height in app.py:

        st_folium(m, height=800)

Q2. Images do not show up.  
A2. Ensure:
        • photo uses a valid URL, or  
        • image exists inside the images/ folder.

Q3. Trend chart looks flat.  
A3. Set USE_FIXED_Y = False inside utils.py for auto-scaling.

Q4. Encoding problems?  
A4. Save all files as UTF-8.

──────────────────────────────────────────────────────────────
🤝 9. Author
──────────────────────────────────────────────────────────────

KAI  
Geoscientist — Geothermal, Seismology, Geophysics, Structural Modeling  
Cross-country land asset analysis (Taiwan / Canada / USA)

──────────────────────────────────────────────────────────────
End of Documentation
To read again, run:  python readme_en.py

""")

    print("=" * 78)
    print("End of readme_en.py")
    print("=" * 78)


if __name__ == "__main__":
    main()
