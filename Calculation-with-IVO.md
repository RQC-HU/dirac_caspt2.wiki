# When you should use IVO program?

- Virtual orbitals often consist of physically meaningless orbitals when you calculate MO by using the DIRAC Hartree-Fock (HF) calculation.
  - Therefore, we recommend that you use the IVO program if you want to do a high accuracy calculation or a calculation in which virtual orbitals are important.

## Attentions when you want to use the IVO program.

- A DFPCMO file is required.
  - It can be obtained by DIRAC calculation with [the .PCMOUT option](https://diracprogram.org/doc/release-23/manual/general.html#pcmout)
  - HF計算後のエネルギー固有値を持つすべての分子軌道を構成する原子軌道の係数などが記載されています
- An IVO input requires following additional options compared to a CASPT2 input.
  - nvcut
  - nocc


## IVO計算の具体例 (H<sub>2</sub>O)

1. Do a DIRAC calculation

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
    このとき--getオプションを用いてIVOに必要なファイルを取得します  

    ```bash
    pam --inp H2O.inp --mol H2O.xyz --get "MDCIN* MRCONEE DFPCMO"
    ```

2. IVO計算に必要なインプットのオプションの数値を計算する

    DIRACを実行して得られたアウトプット(このチュートリアルの例だとH2O_H2O.out)のHF計算後に得られる  
    Eigenvaluesというセクションの出力と、DIRACインプットのMOLTRAセクションを見るとオプションの数値を割り出すことができます

    Eigenvaluesの出力
    ```out
                                    Eigenvalues
                                    -----------


    * Fermion symmetry E1
    * Closed shell, f = 1.0000
    -20.57500754273  ( 2)       -1.35172922939  ( 2)       -0.71498912659  ( 2)       -0.58119064918  ( 2)       -0.50652470586  ( 2)
    * Virtual eigenvalues, f = 0.0000
        0.12525462441  ( 2)        0.17612481281  ( 2)        0.46977812299  ( 2)        0.49282079306  ( 2)        0.57491000440  ( 2)
        0.58209044380  ( 2)        0.72423736575  ( 2)        0.97554667261  ( 2)        1.07928357170  ( 2)        1.08469378960  ( 2)
        1.21156563991  ( 2)        1.40251793839  ( 2)        1.53675468132  ( 2)        1.54751376936  ( 2)        1.81141432192  ( 2)
        1.90171844237  ( 2)        2.63508749104  ( 2)        2.65687044685  ( 2)        2.75223448746  ( 2)        3.20842976524  ( 2)
        3.23448391408  ( 2)        3.35078432406  ( 2)        3.76427935481  ( 2)        4.19569893573  ( 2)        5.22135505596  ( 2)
        6.00805748934  ( 2)        6.04778937084  ( 2)        9.21699232841  ( 2)        9.26352940970  ( 2)        9.35582919086  ( 2)
        22.14166797116  ( 2)       25.90929699167  ( 2)       25.91883181292  ( 2)       33.60701904118  ( 2)       33.66971511412  ( 2)
        33.74804236016  ( 2)       86.86350449127  ( 2)      151.87963183828  ( 2)      152.20644225041  ( 2)      152.25499148390  ( 2)
    156.77073309599  ( 2)      156.77777968817  ( 2)      311.81506155511  ( 2)     1135.43611542724  ( 2)     4467.59310146718  ( 2)
    19534.72031201707  ( 2)
    ````

    MOLTRAセクション
    ```inp
    **MOLTRA
    .ACTIVE
    energy -21 10 1.0
    ```

    今回はFermion symmetryがE1なので、gerade,ungeradeで分ける必要はありません  
    従って、nvcutおよびnoccの値を考える必要があります

    - nocc

        EigenvaluesのすべてのClosed shellの数を設定します   
        nocc=5となります

    - nvcut

        EigenvaluesのVirtual eigenvaluesのうち、MOLTRAセクションに含まれていない分子軌道の数を設定します 
        アウトプットのVirtual eigenvaluesは合計で46個ありますが、今回は-21から10 a.u.までの分子軌道を含めるので、9.35582919086 a.u.までの分子軌道はnvcutには含まれません  
        従って、9.35582919086 a.u.以降の分子軌道の数を数え上げると、nvcut=16となります

    またnactやnsecなどのオプションは以下のように決めます

    - ninact

        IVO計算では0に設定することを推奨します

    - nact

        EigenvaluesのClosed shellのうち、MOLTRAセクションに含まれているスピノールの数を設定します  
        今回はすべてのスピノールが含まれているので、nact=10となります

    - nsec

        EigenvaluesのVirtual eigenvaluesのうち、MOLTRAセクションに含まれているスピノールの数を設定します  
        今回は9.35582919086 a.u.までの30個の分子軌道が含まれているので、nsec=60となります

    従ってIVOのインプットファイルは以下のようになります

    ```inp
    ninact
    0
    nact
    10
    nsec
    60
    nelec
    10
    ncore
    0
    nocc
    5
    nvcut
    16
    diracver
    21
    nbas
    70
    nroot
    1
    selectroot
    1
    totsym
    3
    end
    ```

3. IVO計算を行う

    - IVO計算を行うにはdcaspt2コマンドに--ivoオプションを渡します
    - IVO計算後の新しいDFPCMOファイルはDFPCMONEWという名前で出力されるため、--getオプションを用いて取得します

        ```bash
        dcaspt2 --ivo --inp active.ivo.inp --get "DFPCMONEW"
        ```
