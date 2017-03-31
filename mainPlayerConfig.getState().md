# Method .getState()
**.getState() **

`CfgAdmin objetoDeConfiguracion("path.cfg") // Instanciamos un objeto.`

`objetoDeConfiguracion.getState(); // 1 Si el archivo se abrió correctamente - 0 De lo contrario.`

`if(objetoDeConfiguracion.getState())`
`{`

  `std::cout << "Configuracion abierta correctamente" << endl;`

`}`