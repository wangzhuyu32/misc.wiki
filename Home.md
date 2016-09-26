Welcome to the misc wiki!
= Creating MBN file (mcfg_sw.mbn) =
*Creating mbn file is really simple, you can do it from Excel by one button click, below is the process of creating mbn file for Thor
*Requirement: install or copy '''Hexagon tool 6.4.02'''
*select any latest Thor CRM build (855 or newer)
*go to modem_proc\mcfg\configs\mcfg_sw\generic\common\Default\Default
** for example \\harv-hren\build\Thor\mbn_TH11_579\modem_proc\mcfg\mcfg_gen\generic\common\Default
** Give write permission (in properties uncheck "read Only") to mcfg_sw.mbn, this the mbn file we want to generate / rebuild
*go to modem_proc\mcfg\mcfg_gen\generic\common\Default directory
**for example: \\harv-hren\build\Thor\mbn_TH11_579\modem_proc\mcfg\mcfg_gen\generic\common\Default
**Give write permission (in properties uncheck "read Only") to '''mcfg_sw_gen_Default.xml ''' and ''' MCFG_SW_Items_List_Macro.xlsm''', these two files will be used to generate MBN file
*open '''MCFG_SW_Items_List_Macro.xlsm''' (since we are making mcfg_sw.mbn)
*now we are going to make our mbn file based on the '''default''' excel template that mcfg team provided:
**1.select '''default''' tab in the bottom of the excel page
***[[image:excel_tabs.jpg]]
**2.In the '''EFS Files''' Section, replace the default entries with the entries you want to add, format as follow:
***[[image:excel_section.jpg]]
*** Note: you need to specify the full path in the '''EFS filesystem of UE (Destination)''' and '''relative path of the actual efs file in the build(source)''', so copy the efs files you want to add into some folder in the build (see red mark above for example). And you can add as many efs files as you want, by adding more entries in the section, in the case of above example, we are just adding 2 efs files to disable offline DRX
**3.once you done adding EFS file entries, go back to '''Summary''' tab, and check the checkbox under '''default''' column
***[[image:checkbox.jpg]]
**4.NOW click that '''fancy button'''!
***[[image:fancybutton.jpg]]
**5.a popup window will show up and click '''OK''', then a command prompt will showup and start building.
**6.After build done, you will find your brand new built mbn file in modem_proc\mcfg\configs\mcfg_sw\generic\common\Default\Default  folder!
*'''Incase your excel file failed to Build due to some errors'''
** go to mcfg/build folder, run command:
*** build_mcfgs.exe --build_id=TAAAANAA --force-regenerate --force-rebuild --configs=mcfg_sw:Default
