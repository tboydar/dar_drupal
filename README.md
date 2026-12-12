# Drupal 7.26 原始碼導讀

這份 2014 年的 Drupal 練習保存了 [7.26 版核心](includes/bootstrap.inc) 與隨附文件。適合比較安裝方式、模組和佈景主題的目錄結構。

## 從安裝設定開始

先對照 [Minimal](profiles/minimal/minimal.info) 和 [Standard](profiles/standard/standard.info) 的 `dependencies[]` 清單，再到 [modules](modules/) 查找對應功能。[themes](themes/) 收錄當時的佈景主題，[sites/README.txt](sites/README.txt) 說明如何安排個別網站的檔案。

## 追查文章的圖片欄位從哪裡來

兩份安裝設定的 `dependencies[]` 有明顯差異。Minimal 直接列出 `block`、`dblog` 兩個模組。Standard 也包含這兩個模組，另外列出 19 個，包括 `image`、`file` 和 `taxonomy`。這裡統計的是檔案中明列的項目，實際安裝還可能帶入間接相依。

接著看 [standard.install](profiles/standard/standard.install)，搜尋 `field_image`。安裝程式先用 `field_create_field()` 建立欄位，再用 `field_create_instance()` 把欄位接到 `article` 內容類型。可以對照 [Drupal 7.26 上游同一份安裝程式](https://github.com/drupal/drupal/blob/7.26/profiles/standard/standard.install)，再自行追蹤標籤欄位如何從詞彙表名稱組成 `field_tags`。

## 使用範圍

本專案保留舊版程式供閱讀。站台資料庫與 `settings.php` 不隨專案提供。若要重現，請只在隔離環境中使用空白資料庫與自行建立的設定，避免對外開放。

原版 Drupal 的 [說明](README.txt)、[安裝指南](INSTALL.txt)、[版本紀錄](CHANGELOG.txt)、[著作權聲明](COPYRIGHT.txt) 和 [授權](LICENSE.txt) 均保留在根目錄。
