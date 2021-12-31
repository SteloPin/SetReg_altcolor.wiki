How to work with SetReg_altcolor in GUI-Mode

1. Start SetReg_altcolor.
2. The View will list all rom-registry-entries which have been created automatically by VPinMAME.
   - column altcolor-file exist shows Y if the altcolor-file is already present, N if not.
   - column dmd colorize current shows the current registry value of key dmd_colorize.
   - column dmd colorize after is determined by the following rule.
     - if the altcolor-file exist, but key dmd_colorize is unset it will show 1.
     - if the altcolor-file does not exist, but key dmd_colorize is set it will show 0.
   - column change proposed will show Y if a change to the registry value is needed, otherwise N.

   All list entrys with change proposed Y will also be checked.
3. Proove the Default options if you may create a backup of the registry bevor any changes or to write a logfile to have all changes be logged. Your Default options can be saved with button Save default values. 
4. To take over the proposed registry values of column dmd_colorize press button Update dmd_colorize. The list is updated afterwards with the new values.

To make the process even more simple, you can call SetReg_altcolor in silent mode from command line only by using parameters e.g.
SetReg_altcolor.exe runsilent showconclusion=false createregbackup=true
or any other parameter-combinations
