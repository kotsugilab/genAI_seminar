# genAI_seminar

生成AI同好会の勉強用ソースコードを管理するリポジトリです。

## 概要

勉強会（セミナー）で使用するサンプルコードや演習用のノートブックをステップごとにまとめています。

## ディレクトリ構成

```
genAI_seminar/
├── step6/      # 各回の教材・演習ノートブック (.ipynb)
└── textbook/   # 教科書・参考資料 (PDF などは Git 管理対象外)
```

## 必要環境

- Python 3.9 以上
- Jupyter Notebook / JupyterLab
- PyTorch ほか、各ノートブック内で `pip install` する依存ライブラリ

## 使い方

```bash
# リポジトリの取得
git clone git@github.com:kotsugilab/genAI_seminar.git
cd genAI_seminar

# Jupyter の起動
jupyter lab
```

起動後、各ステップのフォルダにあるノートブックを開いて実行してください。

## 注意事項

- 教科書・参考資料などの PDF は `.gitignore` により管理対象外です。各自で用意してください。
- 大容量のモデル重みやデータセットも Git では管理していません。
