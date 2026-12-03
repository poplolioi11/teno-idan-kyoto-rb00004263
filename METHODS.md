# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、26 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。依館方 IIIF 圖序區分函套、外題、正編、附錄與空白紙面。直欄及各欄實見的片假名、重文符、返點、旁補小字與印章按位置轉錄。

本機古籍 OCR 在 25 幅產出候選；第 26 幅空白封底直接按原圖確認。本版逐幅核對正面墨跡及欄次。逐幅評估正面墨書、可辨返點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 26 canvases were inspected against the source images with AI assistance. Local historical OCR supplied candidates on 25 canvases. Frame 26, the back cover, was checked directly. The image review checked the visible ink and column order across the whole manuscript.The transcription follows the original case, title leaf, main work and appended work in IIIF order. Vertical columns, katakana and repetition signs are preserved. Where visible, return marks and small annotations are attached to their source characters. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00004263) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00004263/manifest.json)
