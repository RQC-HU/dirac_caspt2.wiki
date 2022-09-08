# Welcome to the dirac_caspt2 wiki for developers!
- このWikiは本プログラムの開発者向けに書かれたものです

## テストについて

- 新機能作成時は[単体テスト](https://ja.wikipedia.org/wiki/%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88)を書いて小さい機能単位で細かくテストするような開発スタイルをお勧めします。単体テストのやり方については[このプロジェクトの単体テストのディレクトリ](https://github.com/kohei-noda-qcrg/dirac_caspt2/tree/main/test/unit_test)や[単体テストのチュートリアル的記事](https://qiita.com/5t111111/items/babb143562bae449150a)を参照したり、[単体テストについて検索](https://www.google.com/search?q=%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88)して学ぶことをお勧めします

- このプロジェクトでは、以下の手順でCASPT2エネルギーに一定以上の誤差があるかどうかのテストおよび単体テストの実行ができます。誤差は10<sup>-8</sup> a.u.まで許しています
  - 実行するにはpytestをpython -m pip install pytestにより導入する必要があります
  - pytestを導入したら

  ```sh
  pytest --dev
  ```

を実行すれば自動的にテストが開始されます(上記の例では開発用テストマーカー--devをつけています)

- 実行したくないテストがある場合は[--ignore=path/to/ignoreで指定してください、/path/to/ignore以下のテストが無視されます](https://docs.pytest.org/en/7.1.x/example/pythoncollection.html#:~:text=The%20--ignore-glob%20option%20allows%20to%20ignore%20test%20file,deselected%20during%20collection%20by%20passing%20the%20--deselect%3Ditem%20option.)
- テストは軽い順に@pytest.mark.dev、マーカーなし、@pytest.mark.slowというマーカーで指定されています
- pytestに引数をつけると、走らせるテストの制御ができます。引数は以下の通りです

> (引数について)
> 実装中は--devでテストを使って効率的にテストと開発のループを行い
> pull request前などのときに、引数なしのテストや--allのテストをローカルでする
> 等といった開発のやり方をお勧めしますが、実装のやり方は個々人に任せます
> ( GitHub上では[Github Actions](https://github.co.jp/features/actions)を用いて
> mainブランチ以外へのpush時に引数なし、
> pull request時に--onlyslow、
> mainブランチへのpush時に(pull requestのマージ含)--all
> を使ってテストを行うようにしています )

```sh
# @pytest.mark.devがついているテストのみ実行
pytest --dev
# マーカーなしのテストと@pytest.mark.devがついているテストのみ実行
pytest
# すべてのテストを実行
pytest --all
# @pytest.mark.slowがついているテストのみ実行
pytest --onlyslow
```

- mpiifortやmpif90,mpifortなどの並列コンパイラでかつビルド時に-DMPI=onオプションを有効にした場合、MPI並列用テストを行うことを推奨します。コマンドは以下の通りです

  ```sh
  pytest --dev --parallel=4
  ```

- [Github Actions](https://github.co.jp/features/actions)について、このサービスを使うことで月50時間まではアップロード(push)された\*.f90,\*.F90,\*.cmake,CMakeLists.txt,\*.py,Github Actions用ファイルのいずれかが変更されたコミットに対して自動テストが走るようにし、意識しなくてもテストされている状態を作っています([.github/workflows/ci.ymlにGithub Actions用設定があります](https://github.com/kohei-noda-qcrg/dirac_caspt2/blob/main/.github/workflows/ci.yml))

## ビルドについて

- ビルドには[CMake](https://cmake.org/)を用います
  - デフォルトのビルドの設定や、ビルドオプションの書き分け処理などは[このプロジェクトのルートディレクトリのCMakeLists.txt](https://github.com/kohei-noda-qcrg/dirac_caspt2/blob/main/CMakeLists.txt)に書きます
  - 設定を追加したい場合は[公式ドキュメント](https://cmake.org/cmake/help/v3.7/)が正確でかなりわかりやすいので、"cmake やりたいこと"で検索してオプション名を見つけてから公式ドキュメントをみて追加することをお勧めします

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

## 環境構築について

- relqc01のマシンにおいては[野田](https://github.com/kohei-noda-qcrg)がcmake、gitおよびDIRAC(19.0,21.1,22.0)の環境を用意しています
- 以下の記述を\$HOME/.bashrc に追記するとマシンログイン時に新しいバージョンのcmake,gitが使えます

\$HOME/.bashrc

```bash
module use --append "/home/noda/modulefiles" # Add Noda's modules
module purge            # deactivate all modules
module load cmake       # Load default cmake
module load git         # Load git
source "/home/noda/.config/git/.git-completion.bash" # Activate completions of the git command
##############################
# Git prompt
##############################
source "/home/noda/.config/git/git-prompt.sh" # This script allows you to see repository status in your prompt
export GIT_PS1_SHOWDIRTYSTATE=1 # cf. https://github.com/git/git/blob/e8005e4871f130c4e402ddca2032c111252f070a/contrib/completion/git-prompt.sh#L38-L42
export PS1='\[\033[01;32m\]\u@\h\[\033[01;34m\] \w\[\033[01;33m\]$(__git_ps1)\[\033[01;34m\] \$\[\033[00m\] ' # Change the prompt of your shell
```

### 用意したDIRACの使い方

- \$HOME/.bashrcにmodule use --append "/home/noda/modulefiles"を記述します
- module load DIRAC/19.0 などと入力するとpam-diracコマンドが使えるようになります
  - loadできるソフト一覧はmodule availで確認できます
  - DIRACのmoduleはDIRACを使うときだけ一時的にmodule loadすることをお勧めします
  - 従ってDIRACを実行する際は実行用のシェルスクリプト内でmodule loadすることを推奨します

  ```sh
  #!/bin/sh

  module load dirac/21.1 # Load DIRAC 21.1

  MOLECULE=H2O
  INPFILE=${MOLECULE}.inp
  MOLFILE=${MOLECULE}.xyz
  LOGFILE=${MOLECULE}.log
  NPROCS=8
  $PAM --mpi=$NPROCS --get="MRCONEE MDCIN*" '--keep_scratch' --mol=${MOLFILE} --inp=${INPFILE} --noarch &> $LOGFILE
  ```

- モジュールの読み込みを解除したいときは module unload 解除したいモジュールの名前 を実行します
