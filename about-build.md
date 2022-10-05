# ビルドについて

- ビルドには[CMake](https://cmake.org/)を用います
  - デフォルトのビルドの設定や、ビルドオプションの書き分け処理などは  
    [本プログラムの最上位ディレクトリ(srcディレクトリやtestディレクトリの1階層上)のCMakeLists.txt](https://github.com/kohei-noda-qcrg/dirac_caspt2/blob/main/CMakeLists.txt)に書きます
  - 設定を追加したい場合は[公式ドキュメント](https://cmake.org/cmake/help/v3.7/)が正確でかなりわかりやすいので  
    "cmake やりたいこと"で検索してオプション名を見つけてから公式ドキュメントをみて追加することをお勧めします
- **ビルドコマンドは本プログラムの最上位ディレクトリ(srcディレクトリやtestディレクトリの1階層上)で実行する必要があります!!!**
- ビルドオプションを変えるときは前のビルドを行ったディレクトリをディレクトリごと消してからビルドしてください

  例えば以下のようにするとビルドオプションを再指定してからビルドされます

  ```sh
  # Remove build dir
  rm -r build
  # Reconfigure and rebuild and run test
  FC=mpiifort cmake -DMPI=on -DOPENMP=on -B build && cmake --build build && pytest --parallel=4
  ```

- ビルドオプションは変えないもののビルド自体は最初からやり直したい場合は --clean-first オプションをつけると最初からビルドをやり直せます

  ```sh
  cmake --build build --clean-first
  ```

## デバッグ時のオプション

FFLAGS="デバッグオプション"をつけるとデフォルトのオプションに追加のオプションをつけてビルドできます
```
FC=mpiifort FFLAGS="デバッグオプション" cmake -DMPI=on -DOPENMP=on -B build && cmake --build build && pytest --parallel=4
```
以下のオプションを使うと良いと思います  
- Intel(R) Fortran

```
FFLAGS="-check -traceback -debug extended -debug-parameters -warn"
```

- GNU Fortran

```
FFLAGS="-Wall -Wextra -Wimplicit-interface -fPIC -fmax-errors=1 -g -fcheck=all -fbacktrace"
```


## その他のビルドオプション

デバッグ時のビルドオプション以外のビルドオプションはターミナルで以下のコマンドで確認するか

```sh
# Intel(R) Fortran
man ifort
# GNU Fortran
man gfortran
```

Intel(R) Fortranなら
https://jp.xlsoft.com/documents/intel/compiler/19/for_19_win_lin/index.htm

GNU Fortranなら
https://gcc.gnu.org/onlinedocs/gfortran/Invoking-GNU-Fortran.html#Invoking-GNU-Fortran

を見ればコンパイラに関する情報が得られる