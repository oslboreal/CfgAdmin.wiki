Welcome to the CfgAdmin wiki!

#CfgAdmin methods
>CfgAdmin(char* path); // Constructor

    //Example
    char* name = NULL;
    CfgAdmin mainPlayerConfig("player.cfg");
    if(mainPlayerConfig.getState())
    {
       std::cout << "Archivo de configuración abierto correctamente." << std::endl;
       name = mainPlayerConfig.getLineWhere("NAME");
       std::cout << "Player name: " << name << std::endl;
    }
    
    
