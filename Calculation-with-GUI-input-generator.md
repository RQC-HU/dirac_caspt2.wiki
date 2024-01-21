- [dcaspt2_input_generator](https://github.com/RQC-HU/dcaspt2_input_generator)を使用すると、dirac_caspt2プログラムのインプットを比較的簡単に作成することができます

## dcaspt2_input_generatorのインストール方法

```bash
pip install -U dcaspt2_input_generator
```

## dcaspt2_input_generatorの使用方法

1. DIRACのアウトプットか、[sum_dirac_dfcoef](https://github.com/RQC-HU/sum_dirac_dfcoef)コマンドのアウトプットファイルをドラッグ＆ドロップして、インプット作成に必要な情報を読み取ります
2. テーブル表示で各MOの情報が現れるので、行いたい計算に合わせてinactive,active,secondary等を選択します
3. File → Save inputからCASCI/CASPT2 or RASCI/RASPT2用のインプットを保存します。IVO用のインプットは\$HOME/.dcaspt2_input_generator/active.ivo.inp に自動保存されています

### インプット作成の作業の一例  

https://github.com/RQC-HU/dcaspt2_input_generator/assets/103017367/f598669f-7547-4892-95ec-fb0d41e664d5

より詳しい説明は[dcaspt2_input_generatorのWiki](https://github.com/RQC-HU/dcaspt2_input_generator/wiki/How-to-use)を参照してください

## dcaspt2_input_generatorを活用した(IVO)/CASCI/CASPT2計算のワークフロー

- dcaspt2_input_genetorを使わない場合と比較しやすくするために、https://github.com/RQC-HU/dirac_caspt2/wiki/Basic-calculation-instruction-(H2O)と同じ計算を> dcaspt2_input_generatorを使って行う場合のワークフローを紹介します

1. 一般に、事前情報なしにどのMO範囲を(IVO)/CASCI/CASPT2計算に含めるかを決めることは難しいので、dcaspt2_input_generatorを動作させるために最低限必要なDIRACの計算を行います
    - H2O.inp

      ```inp
      **DIRAC
      .TITLE
      H2O
      .WAVE FUNCTION
      .ANALYZE
      **HAMILTONIAN
      .X2C
      **WAVE FUNCTIONS
      .SCF
      **MOLTRA
      **ANALYZE
      .PRIVEC
      *PRIVEC
      .VECPRI
      all
      **MOLECULE
      *BASIS
      .DEFAULT
       dyall.cv2z
      *END OF
      ```
    - xyz file

      ```H2O.xyz
      3

      O       0.0000000000        0.0000000000        0.1173000000
      H       0.0000000000        0.7572000000       -0.4692000000
      H       0.0000000000       -0.7572000000       -0.4692000000
      ```

    - DIRACを実行します
      ```bash
      pam --inp H2O.inp --mol H2O.xyz
      ```

    H2O_H2O.outが得られます

>  [!Note]
>  .VECPRIオプションの値は、明らかにCASPT2計算に不必要なMOの番号が分かっている場合を除いてallに設定しておくことをお勧めします  
>  allに設定しておくと、テーブル表示の読み込み時間は長くなりますが、各MOごとのAOの詳細な寄与が分かるため、CASPT2計算に含めるMOを決めやすくなります

2. dcaspt2_input_generatorを使ってH2O_H2O.outからMOの情報を得る

    - [dcaspt2_input_generatorのREADME](https://github.com/RQC-HU/dcaspt2_input_generator?tab=readme-ov-file#usage)を参考に、dcaspt2_input_generatorを起動します
    - File → Open with DIRAC output からH2O_H2O.outを選択するか、H2O_H2O.outをドラッグ&ドロップしてMOのテーブル表示が現れるまで待ちます
      - 以下のスクリーンショットのような表示が出てくれば情報の読み込みに成功しています

    ![image](https://github.com/RQC-HU/dirac_caspt2/assets/103017367/a1d512d1-cce4-49c2-ab9c-da3fcae581d2)

  > [!Note]
  > MOLTRAの設定をしていない限り[DIRACのデフォルトのorbital範囲](https://diracprogram.org/doc/master/manual/orbital_strings.html#specification-of-orbital-strings)である energy -10 20 1.0 が設定されていると判断されます  
  > またテーブルは自動的に4電子8spinorのCASPT2計算用のインプットを出力するための設定になっています  
  > テーブルに書かれている情報は以下の通りです
  > - 1列目がMOの対称性
  > - 2列目がDIRACでの対称性ごとのナンバリング
  > - 3列目がMOエネルギー
  > - 4列目以降がMOを構成するAOの識別子とその寄与のパーセント表示

  - [dcaspt2_input_generatorのWiki](https://github.com/RQC-HU/dcaspt2_input_generator/wiki/How-to-use)を参考にして、計算したいCASCI/CASPT2 or RASCI/RASPT2のテーブル表示を作成します
    - このときのRecoomended MOLTRA settingの値を本番のDIRAC/(IVO)/CASCI/CASPT2計算に使用します
      - 今回の設定だと E1 1..35 と書かれているのでMOLTRAの設定に1..35を設定すればよいです
      - E1gとE1uの2行にわたってRecommended MOLTRA settingがある場合は、MOLTRA .ACTIVEの設定の1行目にE1g、2行目にE1uの設定を行ってください
    - CAS(4,10)で、デフォルト設定から-20.575 a.u.の軌道を追加した場合、以下のような表示になっているはずです
    

    ![image](https://github.com/RQC-HU/dirac_caspt2/assets/103017367/99b09997-38bb-443b-a32a-f12f0918e7b9)

  - インプットをFile → Save input file から保存します
    - 今回はH2O.caspt2.inpとして保存したものとします
    - IVOのインプットも欲しい場合は\$HOME/.dcapst2_input_generator/active.ivo.inpに自動作成されているので cpコマンド等を使ってファイルを取得して下さい

3. DIRACを再実行して、1,2電子積分を得る

    - H2O.inp
      ```inp
      **DIRAC
      .TITLE
      H2O
      .WAVE FUNCTION
      .4INDEX
      **HAMILTONIAN
      .X2C
      **WAVE FUNCTIONS
      .SCF
      **MOLTRA
      .ACTIVE
      1..35
      **MOLECULE
      *BASIS
      .DEFAULT
      dyall.cv2z
      *END OF
      ```
    - xyz file

      ```H2O.xyz
      3

      O       0.0000000000        0.0000000000        0.1173000000
      H       0.0000000000        0.7572000000       -0.4692000000
      H       0.0000000000       -0.7572000000       -0.4692000000
      ```

    - DIRACを実行します
      ```bash
      pam --inp H2O.inp --mol H2O.xyz --get "MDCIN* MRCONNE"
      ```

> [!Note]
> IVO計算がしたい場合は
> [DIRACの.PCMOUTオプション](https://www.diracprogram.org/doc/master/manual/general.html#pcmout)を有効にしたうえで  
> pam --inp H2O.inp --mol H2O.xyz --get "MDCIN* MRCONEE DFPCMO" を実行してDFPCMOを得たうえでIVO計算を行ってください  
> IVO計算の詳細は[WikiのIVOに関するページ](https://github.com/RQC-HU/dirac_caspt2/wiki/Calculation-with-IVO)を参照して下さい

4. CASCI/CASPT2計算を行います

- 以下のコマンドでCASCI/CASPT2計算を実行します
```bash
dcaspt2 -i H2O.caspt2.inp
```

- 最後にNORMAL END OF dirac-caspt2 CALCULATION と表示されれば計算がエラーなしで終わったことを表します
  - dirac_capst2.outに計算結果が保存されます
```bash
$ ~/develop/dirac_caspt2/bin/dcaspt2 -i H2O.caspt2.inp
Script path :  /home/noda/develop/dirac_caspt2/bin/dcaspt2
Command submitted directory :  /home/noda/test/instruction/gui/caspt2
Scratch directory : /home/noda/dcaspt2_scratch/H2O.caspt2_2024-01-21_22-01-46_ae4mox8x
log : Copied 1-2 integral files to the scratch directory
Created command :  /home/noda/develop/dirac_caspt2/bin/r4dcascicoexe &&  /home/noda/develop/dirac_caspt2/bin/r4dcaspt2ocoexe

================= Standard error =================

================= Calculation finished ================
User Command : /home/noda/develop/dirac_caspt2/bin/dcaspt2 -i H2O.caspt2.inp
Auto-created Command :  /home/noda/develop/dirac_caspt2/bin/r4dcascicoexe &&  /home/noda/develop/dirac_caspt2/bin/r4dcaspt2ocoexe
Scratch directory : /home/noda/dcaspt2_scratch/H2O.caspt2_2024-01-21_22-01-46_ae4mox8x
Output file : /home/noda/test/instruction/gui/caspt2/dirac_caspt2.out
Calculation started at : 2024-01-21 22:01:46
Calculation finished at : 2024-01-21 22:01:50
Elapsed time (sec) : 4.5259 sec
Elapsed time : 0 day 0 hour 0 min 4 sec 525920 millisecond
NORMAL END OF dirac-caspt2 CALCULATION
```
以下のようなCASPT2エネルギーが得られます
```out
Total energy is            -76.231407520719259 a.u.
```