- このプログラムは[DIRAC](https://diracprogram.org)の計算で得た積分ファイルを用いて、(IVO)-CASCI/CASPT2又は(IVO)-RASCI/RASPT2計算を行うものです
  - ベーシックな例として水分子のCASCI-CASPT2計算の方法を示します

## DIRAC-CASPT2に適したDIRAC計算を行うために

DIRAC-CASPT2プログラムはその理論の性質上、どの軌道をactive空間に含めるかが非常に重要です  
また特に重元素や大きな基底関数を使用した計算や分子の対称性が崩れた計算ではメモリを大量に占有するため、適切なMO範囲の積分ファイルを得ることが必要です  
(DIRAC-CASPT2で最もメモリを占有する処理は積分変換で、積分ファイルが複素数で書かれている場合 16(inactive+active)<sup>4</sup>+64\*secondary<sup>2</sup>\*(inactive+active)<sup>2</sup> byte 程度のメモリが必要です)  
従ってDIRAC-CASPT2計算を本格的に行う場合は、計算資源と対象の系に合わせてインプットを作成することが推奨されます。  

## 最もシンプルな例

1. DIRACで計算を行う

    例えばdyall.cv2z基底、積分に-21から10 a.u.までの分子軌道を含める場合、以下のようなインプットファイルH2O.inpを書きます  
    (このインプットファイルは、DIRAC-CASPT2に必要なファイルを得るための最低限の処理であるSCF計算と積分変換のみを行うように指定しています)  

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
    pam --inp H2O.inp --mol H2O.xyz --get "MDCIN* MRCONEE"
    ```

2. DIRAC-CASPT2で計算を行う

    基底状態のCASPT2エネルギーを求める場合  
    例えばインプットファイルactive.inpは以下のようになります  

    ```inp
    ninact
    6
    nact
    10
    nsec
    54
    nelec
    4
    nroot
    10
    selectroot
    1
    totsym
    3
    ncore
    0
    nbas
    60
    eshift
    0.0
    diracver
    22
    end
    ```

    DIRAC計算をおこなったディレクトリと同じ場所にインプットファイルがある場合、以下のようにしてDIRAC-CASPT2計算を行います  

    ```bash
    dcaspt2 -i active.inp
    ```

    dirac_caspt2.outという名前のアウトプットファイルが得られて以下のようなCASPT2エネルギーが絵得られます

    ```
    Total energy is            -76.231407520719259 a.u.
    ```
