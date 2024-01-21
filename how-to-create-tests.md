# テストの作成方法
- 新しいテスト作成する場合は、以下の手順に従ってください
- ディレクトリを指定する場合、本プログラムの最上位ディレクトリ(srcディレクトリやtestディレクトリの1階層上)から見た場所を記載します。各自読み替えてください
- pythonスクリプトを書く際、テストに便利な関数を[test/module_testing.py](https://github.com/RQC-HU/dirac_caspt2/blob/main/test/module_testing.py)に用意してあるので、テストスクリプトをシンプルにするためにもそれらをimportして使ってください

1. [tools/dcaspt2_test_generator](https://github.com/RQC-HU/dirac_caspt2/blob/main/tools/dcaspt2_test_generator) を実行してテストを作成します
   - インタラクティブCLIツールが立ち上がり、いくつかの質問に答えるとテストが自動的に作成されます
     - ただし単体テストはテストする内容によって作業が異なるのでテストテンプレートが自動的に作成されます
2. dcaspt2_test_generatorの実行後、本プログラムの最上位ディレクトリに移動し、ビルドした後テストを実行して、追加したテストが実行され、テストが通るか確認します  
