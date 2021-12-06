In your case, for something like your shipdriver plugin it might be something like
Code:

if (pConf->HasGroup(_T("/Settings/ShipDriver_pi"))) {
    //Read the existing settings
    ....
    pConf->DeleteGroup(_T("/Settings/ShipDriver_pi"));
}

PlugIns (Capital I) !!!!!!!