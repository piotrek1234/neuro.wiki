# Lista żetonów
>  |  
> ---|---
>  ![](http://i.imgur.com/4IWV4Tc.png) | 0 = Hex(1,0), 1 = Hex(1,-1), 2 = Hex(0,-1), 3 = Hex(-1,0), 4 = Hex(-1,1), 5 = Hex(0,1)

Każdy sztab ma 20 punktów życia i może atakować w każdym kierunku z siłą 1.
## Niebieskie
Sztab: +1 do inicjatywy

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