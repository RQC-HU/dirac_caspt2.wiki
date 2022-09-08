# Welcome to the dirac_caspt2 wiki for developers!
- このWikiは本プログラムの開発者向けに書かれたものです

## テストについて

- 新機能作成時は[単体テスト](https://ja.wikipedia.org/wiki/%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88)を書いて小さい機能単位で細かくテストするような開発スタイルをお勧めします。単体テストのやり方については[このプロジェクトの単体テストのディレクトリ](https://github.com/kohei-noda-qcrg/dirac_caspt2/tree/main/test/unit_test)や[単体テストのチュートリアル的記事](https://qiita.com/5t111111/items/babb143562bae449150a)を参照したり、[単体テストについて検索](https://www.google.com/search?q=%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88)して学ぶことをお勧めします

- このプロジェクトでは、以下の手順でCASPT2エネルギーに一定以上の誤差があるかどうかのテストおよび単体テストの実行ができます。誤差は±10<sup>-7</sup> a.u.まで許しています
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

### テストの作成方法
- 新しいテスト作成する場合は、以下の手順に従ってください
- ディレクトリを指定する場合、本プログラムの最上位ディレクトリ(srcディレクトリやtestディレクトリの1階層上)から見た場所を記載します。各自読み替えてください
- pythonスクリプトを書く際、テストに便利な関数をtest/module_testing.pyに用意してあるので、テストスクリプトをシンプルにするためにもそれらをimportして使ってください

  例)
  ```python
  from module_testing import (
    create_test_command,
    run_test,
    check_test_returncode,
    delete_scratch_files,
    get_stripped_string_from_output_file,
    is_binary_file_exist,
  )
  ```

1. 単体テストをかく場合  
  1.1 test/unit_testの下にテスト用ディレクトリを作成する(以下作成したディレクトリをtest_addとして説明します)  
  1.2 test_addディレクトリ下に[test_*.pyまたは*_test.pyのルールで、他のテストファイルと被らない名前のpythonファイルを作成する](https://docs.pytest.org/en/7.1.x/getting-started.html#run-multiple-tests)  
  1.3 他の単体テストのスクリプトを参照しながらpythonファイルを編集する  
  1.4 test_addディレクトリ下に任意のFortranファイルを作成する  
  1.5 Fortranファイルに単体テストのロジックを記述する(他の単体テストのFortranファイルを参考にしてください)  
  1.6 test_addディレクトリ下に.gitignore及びCMakeLists.txtを作成する  
  1.7 他の単体テストの.gitignore,CMakeLists.txtを参考にしてファイルを編集する(.gitignoreはテスト実行時にできるファイルがgitの管理下にならないように設定してください)  
  1.8 test/unit_test/CMakeLists.txt にadd_subdirectory(test_add)を追加する(test_addは作成したディレクトリ名に読み替えてください)  
  1.9 本プログラムの最上位ディレクトリに戻ってビルドした後テストを実行して、追加した単体テストが実行されるか確認する  

2. プログラム全体を実行するテストの場合
  2.1 事前にテストに用いるDIRACの1,2電子積分ファイル、インプット、アウトプット、実行スクリプトを用意する 
  2.2 開発用の短い(最大実行時間3秒程度)テストの場合はtest/dev、それ以外はtestディレクトリの下にテスト用ディレクトリを作成する(以下作成したディレクトリをc4_ch4として説明します)  
  2.3 c4_ch4ディレクトリ下にdirac_dataディレクトリを作成する  
  2.4 c4_ch4/dirac_dataディレクトリにDIRACのインプット、アウトプット、実行スクリプトを配置する(後から利用者がどういうDIRACのインプットを使ったか参照するために配置します)  
  2.5 c4_ch4ディレクトリ下に[test_*.pyまたは*_test.pyのルールで、他のテストファイルと被らない名前のpythonファイルを作成する](https://docs.pytest.org/en/7.1.x/getting-started.html#run-multiple-tests)  
  2.6 他のテストのスクリプトを参照しながらpythonファイルを編集する  
  2.7 c4_ch4ディレクトリ下に.gitignoreを作成する  
  2.8 .gitignoreを以下のように編集する(他にgitの管理下に加えたいファイルがあれば`!加えたいファイル`の形式で.gitignoreに追加してください)

    ```.gitignore
    *
    !dirac_data
    !dirac_data/**
    !.gitignore
    !active.inp
    !MDCINT
    !MDCINX*
    !MRCONEE
    !reference*out
    !test*py
    ```
  2.9 本プログラムの最上位ディレクトリに戻ってビルドした後テストを実行して、追加した単体テストが実行されるか確認する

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
