# Calculation with GUI input generator

- It may be difficult to create an input file for this program without familiarity.
- You can easily create input files for the dirac_caspt2 program by using the [dcaspt2_input_generator](https://github.com/RQC-HU/dcaspt2_input_generator).

## How to install dcaspt2_input_generator

```bash
pip install -U dcaspt2_input_generator
```

## How to use dcaspt2_input_generator

1. Launch dcaspt2_input_generator.
2. Drag and drop the output of DIRAC or [sum_dirac_dfcoef](https://github.com/RQC-HU/sum_dirac_dfcoef) command to read the information required to create the input.
3. A table will appear with information about each kramers pair, and you need to select inactive, active, secondary, etc. according to the calculation you want to execute.
4. Save the input for IVO/CASCI/CASPT2 or IVO/RASCI/RASPT2 by selecting File → Save input or Pressing Ctrl + S.

### An example of creating an input

https://github.com/user-attachments/assets/3536386a-fb40-458c-a115-24ef8f3060ac

For more information, see [dcaspt2_input_generator Wiki](https://github.com/RQC-HU/dcaspt2_input_generator/wiki/How-to-use).

## Workflow of (IVO)/CASCI/CASPT2 calculation using dcaspt2_input_generator

> [!Information]
> To make it easier to compare with the case where dcaspt2_input_genetor is not used, we will introduce the workflow of using dcaspt2_input_generator to perform the same calculation as described in https://github.com/RQC-HU/dirac_caspt2/wiki/Calculation-of-CASCI-CASPT2.

1. Generally, it is difficult to decide which kramers pair range to include in the (IVO)/CASCI/CASPT2 calculation without prior information, so we need to perform the minimum required DIRAC calculation to run dcaspt2_input_generator.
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
    - H2O.xyz

      ```xyz
      3

      O       0.0000000000        0.0000000000        0.1173000000
      H       0.0000000000        0.7572000000       -0.4692000000
      H       0.0000000000       -0.7572000000       -0.4692000000
      ```

    - Execute DIRAC
      ```bash
      pam --inp H2O.inp --mol H2O.xyz
      ```

    H2O_H2O.out will be obtained.

>  [!Note]
>  We recommend setting the value of the .VECPRI option to all, except when the kramers pair numbers that are clearly unnecessary for the CASPT2 calculation are known.
>  If you set it to all, loading the table display will take longer, but you will be able to easily determine which kramers pairs to include in the CASPT2 calculation because you can see the detailed contributions of each kramers pair to the AO.

1. Use dcaspt2_input_generator to obtain kramers pairs information from H2O_H2O.out
    - Launch dcaspt2_input_generator
    - Select File → Open or Ctrl + O with DIRAC output and select H2O_H2O.out, or drag and drop H2O_H2O.out, and wait for the kramers pair table display to appear
      - If the display appears as shown in the screenshot below, the information has been successfully read

    ![dcaspt2_input_generator_display_example](https://github.com/RQC-HU/dirac_caspt2/assets/103017367/a1d512d1-cce4-49c2-ab9c-da3fcae581d2)

  > [!Note]
  > Even though you don't configure MOLTRA settings, it is assumed that [the default orbital range of DIRAC](https://diracprogram.org/doc/master/manual/orbital_strings.html#specification-of-orbital-strings) energy -10 20 1.0 is set.
  > The table is automatically set up to output input for a 4-electron 8-spinor CASPT2 calculation.
  > The information written in the table is as follows
  > - The symmetry of the kramers pair
  > - The numbering of the symmetry in DIRAC
  > - kramers pair energy
  > - The identifier and percentage contribution of the AO that makes up the kramers pair

  - Configure the table display to create the input for the IVO/CASCI/CASPT2 or IVO/RASCI/RASPT2 calculation that you want to execute
    - Refer to [dcaspt2_input_generator Wiki](https://github.com/RQC-HU/dcaspt2_input_generator/wiki/How-to-use)
    - You must copy the Recommended MOLTRA setting written in dcaspt2_input_generator.
      - You will use the value of the Recommended MOLTRA setting in the DIRAC/(IVO)/CASCI/CASPT2 calculation later.
      - If the Recommended MOLTRA setting is written on two lines for E1g and E1u, set E1g on the first line and E1u on the second line in the MOLTRA .ACTIVE setting of the DIRAC input.
    - If you add a -20.575 a.u. orbital to the CAS(4,10) calculation, the display should look like this.

    ![image](https://github.com/RQC-HU/dirac_caspt2/assets/103017367/99b09997-38bb-443b-a32a-f12f0918e7b9)

  - Save the input for IVO/CASCI/CASPT2 calculation by selecting File → Save input or Pressing Ctrl + S.
    - Save the input file as H2O.caspt2.inp.
> [!Note]
> Starting with dcapst2_input_generator v0.8, it prioritizes generating inputs integrated into the [DIRAC](https://diracprogram.org) code. It generates inputs that perform all IVO, CASCI, and CASPT2 calculations. Please comment out or remove any unnecessary calculations.
1. Recalculate DIRAC with the following inputs and obtain the 1,2 electron integrals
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
      1..35  # Recommended MOLTRA setting written in dcaspt2_input_generator
      **MOLECULE
      *BASIS
      .DEFAULT
      dyall.cv2z
      *END OF
      ```
    - H2O.xyz

      ```xyz
      3

      O       0.0000000000        0.0000000000        0.1173000000
      H       0.0000000000        0.7572000000       -0.4692000000
      H       0.0000000000       -0.7572000000       -0.4692000000
      ```

    - Execute DIRAC
      ```bash
      pam --inp H2O.inp --mol H2O.xyz --get "MDCIN* MRCONNE"
      ```

> [!Note]
> If you want to execute the IVO program, you need to enable the [DIRAC.PCMOUT option](https://www.diracprogram.org/doc/master/manual/general.html#pcmout) and obtain the DFPCMO by executing pam --inp H2O.inp --mol H2O.xyz --get "MDCIN* MRCONEE DFPCMO" and then execute the IVO program.
> For more information about the IVO program, see [the IVO page on the Wiki](https://github.com/RQC-HU/dirac_caspt2/wiki/Calculation-with-IVO).

2. Execute the CASCI/CASPT2 calculation

- Execute the CASCI/CASPT2 calculation with the following command.
```bash
dcaspt2 -i H2O.caspt2.inp
```

- If the calculation is successful, "NORMAL END OF dirac-caspt2 CALCULATION" will be displayed.
  - The result of the calculation will be saved in dirac_caspt2.out.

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

- You can check the CASPT2 energy as follows.

```bash
$ cat dirac_caspt2.out | grep "Total energy is"
Total energy is            -76.231407520719259 a.u.
```
