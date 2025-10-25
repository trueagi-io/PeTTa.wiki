MORK spaces can be manipulated the same way as other atom spaces in MeTTa code, however are more scalable and provide additional machinery for efficient space-wide operations invoked via MM2 expressions.

**Installation**

First install and compile MORK main branch: https://github.com/trueagi-io/MORK/wiki/Getting-started

Install it in the same parent folder as where PeTTa is installed, e.g.

```
myprojectfolder/PeTTa
myprojectfolder/MORK
```


Then in PeTTa execute: (only tested on Linux thus far)

`sh build.sh`

Now one can try an example with MORK spaces via:

`sh run.sh ./examples/zmorkspaceexec.metta`

**Usage**

```
;Adding to MORK space that sam is friend of tim:
!(add-atom &mork (friend sam tim))

;Adding MM2 code to MORK space to transform friend to freund relations:
!(add-atom &mork (exec 0 (, (friend sam $x))
                         (O (- (friend sam $x))
                            (+ (freund sam $x)))))

;Execute one MM2 exec step:
!(mm2-exec &mork 1)

;Query who sam is befriended with:
!(match &mork (freund sam $x) $x)
;tim
```