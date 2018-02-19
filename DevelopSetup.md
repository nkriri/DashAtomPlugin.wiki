# DashのAtomプラグインの開発環境の導入
## 慣れてる人向け
1. すでにインストールしているlanguage-dashプラグイン削除
1. 任意のディレクトリにソースを展開
  - Git
  - Zip解凍
2. 下記のAtomパッケージディレクトリに上記ディレクトリへのシンボリックリンクを作成
```
%HOMEPATH%\.atom\packages
もしくは
C:\Users\ユーザ名\.atom\packages
```

### 一例
- ソース展開先： %HOMEPATH%\atom_plugin_dev\language-dash
- シンボリックリンク： %HOMEPATH%\.atom\packages\language-dash
```
C:\Users\Kadowaki>cd %HOMEPATH%
C:\Users\Kadowaki>mkdir atom_plugin_dev
C:\Users\Kadowaki>cd atom_plugin_dev

C:\Users\Kadowaki\atom_plugin_dev>git clone https://github.com/nkriri/DashAtomPlugin.git language-dash
Cloning into 'language-dash'...
remote: Counting objects: 211, done.
remote: Compressing objects: 100% (91/91), done.
Receiving oal 211 (delta 98), reused 195 (delta 82), pack-reused 0R
Receiving objects: 100% (211/211), 32.28 KiB | 0 bytes/s, done.
Resolving deltas: 100% (98/98), done.

C:\Users\Kadowaki\atom_plugin_dev>cd %HOMEPATH%\.atom\packages
C:\Users\Kadowaki\.atom\packages>mklink /d language-dash  %HOMEPATH%\atom_plugin_dev\language-dash
language-dash <<===>> \Users\Kadowaki\atom_plugin_dev\language-dash のシンボリック リンクが作成されました
```

## 不慣れな人向け
1. Atom起動・「パッケージ」→「Package Generator」→「Generate Atom Package」  
![intro_package_gen](intro_package_gen.PNG)
1. 一番最後の「my-package」の部分を下記に変更  
```
language-dash
```  

![intro_package_name](intro_package_name.PNG)
1. 作成されたダミープラグインファイルを削除
	1. AtomのWindowを全て閉じる
	1. エクスプローラで下記入力しEnter  
```
%HOMEPATH%\github\language-dash
```
	1. 上で開けなければ下記入力しEnter  
```
C:\Users\ユーザ名\github\language-dash
```
	1. 開かれたlanguage-dashフォルダの中身を全て削除
1. プラグインをクローン（ダウンロード）
	- [SourceTreeを利用](#sourcetree)
	- [Gitを利用](#git)
	- [Gitbucketからダウンロード](#%e7%9b%b4%e6%8e%a5%e3%82%bf%e3%82%99%e3%82%a6%e3%83%b3%e3%83%ad%e3%83%bc%e3%83%88%e3%82%99)
1. Atomを再起動でDashファイルを開くと色が変わっているはず
1.（もし文字色がおかしければ，以下を行う）  
	1. テーマの設定画面を開く  
	1. シンタックステーマを「One Dark」や「Base 16 Tomorrow Dark」などに変更  

![intro_atom_settings](intro_atom_settings.PNG)

# ダウンロード方法
## Git
```
cd C:\Users\ユーザ名\github
mkdir language-dash
git clone https://github.com/nkriri/DashAtomPlugin.git
```

## 直接ダウンロード
- 一度きりの導入であれば一番ラク
- 更新が大変．手動で毎度ダウンロード・解凍


1. 下記クリックでZipファイルダウンロード  
[最新版のzipファイル](https://github.com/nkriri/DashAtomPlugin/archive/master.zip)
1. 下記ディレクトリを作成
```
C:\Users\ユーザ名\github\language-dash
```
1. Zipを下記ディレクトリ内に解凍
```
C:\Users\ユーザ名\github\language-dash
```
