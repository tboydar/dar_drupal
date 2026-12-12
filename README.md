# Drupal 7.26 原始碼導讀

這份 2014 年的 Drupal 練習保存了 [7.26 版核心](includes/bootstrap.inc) 與隨附文件。適合比較安裝方式、模組和佈景主題的目錄結構。

## 從安裝設定開始

先對照 [Minimal](profiles/minimal/minimal.info) 和 [Standard](profiles/standard/standard.info) 的 `dependencies[]` 清單，再到 [modules](modules/) 查找對應功能。[themes](themes/) 收錄當時的佈景主題，[sites/README.txt](sites/README.txt) 說明如何安排個別網站的檔案。

## 使用範圍

本專案保留舊版程式供閱讀。站台資料庫與 `settings.php` 不隨專案提供。若要重現，請只在隔離環境中使用空白資料庫與自行建立的設定，避免對外開放。

原版 Drupal 的 [說明](README.txt)、[安裝指南](INSTALL.txt)、[版本紀錄](CHANGELOG.txt)、[著作權聲明](COPYRIGHT.txt) 和 [授權](LICENSE.txt) 均保留在根目錄。
