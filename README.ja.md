CSL '0401' Binary Disassembly Notes
======
[English](README.md) | 日本語

## ようこそ
このプロジェクトは、CSL の「0401」プログラムのバイナリの理解を進めるためのものです。

## パラメータ関連ツリービューア

XDF・Funktionsrahmen・Ghidra のプロジェクトの三つを突き合わせ、一つの検索できる関連ツリーにしたブラウザのビューアです。
較正のパラメータを一つ選ぶと、それを読むコード、そのコードが計算するもの、それを説明している工場の文書が見えます。
「これを変えると何に効くか／これは何から決まるか」を辿れます。使うだけなら Ghidra も Java も要りません。

```bash
cd app && npm ci && npm run dev
```

資料の結合の仕方、実際の網羅率、データの作り直し方は **[docs/PARAMETER_TREE.md](docs/PARAMETER_TREE.md)**（日本語 / English）にあります。

## 負荷検出とベースマップ

標準（非 CSL）の M3 に VE テーブルが無い理由、その役割を何が担っているか、そして標準の M3 と CSL をデータログで
比べる方法です。どのチャンネルが本当に比べられるか、全負荷の境目でデータを分けなければならない所も含みます。

**[docs/LOAD_PATH.md](docs/LOAD_PATH.md)**（日本語 / English）を見てください。

## 参加のしかた
新しい情報の発見と、不具合（今ある情報の誤り）の報告には「Issues」を使ってください。全般的な質問や、個々の項目について話したいときは「Discussions」を使ってください。

今は Ghidra のプロジェクトファイルをダウンロードできます。それに加えた追加や変更は、Issues で「Discovery」として報告してください。将来は Ghidra のサーバー機能で、親のプロジェクトファイルを何人もの参加者が同時に使えるようにするかもしれませんが、今は簡単にしておきます。

プロジェクトファイルを見るときにいちばん大事なのは、三つのバイナリが読み込まれていることです。

Full 211323000401PD31_TERRA.bin  
Master  
Slave  

一つ目はバイナリ全体を読み込んだものです。二つ目と三つ目は、バイナリを Master と Slave に分けたものです。逆アセンブルと調査には Master と Slave を使ってください。

## Wiki
このプロジェクトは Wiki を使っています。

[Identified Functions（分かった関数）](https://github.com/karter16/CSL_0401_Binary_Disassembly_Notes/wiki/Functions)  
[Identified Variables（分かった変数）](https://github.com/karter16/CSL_0401_Binary_Disassembly_Notes/wiki/Global-Variables)  
[Unidentified Parameters/Curves/Maps（まだ分からないパラメータ・カーブ・マップ）](https://github.com/karter16/CSL_0401_Binary_Disassembly_Notes/wiki/Unidentified-Maps,-Curves-&-Parameters)  

## 逆アセンブルの道具
このプロジェクトは [Ghidra](https://ghidra-sre.org) を使います。NSA が開発した、強力なオープンソースのソフトウェアリバースエンジニアリング（SRE）の道具です。

CPU32 への対応（特に TBL の参照命令）を加えた[これらのファイル](https://github.com/NationalSecurityAgency/ghidra/commit/fafd1bb00aaca30ee546de0485896ba4de1bacab)にも頼っています。

Ghidra を入れて CPU32 への対応を加えたら、[プロジェクトファイル](https://github.com/karter16/CSL_0401_Binary_Disassembly_Notes/blob/master/CSL_0401_Binary_Disassembly_2024_12_16.gar)を開けます。

## 参考資料
置いてある参考資料は次のとおりです。

[CPU32RM.pdf](https://github.com/karter16/CSL_0401_Binary_Disassembly_Notes/blob/master/CPU32RM.pdf)：MSS54HP のプロセッサの元になっている CPU32 アーキテクチャのリファレンスです。命令などを引くのに使えます。

[MC68376.pdf](https://github.com/karter16/CSL_0401_Binary_Disassembly_Notes/blob/master/MC68376.pdf)：Motorola の MC68336/376 プロセッサのリファレンスです。分かる範囲では、MSS54HP は MC68336 か、それにごく近い変種を使っています。

[Full 211323000401PD31_TERRA.bin](https://github.com/karter16/CSL_0401_Binary_Disassembly_Notes/blob/master/Full%20211323000401PD31_TERRA.bin)：0401 のバイナリ全体（Terra のブートローダの変更入り）。参照と記録のために、ここに写してあります。

[MSS54 Funktionsrahmen（ドイツ語の原本）](https://github.com/karter16/CSL_0401_Binary_Disassembly_Notes/tree/master/MSS54%20Funktionsrahmen/Original%20(German))：参照用の MSS54 の Funktionsrahmen の文書です。  
[MSS54 Funktionsrahmen（英訳）](https://github.com/karter16/CSL_0401_Binary_Disassembly_Notes/tree/master/MSS54%20Funktionsrahmen/Translated%20(English))：参照用に、MSS54 の Funktionsrahmen の文書を英語に訳したものです。
