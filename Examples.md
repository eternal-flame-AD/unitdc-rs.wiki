## Question 1


```
What is the resulting concentration of 10 grams of NaCl in 10 liters of solution, expressed in uM?

10 (g)              # mass of solid used
58.44 (Da) /        # divide by MW, result is (mol) of NaCl in solution
10 (l) /            # compute the molarity, in (mol)(l)-1
(uM) p              # display the result in (uM) unit.


Out[0]:
17111.567420 (uM)
```

Or alternatively using [the unit solver](https://github.com/eternal-flame-AD/unitdc-rs/wiki/The-Unit-Solver)

```
10 (g)
58.44 (Da) 
10 (l)
3 (uM) sp # 3 known values, output in (uM)

Out[0]:
17111.567420 (uM)
```

## Question 2

```
What is the mass of a 100uM 10-nt ssDNA in a 10 uL solution, expressed in nanograms?

303.7 10 * 79 +                    # compute the MW of the ssDNA, based on estimation equation
                                   # https://www.thermofisher.com/us/en/home/references/ambion-tech-support/rna-tools-and-calculators/dna-and-rna-molecular-weights-and-conversions.html
(Da)                               # set the unit to dalton
10 (ul) 100 (uM) *                 # compute the moles of DNA in the solution
*                                  # multiple by MW to get the mass of DNA
(ng) p                             # display the result in (ng) unit


Out[1]:
3116.000000 (ng)
```

Using [the unit solver](https://github.com/eternal-flame-AD/unitdc-rs/wiki/The-Unit-Solver):

```
303.7 10 * 79 + (Da)
10 (ul) 100 (uM)
3 (ng) sp



Out[1]:
3116.000000 (ng)
```

## Question 3

```
What is the number of DNA molecules per 1 uL in a 50 uL PCR reaction containing 10 ng template DNA with a MW of 300k dalton?

300 (kDa)           # MW of DNA
10 (ng) r /         # moles of DNA
(1) 6.02e23 *       # force clear unit, then multiply by avogadro constant
50 (ul) / p         # divide by volume

Out[2]:
401333333.333333 (ul)-1 
```