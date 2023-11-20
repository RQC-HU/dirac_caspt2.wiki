- DIRACがHartree-Fock計算でMOを算出するとき、仮想軌道は必ずしも最小のエネルギー値を算出するようには構成されません
  - したがって高精度なCASPT2計算を必要とする場合や、仮想軌道の記述が重要な計算を行う場合にはIVOプログラムを使用することを推奨します

- IVO計算に関して、CASPT2計算と比較したとき、以下のような追加の注意点があります
  - DFPCMOファイルが必要
    - このファイルはDIRACの計算で得ることができます
    - HF計算後のエネルギー固有値を持つすべての分子軌道を構成する原子軌道の係数などが記載されています
    - 一般に積分ファイルより情報が書かれているエネルギー範囲がより広いため、CASPT2と比べて追加のインプットオプションが必要です。具体的には以下の通りです
      - nvcut
        - このオプションはDFPCMOに書かれているエネルギー固有値のうち、積分ファイル内の最も高いエネルギー固有値より高いものの分子軌道数を表します
        - gerade, ungeradeで分かれている場合は、nvcutg, nvcutuというオプションでそれぞれ指定が必要で、nvcutは使用できません
      - nocc
        - このオプションは占有軌道の分子軌道数を表します
        - gerade, ungeradeで分かれている場合は、noccg, noccuというオプションでそれぞれ指定が必要で、noccは使用できません

1. DIRACで計算を行う

    例えばdyall.cv2z基底、積分に-21から10 a.u.までの分子軌道を含める場合、以下のようなインプットファイルH2O.inpを書きます
    (**GENERALと.PCMOUTという記述がDFPCMOというIVO計算に必要なファイルを得るために必要です)

    ```inp
    **DIRAC
    .TITLE
    H2O
    .WAVE FUNCTION
    .4INDEX
    **GENERAL
    .PCMOUT
    **HAMILTONIAN
    .X2C
    **WAVE FUNCTIONS
    .SCF
    **ANALYZE
    .PRIVEC
    *PRIVEC
    .VECPRI
    all
    **MOLTRA
    .ACTIVE
    energy -21 10 1.0
    **MOLECULE
    *BASIS
    .DEFAULT
     dyall.cv2z
    *END OF
    ```

    xyzファイルH2O.xyzは以下のようなものを用意すればよいでしょう  

    ```xyz
    3

    O       0.0000000000        0.0000000000        0.1173000000
    H       0.0000000000        0.7572000000       -0.4692000000
    H       0.0000000000       -0.7572000000       -0.4692000000
    ```

    DIRACを実行します  
    このとき--getオプションを用いてDIRAC-CASPT2に必要なファイルを取得します  

    ```bash
    pam --inp H2O.inp --mol H2O.xyz --get "MDCIN* MRCONEE DFPCMO"
    ```

2. IVO計算を行う

