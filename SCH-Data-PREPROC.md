# SCH Data PREPROC

[TOC]

---

:::info
**Project Directory: `121.48.165.31:/data/huze/HX_SCH`**
:::

---

## DICOM to NIfTI conversion

SCH images were stored in the complicated DICOM format. [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferWiki) expect medical images to be stored in the simpler NIfTI format. Use [dcm2nii](https://www.nitrc.org/plugins/mwiki/index.php/dcm2nii:MainPage) for the conversion.

### Converting

This is the `convert.py` for a batch run.
```python
import os
from os import listdir
from os.path import isfile, isdir, join
import sys
import logging


logging.basicConfig()
logger = logging.getLogger('DCM2NIIX HANDLER')
logger.setLevel(logging.DEBUG)

dcm2niix = '/home/huze/mricrogl_lx/dcm2niix'

def main(working_dir, output_dir):
    logger.critical("working on directory: {0}".format(working_dir))
    onlydirs = [join(working_dir, f) for f in \
            listdir(working_dir) if isdir(join(working_dir, f))]
    for d in onlydirs:
        logger.info("working_dir = {0}".format(d))
        os.system('{0} -f %f -b y -ba y -o {1} -6 {2}'\
                .format(dcm2niix, output_dir, d))


if __name__ == '__main__':
    main(*sys.argv[1:])
```

Run this script and save the logs at `ConvertLogs/`
```shell
python3 convert.py Control/FunRaw/ Control/FunNii/ > ConvertLogs/Control.Fun.log
python3 convert.py Control/T1Raw/ Control/T1Nii/ > ConvertLogs/Control.T1.log
python3 convert.py Patient/FunRaw/ Patient/FunNii/ > ConvertLogs/Patient.Fun.log
python3 convert.py Patient/T1Raw/ Patient/T1Nii/ > ConvertLogs/Patient.T1.log
```

### Logs

Example `ConvertLogs/Control.T1.log` file:
```
Chris Rorden's dcm2niiX version v1.0.20180622 GCC4.9.2 (64-bit Linux)
Found 156 DICOM file(s)
Dims 512 512 155 1 1
Warning: Interslice distance varies in this volume (incompatible with NIfTI format).
 Distance from first slice:
dx=[0 1 2 3 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55
56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106
107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145 146
147 148 149 150 151 152 153 154 155]
Warning: Missing images? Expected 155 images, but instance number (0020,0013) ranges from 1 to 156
instance=[ 1 2 3 4 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 5
4 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105
 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145
 146 147 148 149 150 151 152 153 154 155 156]
Convert 155 DICOM as Control/T1Nii/276_1 (512x512x155x1)
Conversion required 0.659969 seconds (0.659932 for core code).
Chris Rorden's dcm2niiX version v1.0.20180622 GCC4.9.2 (64-bit Linux)
Found 156 DICOM file(s)
Convert 156 DICOM as Control/T1Nii/006_1 (512x512x156x1)
```

:::warning
**Important note**: There are still some **warnings** in the log file, though the conversion had come to a success.
:::

### More Info
The missing infomation during `dcm` to `nii` conversion were saved in a `json` file along with `nii` file. 
Example `HX_SCH/Control/FunNii/004_1.json` file:
```json
{
    "Modality": "MR",
    "MagneticFieldStrength": 3,
    "Manufacturer": "GE",
    "ManufacturersModelName": "SIGNA_EXCITE",
    "DeviceSerialNumber": "0000082427230015",
    "StationName": "GEMSExct",
    "PatientPosition": "HFS",
    "ProcedureStepDescription": "sch",
    "SoftwareVersions": "11",
    "MRAcquisitionType": "2D",
    "SeriesDescription": "45_rest_fMRI",
    "ProtocolName": "45_rest_fMRI",
    "ScanningSequence": "EP_G",
    "SequenceVariant": "SS",
    "ScanOptions": "VB_GEMS_EPI_GEMS",
    "ImageType": [
        "ORIGINAL",
        "PRIMARY",
        "EPI",
        "NONE"
    ],
    "SeriesNumber": 9,
    "AcquisitionTime": "19:18:29.000000",
    "AcquisitionNumber": 1,
    "SliceThickness": 5,
    "SpacingBetweenSlices": 5,
    "SAR": 0.075401,
    "EchoTime": 0.03,
    "RepetitionTime": 2,
    "FlipAngle": 45,
    "PercentPhaseFOV": 100,
    "AcquisitionMatrixPE": 64,
    "ReconMatrixPE": 64,
    "EffectiveEchoSpacing": 0.000488,
    "TotalReadoutTime": 0.030744,
    "PixelBandwidth": 7812.5,
    "PhaseEncodingAxis": "j",
    "ImageOrientationPatientDICOM": [
        1,
        0,
        0,
        0,
        1,
        0
    ],
    "InPlanePhaseEncodingDirectionDICOM": "COL",
    "ConversionSoftware": "dcm2niix",
    "ConversionSoftwareVersion": "v1.0.20180622 GCC4.9.2"
}
```

### File Structure

An overview of file structure after the conversion
![](https://i.imgur.com/fKNDPua.png)


---

## recon-all on T1

**recon-all** : Performs all, or any part of, the FreeSurfer cortical reconstruction process.

### Documentations

#### Part 1

**recon-all docs**:
https://surfer.nmr.mgh.harvard.edu/fswiki/recon-all
http://surfer.nmr.mgh.harvard.edu/fswiki/ReconAllTableStableV6.0

According to **Manual-Intervention Workflow Directives** at [recon-all doc](https://surfer.nmr.mgh.harvard.edu/fswiki/recon-all) as blow, the flag `-autorecon#` is good for managing the stages.

<table><tbody><tr>  <td><p class="line862">-all </p></td>
  <td><p class="line862">do everything, including subcortical segmentation </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-27"></span><p class="line862">-autorecon-all </p></td>
  <td><p class="line862">same as -all </p></td>
</tr>
</tbody></table>

<table><tbody><tr>  <td><p class="line862">-autorecon1 </p></td>
  <td><p class="line862">process steps 1-5 (see below) </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-32"></span><p class="line862">-autorecon2 </p></td>
  <td><p class="line862">process steps 6-23 </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-33"></span><p class="line862"> </p></td>
  <td><p class="line862">after autorecon2, check final surfaces: </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-34"></span><p class="line862"> </p></td>
  <td><p class="line862">a. if wm edit was required, then run -autorecon2-wm </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-35"></span><p class="line862"> </p></td>
  <td><p class="line862">b. if control points added, then run -autorecon2-cp </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-36"></span><p class="line862"> </p></td>
  <td><p class="line862">c. if edits made to correct pial, then run -autorecon2-pial </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-37"></span><p class="line862"> </p></td>
  <td><p class="line862">d. proceed to run -autorecon3 </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-38"></span><p class="line862">-autorecon2-cp </p></td>
  <td><p class="line862">process stages 12-23 (uses -f w/ mri_normalize, -keep w/ mri_seg) </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-39"></span><p class="line862">-autorecon2-wm </p></td>
  <td><p class="line862">process stages 15-23 </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-40"></span><p class="line862">-autorecon2-pial </p></td>
  <td><p class="line862">process stages 21-23 </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-41"></span><p class="line862">-autorecon3 </p></td>
  <td><p class="line862">process stages 24-31 </p></td>
</tr>
<tr>  <td><span class="anchor" id="line-42"></span><p class="line862">-hemi ?h </p></td>
  <td><p class="line862">just do lh or rh (default is to do both) </p></td>
</tr>
</tbody></table>

**Autorecon Processing Stages (see -autorecon# flags above):**
<ol type="1"><li>Motion Correction and Conform <span class="anchor" id="line-47"></span></li><li>NU (Non-Uniform intensity normalization) <span class="anchor" id="line-48"></span></li><li>Talairach transform computation <span class="anchor" id="line-49"></span></li><li>Intensity Normalization 1 <span class="anchor" id="line-50"></span></li><li>Skull Strip <span class="anchor" id="line-51"></span><span class="anchor" id="line-52"></span></li><li class="gap">EM Register (linear volumetric registration) <span class="anchor" id="line-53"></span></li><li>CA Intensity Normalization <span class="anchor" id="line-54"></span></li><li>CA Non-linear Volumetric Registration <span class="anchor" id="line-55"></span></li><li>Remove Neck <span class="anchor" id="line-56"></span></li><li>LTA with Skull <span class="anchor" id="line-57"></span></li><li>CA Label (Volumetric Labeling, ie Aseg) and Statistics <span class="anchor" id="line-58"></span><span class="anchor" id="line-59"></span></li><li class="gap">Intensity Normalization 2 (start here for control points) <span class="anchor" id="line-60"></span></li><li>White matter segmentation <span class="anchor" id="line-61"></span></li><li>Edit WM With ASeg <span class="anchor" id="line-62"></span></li><li>Fill (start here for wm edits) <span class="anchor" id="line-63"></span></li><li>Tessellation (begins per-hemisphere operations) <span class="anchor" id="line-64"></span></li><li>Smooth1 <span class="anchor" id="line-65"></span></li><li>Inflate1 <span class="anchor" id="line-66"></span></li><li>QSphere <span class="anchor" id="line-67"></span></li><li>Automatic Topology Fixer <span class="anchor" id="line-68"></span></li><li>Final Surfs (start here for brain edits for pial surf) <span class="anchor" id="line-69"></span></li><li>Smooth2 <span class="anchor" id="line-70"></span></li><li>Inflate2 <span class="anchor" id="line-71"></span><span class="anchor" id="line-72"></span></li><li class="gap">Spherical Mapping <span class="anchor" id="line-73"></span></li><li>Spherical Registration <span class="anchor" id="line-74"></span></li><li>Spherical Registration, Contralateral hemisphere <span class="anchor" id="line-75"></span></li><li>Map average curvature to subject <span class="anchor" id="line-76"></span></li><li>Cortical Parcellation - Desikan_Killiany and Christophe (Labeling) <span class="anchor" id="line-77"></span></li><li>Cortical Parcellation Statistics <span class="anchor" id="line-78"></span></li><li>Cortical Ribbon Mask <span class="anchor" id="line-79"></span></li><li>Cortical Parcellation mapping to Aseg <span class="anchor" id="line-80"></span><span class="anchor" id="line-81"></span></li></ol>

Where stages 1-23 (included in `-autorecon1` and `-autorecon2`) are the necessary stages. One should check the results manually after step 1-23, and then proceed to stages 24-31 to calculate the features.

#### Part 2

Run recon-all in [parallel](http://manpages.ubuntu.com/manpages/cosmic/man1/parallel.1.html) on multiple CPU cores.

<!---
:::info
**Note:** [parallel](http://manpages.ubuntu.com/manpages/cosmic/man1/parallel.1.html) requires us to cite it as below
```shell
Academic tradition requires you to cite works you base your article on.
When using programs that use GNU Parallel to process data for publication
please cite:

@article{Tange2011a,
  title = {GNU Parallel - The Command-Line Power Tool},
  author = {O. Tange},
  address = {Frederiksberg, Denmark},
  journal = {;login: The USENIX Magazine},
  month = {Feb},
  number = {1},
  volume = {36},
  url = {http://www.gnu.org/s/parallel},
  year = {2011},
  pages = {42-47},
  doi = {http://dx.doi.org/10.5281/zenodo.16303}
}

(Feel free to use \nocite{Tange2011a})

This helps funding further development; AND IT WON'T COST YOU A CENT.
If you pay 10000 EUR you should feel free to use GNU Parallel without citing.

If you send a copy of your published article to tange@gnu.org, it will be
mentioned in the release notes of next version of GNU Parallel.
```
:::
--->


### Pre-steps

#### Adding prefix

There is some patients who has two type of data (both `Control` and `Patient`), therefore, we need to modify the subject name and add a prefix before subject name for indication (`M` for `Patient`, `N` for `Control`)

```shell
python add_prefix.py Patient/T1Nii
python add_prefix.py Patient/FunNii
python add_prefix.py Control/T1Nii
python add_prefix.py Control/FunNii
```

This is `add_prefix.py`:
```python
import os
from os.path import isfile, isdir, join
import logging
import sys
from os import listdir

logging.basicConfig()
logger = logging.getLogger('ADD PREFIX')
logger.setLevel(logging.DEBUG)

def main(working_dir):
    logger.critical("working on directory: {0}".format(working_dir))

    if 'Patient' in working_dir:
        prefix = 'M'
    else:
        prefix = 'N'

    only_files = [join(working_dir, f) for f in listdir(working_dir) \
            if (isfile(join(working_dir, f)) \
            and (f.endswith('.nii') or f.endswith('.json')))]
    new_file_names = [join(working_dir, (prefix + f)) for f in listdir(working_dir) \
            if (isfile(join(working_dir, f)) \
            and (f.endswith('.nii') or f.endswith('.json')))]

    for index, f in enumerate(only_files):
        logger.info("working on file {0}".format(f))
        new_file_name = new_file_names[index]
        os.rename(f, new_file_name)


if __name__ == '__main__':
    main(*sys.argv[1:])
```


### Running recon-all

As mentioned above, the flag `-autorecon#` is helpful to manage the stages.

:::warning
**Note:** Make a backup of SUBJECT_DIR after each step.
**Backups** are located at `$SUBJUCTS_DIR/Backups`
:::

#### Step 1 ==MUST==

run `recon-all -autorecon1` at all the subjects

```shell
ls *.nii | parallel recon-all -s {.} -i {} -autorecon1
```

:::success
**Step 1 completed without error**
Backup stored at `$SUBJECTS_DIR/Backups/Step_1/`
:::

#### Step 2 ==MUST==

run `recon-all -autorecon2` at all the subjects

```shell
ls *.nii | parallel recon-all -s {.} -autorecon2
```

:::success
**Step 2 completed without error**
Backup stored at `$SUBJECTS_DIR/Backups/Step_2/`
:::


#### Step 3 `MAY`

Troubleshooting, check if there were failures in each model, and run the repair command

```shell
ls *.nii | parallel recon-all -s {.} -autorecon2-wm/-autorecon2-cp/-autorecon2-pial
```

:::info
**Step 3 skipped**

:::

#### Step 4 `OPTIONAL`

run `recon-all -autorecon3` at subjects to calculate the features

```shell
ls *.nii | parallel recon-all -s {.} -autorecon3
```

:::success
**Step 4 completed without error**
Backup stored at `$SUBJECTS_DIR/Backups/Step_4/`
:::


### T1 Results

Visualize and inspect 3 randomly picked output via freeview (M131_1, M142_1 and N137_1 were picked)
```shell
freeview -v \
./mri/T1.mgz \
./mri/wm.mgz \
./mri/brainmask.mgz \
./mri/aseg.mgz:colormap=lut:opacity=0.2 \
-f ./surf/lh.white:edgecolor=blue \
./surf/lh.pial:edgecolor=red \
./surf/rh.white:edgecolor=blue \
./surf/rh.pial:edgecolor=red
```

The flag `-v` is used to open some of the most commonly used volumes including:
- brainmask.mgz : skull-stripped volume primarily used for troubleshooting
- wm.mgz : white matter mask also used for troubleshooting
- aseg.mgz : subcortical segmentation loaded with its corresponding color table and at a low opacity.

The flag `-f` is used to load surfaces:
- white & pial surfaces are loaded for each hemisphere & with color indicated by 'edgecolor'

**M131_1**
![](https://i.imgur.com/FlBAOUw.jpg) M131_1 pre-processed output data download: https://www.dropbox.com/s/fxjmwvds3q93e4g/M131_1.zip?dl=0
**Note**: tested on FreeSurfer v6.0.0

**M142_1**
![](https://i.imgur.com/rf3NpRX.jpg)

**N137_1**
![](https://i.imgur.com/yoWDWCH.jpg)


---

## FS-FAST

### Adapting to FS-FAST Directory Structure

![](https://i.imgur.com/MuuoHv5.png)
[Documentations](https://surfer.nmr.mgh.harvard.edu/fswiki/FsFastTutorialV6.0/FsFastDirStruct)

Run `copy.py` to copy all .nii file to match FS-FAST directory structure, `copy.py` shown as blow:
```python
import os
from os import listdir, mkdir
from os.path import isfile, isdir, join, basename
import sys
import logging
from shutil import copyfile


logging.basicConfig()
logger = logging.getLogger('Adapting to FS-FAST Directory Structure')
logger.setLevel(logging.DEBUG)

def main(fsfast_dir, working_dir):
    logger.critical("Working on directory: {0}".format(working_dir))
    logger.critical("Target directory: {0}".format(fsfast_dir))
    onlyniis = [join(working_dir, f) for f in \
                                    listdir(working_dir) if f.endswith('.nii')]
    for i, nii in enumerate(onlyniis):
        sess_dir_name = "sess{0:0>3d}".format(i+1)
        subject_name = basename(nii).replace('.nii', '')
        sess_dir = join(fsfast_dir, sess_dir_name)
        rest_dir = join(sess_dir, 'rest')
        run_dir = join(rest_dir, '001')
        subject_name_file = join(sess_dir, 'subjectname')
        logger.info("Working on sess_dir: {0}, \t subject_name: {1}".format(sess_dir, subject_name))
        try:
            mkdir(sess_dir)
            mkdir(rest_dir)
            mkdir(run_dir)
            with open(subject_name_file, 'w') as f:
                f.write(subject_name)
            orig_file, targ_file = nii, join(run_dir, 'f.nii')
            copyfile(orig_file, targ_file)
        except Exception as e:
            logger.critical(e)
            continue


if __name__ == '__main__':
    main(*sys.argv[1:])
```

Run `copy.py`:
```shell
python3 copy.py fsfast-functional/ AllFunNii/
```

:::info
**Note**: **FS-FAST project directory** saved at `fsfast-functional/`, file structure shown as blow:
![](https://i.imgur.com/IDGx3n8.png)
![](https://i.imgur.com/7tbNhnb.png)
:::

### FS-FAST Preprocessing

#### Documentations

https://surfer.nmr.mgh.harvard.edu/fswiki/preproc-sess

#### Running FS-FAST Preprocessing

```shell
preproc-sess -sf sessidfile -fsd rest [-surface self lhrh] -mni305 -fwhm 5 -per-run
```
