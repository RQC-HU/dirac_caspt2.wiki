# テストについて

## テスト作成のすゝめ
新機能作成時は[単体テスト](https://ja.wikipedia.org/wiki/%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88)を書いて小さい機能単位で細かくテストするような開発スタイルをお勧めします。  
単体テストのやり方については[このプロジェクトの単体テストのディレクトリ](https://github.com/kohei-noda-qcrg/dirac_caspt2/tree/main/test/unit_test)や[単体テストのチュートリアル的記事](https://qiita.com/5t111111/items/babb143562bae449150a)を参照したり、  
[単体テストについて検索](https://www.google.com/search?q=%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88)して学ぶことをお勧めします

## このプロジェクトで実行されているテスト
- このプロジェクトでは、CASPT2エネルギーに一定以上の誤差があるかどうかのテストをしています。誤差は±10<sup>-7</sup> a.u.まで許しています
- 新しい機能については、機能レベルの単体テストも作成しています

## テストの実行方法

### 初回時のみ
  - 実行するにはpytestをインストールする必要があります
  - pytestのインストールコマンドは以下の通りです(ただしpython 3.6以上が必要です)
  ```sh
  python -m pip install pytest
  ```

### テストの実行
  - pytestを導入したら

  ```sh
  pytest --dev
  ```
を実行すれば自動的にテストが開始されます

### マーカー
本プロジェクトではテストの実行時間に応じてマーカーをつけて無駄に長いテストを実行しないようにしています  


- 実行したくないテストがある場合は[--ignore=path/to/ignoreで指定してください、/path/to/ignore以下のテストが無視されます](https://docs.pytest.org/en/7.1.x/example/pythoncollection.html#:~:text=The%20--ignore-glob%20option%20allows%20to%20ignore%20test%20file,deselected%20during%20collection%20by%20passing%20the%20--deselect%3Ditem%20option.)
- テストは軽い順に@pytest.mark.dev、マーカーなし、@pytest.mark.slowonlyというマーカーで指定されています
- pytestに引数をつけると、走らせるテストの制御ができます。引数は以下の通りです

> ※引数について  
> 実装中は--devでテストを使って効率的にテストと開発のループを行い  
> pull request前などのときに、引数なしのテストや--allのテストをローカルでする  
> 等といった開発のやり方をお勧めしますが、実装のやり方は個々人に任せます  
>
> GitHub上では[Github Actions](https://github.co.jp/features/actions)を用いて  
> - mainブランチ以外へのpush時に引数なし、  
> - pull request時に--slowonly、  
> - mainブランチへのpush時に--all  
> を使ってテストを行うようにしています

```sh
# @pytest.mark.devがついているテストのみ実行
pytest --dev
# マーカーなしのテストと@pytest.mark.devがついているテストのみ実行
pytest
# すべてのテストを実行
pytest --all
# @pytest.mark.slowonlyがついているテストのみ実行
pytest --slowonly
```

- mpiifortやmpif90,mpifortなどの並列コンパイラでかつビルド時に-DMPI=onオプションを有効にした場合、MPI並列用テストを行うことを推奨します。コマンドは以下の通りです

  ```sh
  pytest --dev --parallel=4
  ```

- [Github Actions](https://github.co.jp/features/actions)について、このサービスを使うことで月50時間まではアップロード(push)された\*.f90,\*.F90,\*.cmake,CMakeLists.txt,\*.py,Github Actions用ファイルのいずれかが変更されたコミットに対して自動テストが走るようにし、意識しなくてもテストされている状態を作っています([.github/workflows/ci.ymlにGithub Actions用設定があります](https://github.com/kohei-noda-qcrg/dirac_caspt2/blob/main/.github/workflows/ci.yml))