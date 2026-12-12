# 修士論文テンプレート

A4の日本語修論用テンプレートです。概要はLaTeXで編集できる独立した2段組です。各章・謝辞・参考文献は新しいページから始まります。本文はページ番号1から始まります。

## Macでのセットアップ

1. [MacTeX公式ダウンロードページ](https://tug.org/mactex/mactex-download.html)からMacTeX一式をダウンロードし、インストーラ（.pkg）を開きます。対応macOSは公式ページを確認してください。
2. [VS Code](https://code.visualstudio.com/)を開き、左側の「拡張機能」から [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) をインストールします。MacTeXのインストール前からVS Codeを開いていた場合は、⌘Qで終了して開き直します。
3. ZIPを展開し、VS Codeの「ファイル → フォルダーを開く」で thesis-template フォルダを開きます。
4. main.tex を開き、⌘⇧P で「LaTeX Workshop: Build LaTeX project」を実行します。PDFの出力先は build/main.pdf です。「LaTeX Workshop: View LaTeX PDF file」で表示できます。

ターミナルからビルドする場合は、thesis-template フォルダで実行します。

~~~sh
PATH="/Library/TeX/texbin:$PATH" /Library/TeX/texbin/latexmk main.tex
~~~

## 編集箇所

| ファイル・フォルダ | 編集内容 |
| --- | --- |
| metadata.tex | 題目、学籍番号、氏名、指導教員、所属、キーワード |
| frontmatter/abstract.tex | 概要 |
| chapters/ | 各章の本文 |
| figures/ | 図ファイル |
| backmatter/acknowledgements.tex | 謝辞 |
| references.bib | 文献データ |
| backmatter/references.tex | 参考文献の出力設定 |
| main.tex | 章の追加や順番、目次・図目次・表目次 |
| preamble.tex | 余白、フォント、ヘッダー、使用パッケージ |

章を増やす場合は chapters/ に .tex ファイルを作り、先頭に \chapter{章タイトル} を書きます。main.tex の本文部分に \input{chapters/ファイル名} を追加します。

### 図を入れる

figures/ に example.pdf を置いた場合の例です。

~~~latex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.8\linewidth]{example.pdf}
  \caption{図のタイトル}
  \label{fig:example}
\end{figure}
~~~

本文からは「図\ref{fig:example}」で参照できます。

### 文献を引用する

references.bib に文献データを追加し、本文に \cite{citation-key} と書きます。backmatter/references.tex の仮見出し \chapter{参考文献} を削除し、その下の5行のコメントを外します。latexmkがBibTeXを自動実行します。
