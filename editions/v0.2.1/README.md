# 《骨度正誤圖説》（村上宗占，寶曆二年跋，千葉大學附屬圖書館亥鼻分館，國書 300055350） / Kotsudo seigo zusetsu — Body Measurements and Medical Illustrations in Edo Japan

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25425062)

本版由 AI 參照原圖補校 3 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

村上宗占《骨度正誤圖説》討論古代醫籍如何記述人體各部的比例，並用圖、表與文字辨析不同說法。千葉大學藏本有延享二年（1745）序與寶曆二年（1752）跋。圖中的斜書、橫書與彩色線條提供研究江戶時代醫學圖像、鍼灸史及度量觀念的材料。

全冊 40 幅依原圖定位，提供逐欄與閱讀用 TXT、JSON、TSV、TEI XML 及 PDF。圖中文字另附位置索引。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。未經人工全文校訂。

Kotsudo seigo zusetsu by Murakami Sōsen examines how earlier medical texts described bodily proportions. The Chiba University copy has a preface dated 1745 and a postscript dated 1752. The placement of captions around diagrams, contrasting illustrations and coloured lines offers evidence for histories of medical illustration, measurement and acupuncture in Edo Japan.

The dataset maps 40 frames to the scans. It includes column and reading texts, JSON, TSV, TEI XML, PDF and a point index for diagram pages. Two independent AI readings checked against the image, with a decision log. No full human collation.

**v0.2.1** · [本版 GitHub](https://github.com/poplolioi11/chiba-300055350-kotsudo-seigo-zusetsu/releases/tag/v0.2.1) · [系列 DOI](https://doi.org/10.5281/zenodo.25424356) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055350) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055350/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055350-kotsudo-seigo-zusetsu)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 3 幅右面有後加墨書。第 9 幅左面起見圖，正文卷題在第 18 幅左面，第 36 幅有卷末題及書坊名，第 37 至 38 幅為跋，第 39 幅另見紙背文字。
- 圖文面分項記錄圖名、說明、短標記和鄰近文字。用 [figure-labels.tsv](figure-labels.tsv) 查位置。每個 x、y 是字組附近的一點，左上角為原點，原圖換算需依 view_width、view_height 分別縮放。這些位置不表示人體上的位置。
- 請一併查 [逐幅註記](frames.tsv)。第 011 幅右側腕旁的「神門」和第 012 幅左側的「四白」「聽會」見幅註，沒有獨立定位點。010R46 和 017R13 兩個「□」指向黑點及成對弧線，不能據此認定各缺一字。
- The frame notes include three labels outside the indexed groups. See 011 R for 神門 and 012 L for 四白 and 聽會. The placeholders at 010R46 and 017R13 mark a dot and paired arcs. They do not establish a count of missing characters.
- 閱讀本將圖文面字組以全形空格隔開。定位序號是編輯編排，請不要連成一句。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略訓點，雙行小註合讀，原有疑讀照留。○ 代表書中圈點，、代表短頓點。均照原書，不另加現代句讀。 共 1207 個轉錄單位。例「006R01」是第六幅右面第一欄。一般直欄從右向左。PDF 旁列段首欄號，分段只供檢索。閱讀本去除訓讀符號，原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The opening pages include additional handwriting. The figures start at 009 L and the main text at 018 L. For the concluding text see 037–038. The index figure-labels.tsv locates text groups on diagram pages. Each point indicates nearby writing in a scaled view, not a bodily location. The order is editorial. Read groups separately and consult the scanned figures.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 3032 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 174 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 173 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份 AI 讀稿分別留存，再逐幅回圖覆核，附訂正、保留與待核紀錄。一般文字按直欄讀。圖文混排處使用同一組預標位置對照全頁，點位僅供找字，不能據以推定字界或原書讀序。連讀本略訓，未補現代標點。</p><p>Two separate AI readings were checked against the scans. The readings use shared image locations for figure labels and neighbouring inscriptions. The points help locate text, without specifying character bounds or authorial reading order. The reading text omits pronunciation glosses.</p>

## Notes

<p>「骨度正誤（図説）」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 館藏號 81291。第 38 幅為跋末，紀年不作出版年。第 39 幅為揭角重攝。圖線、色彩與圖形不重建，請連回原件。</p><p>Source DOI 10.20730/300055350, shelfmark 81291. The postscript date is not taken as the date of printing. The second view at 039 reveals the reverse of the leaf. Consult the library scans for figures and colours. Historical material only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《骨度正誤圖説》（村上宗占，寶曆二年跋，千葉大學附屬圖書館亥鼻分館，國書 300055350） / Kotsudo seigo zusetsu — Body Measurements and Medical Illustrations in Edo Japan*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300055350-kotsudo-seigo-zusetsu/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055350-kotsudo-seigo-zusetsu/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
