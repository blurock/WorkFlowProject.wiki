In running a mechanism path test, in the first step (log job_1796640260467_gbxjz) I created three molecules that are not in the database.PP2, PP4,PP5. In running the second step (job job_1796640317262_6frz7), PP2, PP4 and PP5 are not found because they are not in the database: Molecule     0 oxygen
ID = 10355 Name = HLoss-ethyl-radical(hh)(hhh)-to-olefin
ID = 10356 Name = HLoss-ethyl-radical(rh)(hhh)-to-olefin
ID = 10357 Name = HLoss-ethyl-radical(hh)(rhh)-to-olefin
ID = 10358 Name = HLoss-ethyl-radical(rr)(hhh)-to-olefin
ID = 10359 Name = HLoss-ethyl-radical(rh)(rhh)-to-olefin
ID = 10360 Name = HLoss-ethyl-radical(hh)(rrh)-to-olefin
ID = 10361 Name = HLoss-ethyl-radical(rr)(rhh)-to-olefin
ID = 10362 Name = HLoss-ethyl-radical(rh)(rrh)-to-olefin
ID = 10363 Name = HLoss-ethyl-radical(rr)(rrh)-to-olefin
Molecule not found: 'PP5'
Molecule not found: 'PP2'
Molecule not found: 'PP4'.  This means that these molecule have to have to be stored in the database temporarily so the step can find them. Maybe we should device a general plan for handling temporary molecules in the database, both how they are managed and also the names and how they can be deleted after they are not used anymore. Make an implementation plan.