# ビルドについて

- ビルドには[CMake](https://cmake.org/)を用います
  - デフォルトのビルドの設定や、ビルドオプションの書き分け処理などは  
    [本プログラムの最上位ディレクトリ(src ディレクトリや test ディレクトリの 1 階層上)の CMakeLists.txt](https://github.com/RQC-HU/dirac_caspt2/blob/main/CMakeLists.txt)に書きます
  - 設定を追加したい場合は[公式ドキュメント](https://cmake.org/cmake/help/v3.14/)が正確でかなりわかりやすいので  
    "cmake やりたいこと"で検索してオプション名を見つけてから公式ドキュメントをみて追加することをお勧めします
- **ビルドコマンドは本プログラムの最上位ディレクトリ(src ディレクトリや test ディレクトリの 1 階層上)で実行する必要があります!!!**

## ビルド方法

- 初回コンパイル時、ビルドオプションもしくはコンパイラ変更時は setup スクリプトを実行して全ファイルのビルドを行う必要があります

  ```sh
  ./setup --build --fc ifort -j 4
  ```

- ビルドオプションを変えずにビルドするときは差分だけビルドする方法(ソースコードの変更部分と関係するものだけビルドし直す)が使えます

  ```sh
  cmake --build build
  ```

- ビルド後はテストを必ず行ってください([テストについての詳細はこちら](https://github.com/RQC-HU/dirac_caspt2/wiki/about-test))

  ```sh
  pytest --all
  ```

## デバッグ用オプション

- プログラム中のバグ(欠陥、ミス)を直すことをデバッグといいます
- コンパイラはコンパイル時にオプションをつけると、実行速度は低下するもののデバッグ時に便利な機能を提供してくれます
  - なので開発時はデバッグ用オプションをつけることをおすすめします
- setup スクリプトでデバッグオプションをつけるには--build-type オプションを debug に設定してください

```sh
./setup --build --build-type=debug -j 4
```

- --build-type=debug で付与されるオプションについては[本プログラムの最上位ディレクトリの CMakeLists.txt](https://github.com/RQC-HU/dirac_caspt2/blob/main/CMakeLists.txt)の CMAKE_Fortran_FLAGS_DEBUG の値を参照してください
- 追加のオプションをつけたい場合は setup スクリプトの--flags オプションを使用してください

```sh
./setup --build --build-type=debug --flags="additional debug options" -j 4
```

## ビルドオプションの調べ方

デバッグ時のビルドオプション以外のビルドオプションはターミナルで以下のコマンドで確認するか

```sh
# Intel(R) Fortran
man ifort
# GNU Fortran
man gfortran
```

Intel(R) Fortran なら
https://jp.xlsoft.com/documents/intel/compiler/19/for_19_win_lin/index.htm

GNU Fortran なら
https://gcc.gnu.org/onlinedocs/gfortran/Invoking-GNU-Fortran.html#Invoking-GNU-Fortran

を見ればコンパイラに関する情報が得られます
