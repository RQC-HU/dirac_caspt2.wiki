# 環境構築について

- relqc01のマシンにおいては[野田](https://github.com/kohei-noda-qcrg)がcmakeおよびDIRAC(19.0,21.1,22.0)の環境を用意しています
- 以下の記述を\$HOME/.bashrc に追記するとマシンログイン時に新しいバージョンのcmake,gitが使えます

\$HOME/.bashrc

```bash
module use --append "/home/noda/modulefiles" # Add Noda's modules
module purge            # deactivate all modules
module load cmake       # Load default cmake
```

## 用意したDIRACの使い方

#### はじめの一回だけ行う手順
- \$HOME/.bashrcにmodule use --append "/home/noda/modulefiles"を記述します
- source \$HOME/.bashrc で.bashrcを読み込みなおします

#### 毎回行う手順
- module load DIRAC/19.0 などと入力するとpamコマンドが使えるようになります
  - loadできるソフト一覧はmodule availで確認できます
  - DIRACのmoduleはDIRACを使うときだけ一時的にmodule loadすることをお勧めします
  - 従ってDIRACを実行する際は実行用のシェルスクリプト内でmodule loadすることを推奨します

  ```sh
  #!/bin/sh

  module load DIRAC/21.1 # Load DIRAC 21.1

  MOLECULE=H2O
  INPFILE=${MOLECULE}.inp
  MOLFILE=${MOLECULE}.xyz
  LOGFILE=${MOLECULE}.log
  NPROCS=8
  pam --mpi=$NPROCS --get="MRCONEE MDCIN*" '--keep_scratch' --mol=${MOLFILE} --inp=${INPFILE} --noarch &> $LOGFILE
  ```

- モジュールの読み込みを解除したいときは module unload 解除したいモジュールの名前 を実行します
