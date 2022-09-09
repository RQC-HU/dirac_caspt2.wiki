# テストの作成方法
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
  [以下の手順を行った動画はこちらを見てください](https://user-images.githubusercontent.com/103017367/189078083-5e0e7d4b-613d-4f1e-8489-2af685f23b80.mp4)  
  1.1 test/unit_testの下にテスト用ディレクトリを作成する(以下作成したディレクトリをuppercaseとして説明します)  
  1.2 uppercaseディレクトリ下に[test_*.pyまたは*_test.pyのルールで、他のテストファイルと被らない名前のpythonファイルを作成する](https://docs.pytest.org/en/7.1.x/getting-started.html#run-multiple-tests)  
  1.3 他の単体テストのスクリプトを参照しながらpythonファイルを編集する  
  1.4 uppercaseディレクトリ下に任意のFortranファイルを作成する  
  1.5 Fortranファイルに単体テストのロジックを記述する(他の単体テストのFortranファイルを参考にしてください)  
  1.6 uppercaseディレクトリ下に.gitignore及びCMakeLists.txtを作成する(CMakeLists.txtはFortranファイルをビルドするのに、.gitignoreは余計なファイルをgit管理下に置かないようにするために必要です)  
  1.7 他の単体テストの.gitignore,CMakeLists.txtを参考にしてファイルを編集する(.gitignoreはテスト実行時にできるファイルがgitの管理下にならないように設定してください)  
  1.8 test/unit_test/CMakeLists.txt にadd_subdirectory(test_add)を追加する(test_addは作成したディレクトリ名に読み替えてください)  
  1.9 本プログラムの最上位ディレクトリに戻ってビルドした後テストを実行して、追加した単体テストが実行されるか確認する  

2. プログラム全体を実行するテストの場合  
  [以下の手順を行った動画はこちらを見てください](https://user-images.githubusercontent.com/103017367/189284221-64411391-4617-4595-a467-b00b34a452ab.mp4)  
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
