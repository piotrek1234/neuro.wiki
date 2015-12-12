# Lista żetonów
>  |  
> ---|---
>  ![](http://i.imgur.com/4IWV4Tc.png) | 0 = Hex(1,0), 1 = Hex(1,-1), 2 = Hex(0,-1), 3 = Hex(-1,0), 4 = Hex(-1,1), 5 = Hex(0,1)

Każdy sztab ma 20 punktów życia, może atakować w każdym kierunku z siłą 1, daje modyfikację w każdym kierunku.
## Niebieskie
Sztab: (*bl_hq*) +1 do inicjatywy

TokenCreature:

liczba | nazwa | inicjatywa | życie | atak | tarcza | ruch
---|---|---|---|---|---|---
1 | bl_cre_01 | 2 | 2 | 1,2,2,3 | 1,2,3
4 | bl_cre_02 | 3 | 1 | 2,3 | 
6 | bl_cre_03 | 2 | 1 | 1,2,3 | 
2 | bl_cre_04 | 1 | 2 | 2,2,2 | 2
2 | bl_cre_05 | 2 | 1 | 2,2 | 
2 | bl_cre_06 | 3 | 1 | 2,2 |  | tak

TokenModule:

liczba | nazwa | kierunek | modyfikacja
---|---|---|---
1 | bl_mod_life | 1,2,3 | +1 do życia
2 | bl_mod_attack | 1,2,3 | +1 do siły ataku
1 | bl_mod_attack2 | 1,2,3 | +2 do siły ataku
2 | bl_mod_priority | 1,2,3 | +1 do inicjatywy

TokenAction: 6x bitwa (*bl_act_battle*), 4x ruch (*bl_act_move*)

## Żółte
Sztab: (*yl_hq*) +1 do siły ataku

TokenCreature:

liczba | nazwa | inicjatywa | życie | atak | tarcza | ruch
---|---|---|---|---|---|---
1 | yl_cre_01 | 2 | 1 | 2 | | tak
1 | yl_cre_02 | 2 | 1 | 1,2,2,3 | | 
3 | yl_cre_03 | 3 | 1 | 2 | | 
1 | yl_cre_04 | 1 | 2 | 1,1,2,2,3,3 | | 
1 | yl_cre_05 | 2 | 2 | 1,2,3 | | 
3 | yl_cre_06 | 3 | 1 | 2,2 | | 
2 | yl_cre_07 | 1 | 1 | 2 | 2 | 
1 | yl_cre_08 | 2 | 1 | 2 | 1,3 | 

TokenModule:

liczba | nazwa | kierunek | modyfikacja
---|---|---|---
1 | yl_mod_life | 1,2,3 | +1 do życia
1 | yl_mod_priority | 1,2,3 | +1 do inicjatywy
2 | yl_mod_attack | 1,2,3 | +1 do siły ataku
2 | yl_mod_attack2 | 2,3 | +1 do siły ataku
1 | yl_mod_attack3 | 2,3 | +2 do siły ataku

TokenAction: 5x bitwa (*yl_act_battle*), 3x ruch (*yl_act_move*), 2x odepchnięcie (*yl_act_push*)

## Zielone
Sztab: (*gr_hq*) dodatkowa akcja

TokenCreature:

liczba | nazwa | inicjatywa | życie | atak | dodatkowa akcja | ruch
---|---|---|---|---|---|---
3 | gr_cre_01 | 2 | 1 | 2 | | 
1 | gr_cre_02 | 2 | 1 | 2 | tak | 
5 | gr_cre_03 | 3 | 1 | 2 | | 
1 | gr_cre_04 | 3 | 1 | 2,2 | | 
2 | gr_cre_05 | 2 | 1 | 2,2 | | 
1 | gr_cre_06 | 3 | 1 | 2,2,3 | tak | tak

TokenModule:

liczba | nazwa | kierunek | modyfikacja
---|---|---|---
2 | gr_mod_life | 1,2,3 | +1 do życia
3 | gr_mod_priority | 0,2,4 | +1 do inicjatywy
2 | gr_mod_attack | 0,1,2,3,4,5 | +1 do siły ataku

TokenAction: 6x bitwa (*gr_act_battle*), 8x ruch (*gr_act_move*)

## Czerwone
Sztab: (*rd_hq*) +1 do siły ataku

TokenCreature:

liczba | nazwa | inicjatywa | życie | atak | tarcza | dodatkowa akcja 
---|---|---|---|---|---|---
3 | rd_cre_01 | -2 | 2 | | 2 | 
2 | rd_cre_02 | 3 | 1 | 2 |  | 
1 | rd_cre_03 | 1 | 2 | 2,2 |  | 
1 | rd_cre_04 | 1 | 2 | 1,2,2 | 0,4 | 
1 | rd_cre_05 | 2 | 2 | 2,3 |  | 
2 | rd_cre_06 | 3 | 1 | 1,2,3,5 |  | 
1 | rd_cre_07 | 1 | 2 | 1,2,3 |  | 
1 | rd_cre_08 | 2 | 1 | 1,3 | 2 | 
1 | rd_cre_09 | 2 | 1 | 2,2 |  | 
1 | rd_cre_10 | 2 | 2 | 2 |  | tak

TokenModule:

liczba | nazwa | kierunek | modyfikacja
---|---|---|---
2 | rd_mod_life | 0,2,4 | +1 do życia
1 | rd_mod_priority | 0,2,4 | +1 do inicjatywy
2 | rd_mod_attack | 1,3,5 | +1 do siły ataku
1 | rd_mod_additional | 2 | dodatkowa akcja

TokenAction: 5x bitwa (*rd_act_battle*), 4x ruch (*rd_act_move*), 2x odepchnięcie (*rd_act_push*)