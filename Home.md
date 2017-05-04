Welcome to the EWK 2/3L wiki!

* The [supporting note](https://cds.cern.ch/record/2233683/) of the EW 2/3L analysis
* The [twiki](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/SUSYEWKMultileptonRun2) of EW 2/3L group.
* Meeting Thursdays 3:30pm

***
* List of NUHM2 AOD samples.
  - `mc15_13TeV.370617.MGPy8EG_A14N23LO_NUHM2_m12_300_weak.merge.AOD.e4209_a766_a821_r7676`
  - `mc15_13TeV.370618.MGPy8EG_A14N23LO_NUHM2_m12_350_weak.merge.AOD.e4209_a766_a821_r7676`
  - `mc15_13TeV.370619.MGPy8EG_A14N23LO_NUHM2_m12_400_weak.merge.AOD.e4209_a766_a821_r7676`
  - `mc15_13TeV.370620.MGPy8EG_A14N23LO_NUHM2_m12_500_weak.merge.AOD.e4209_a766_a821_r7676`
  - `mc15_13TeV.370621.MGPy8EG_A14N23LO_NUHM2_m12_600_weak.merge.AOD.e4209_a766_a821_r7676`
  - `mc15_13TeV.370622.MGPy8EG_A14N23LO_NUHM2_m12_700_weak.merge.AOD.e4209_a766_a821_r7676`
  - `mc15_13TeV.370623.MGPy8EG_A14N23LO_NUHM2_m12_800_weak.merge.AOD.e4209_a766_a821_r7676`
  - `mc15_13TeV.370619.MGPy8EG_A14N23LO_NUHM2_m12_400_weak.merge.AOD.e4209_s2608_r7772_r7676`
* Abe's archive: `/raid05/users/adebened/SUSY/Susy` (on OU machine)
***
* The EWK 2/3L analysis uses SUSY2 derivations and we had produced NUHM2 SUSY2 with p-tag 2879 (actually, p2949 also exist)
* List of NUHM2 EWK MC SUSY2 DAOD samples
  - `mc15_13TeV.370617.MGPy8EG_A14N23LO_NUHM2_m12_300_weak.merge.DAOD_SUSY2.e4209_a766_a821_r7676_p2879`
  - `mc15_13TeV.370618.MGPy8EG_A14N23LO_NUHM2_m12_350_weak.merge.DAOD_SUSY2.e4209_a766_a821_r7676_p2879`
  - `mc15_13TeV.370619.MGPy8EG_A14N23LO_NUHM2_m12_400_weak.merge.DAOD_SUSY2.e4209_a766_a821_r7676_p2879`
  - `mc15_13TeV.370619.MGPy8EG_A14N23LO_NUHM2_m12_400_weak.merge.DAOD_SUSY2.e4209_s2608_r7772_r7676_p2879`
  - `mc15_13TeV.370620.MGPy8EG_A14N23LO_NUHM2_m12_500_weak.merge.DAOD_SUSY2.e4209_a766_a821_r7676_p2879`
  - `mc15_13TeV.370621.MGPy8EG_A14N23LO_NUHM2_m12_600_weak.merge.DAOD_SUSY2.e4209_a766_a821_r7676_p2879`
  - `mc15_13TeV.370622.MGPy8EG_A14N23LO_NUHM2_m12_700_weak.merge.DAOD_SUSY2.e4209_a766_a821_r7676_p2879`
  - `mc15_13TeV.370623.MGPy8EG_A14N23LO_NUHM2_m12_800_weak.merge.DAOD_SUSY2.e4209_a766_a821_r7676_p2879`
* The [cross section](https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/trunk/data/mc15_13TeV/NUHM2_Weak.txt) of NUHM2 EWK interaction.

***

* For limit setting the EWK 2/3L group has a common ntuple format: [SVN](https://svnweb.cern.ch/trac/atlasphys-susy/browser/Physics/SUSY/Analyses/WeakProduction/HistFitterTree/trunk)
* For HistFitter the EWK 2/3L group also has a common config in the limit setting package: [SVN](https://svnweb.cern.ch/trac/atlasphys-susy/browser/Physics/SUSY/Analyses/WeakProduction/Limits/trunk/13TeV/2L)
  - Look under `ConfigFiles/*Moriond.py`, though if I understand correctly the 3L part is not completely up to date on svn.
* Background samples taken from the HistFitter config file as
  - `bgdFiles.append("/usera/sarahw/testareas/PostPHD/TwoLepHFProcessingMoriond2017/HFT_Central_110217.root”)`
  - `dataFiles.append("/usera/sarahw/testareas/PostPHD/TwoLepHFProcessingMoriond2017/Data_CENTRAL_no2L2J.root")`
  - `fakeFiles.append("/r03/atlas/sarahw/HFInputsMoriond2017/central_Egamma_2L.root")`
* The [HistFitter tutorial](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/HistFitterTutorial) and the [Advanced](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/HistFitterAdvancedTutorial) one. 