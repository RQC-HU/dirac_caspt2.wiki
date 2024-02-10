# Calculation of CASCI-CASPT2
- This program performs (IVO)-CASCI/CASPT2 or (IVO)-RASCI/RASPT2 calculations using the integral files obtained from [DIRAC](https://diracprogram.org) calculations
- As a basic example, we show how to perform a CASCI-CASPT2 calculation of a water molecule

## Note when doing DIRAC-CASPT2 calculations

The DIRAC-CASPT2 program is very sensitive to the choice of active space, because of the nature of the theory.
In particular, for calculations using heavy elements or large basis sets, or for calculations where the symmetry of the molecule is broken, it is necessary to obtain the kramers pair range of the integral file appropriately.
> The DIRAC-CASPT2 program requires a large amount of memory, especially for integral transformation. If the integral file is written in complex numbers, about 16(inactive+active)<sup>4</sup>+64\*secondary<sup>2</sup>\*(inactive+active)<sup>2</sup> bytes of memory is required.


## How to use this program
1. Execute DIRAC to obtain the necessary files for DIRAC-CASPT2

    For example, if you want to include molecular orbitals from -21 to 10 a.u. in the dyall.cv2z basis,  
    you should write an input file H2O.inp and a molecular coordinate file H2O.xyz as follows.  
    (This input file specifies only the minimum processing to obtain the files required for DIRAC-CASPT2, i.e. SCF calculation and integral transformation)  

    H2O.inp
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
    **
    .ACTIVE
    energy -21 10 1.0
    **MOLECULE
    *BASIS
    .DEFAULT
     dyall.cv2z
    *END OF
    ```

    H2O.xyz
    ```xyz
    3

    O       0.0000000000        0.0000000000        0.1173000000
    H       0.0000000000        0.7572000000       -0.4692000000
    H       0.0000000000       -0.7572000000       -0.4692000000
    ```

    Then, execute DIRAC. get the required files for DIRAC-CASPT2 by using the --get option.  
    MRCONEE is 1-electron integrals, MDCIN* are 2-electron integrals.

    ```bash
    pam --inp H2O.inp --mol H2O.xyz --get "MDCIN* MRCONEE"
    ```

2. Execute DIRAC-CASPT2 program

    If you want to obtain the CASPT2 energy of the ground state of the water molecule,
    the input file active.caspt2.inp is as follows.

    active.caspt2.inp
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

    If the directories where the DIRAC calculation was performed and the input file are in the same place, you can run the DIRAC-CASPT2 calculation as follows.

    ```bash
    dcaspt2 -i active.caspt2.inp
    ```

    You will get an output file named dirac_caspt2.out, and you will get a CASPT2 energy as follows.

    ```
    Total energy is            -76.231407520719259 a.u.
    ```
