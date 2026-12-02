# durl
DURL keeps your i-frame's Deep URL stored in the hash fragment of your parent page

Consumer updates are compared using normalized URLs with the configured deep-URL
parameter removed. Echoed URLs with equivalent query encoding do not reload the
iframe; changes to the path, other query values, or fragment still navigate.

```                                                                                        
                         `-/+ooyyso/.                                                   
                    `-+hmNMMMMMMMMMMN/      ______   _____  _____  _______     _____    
                 `/hmMMMMMMMMMMMMMMMMN-    |_   _ `.|_   _||_   _||_   __ \   |_   _|   
               `+d+yMMMMMMMMMMMMMMMMMMd`     | | `. \ | |    | |    | |__) |    | |     
                M:`yMMMMMMMMMMMNyMMMMMMs     | |  | | | '    ' |    |  __ /     | |   _ 
                N. oNMMMMMMMMMMm`dMMMMMM+   _| |_.' /  \ \__/ /    _| |  \ \_  _| |__/ |
                m- +NMMMMMMMMMMMydMMMMMMN- |______.'    `.__.'    |____| |___||________|
                y+ +MMMMMMMMMMMMMMMMMMMMMm-                                             
                s+ .mMMMMMMMMMMMMNsmMMMMMMd`                                            
                /y  :mMMMMMMMMMMMMo.NMMMMMMy                                            
                .d  `dMMMMMMMMMMMMN:dMMMMMMMs`                                          
                `m`  +NMMMMMMMMMMMMNNMMMMMMMMs`                                         
                 h/  +NMMMMMMMMMMMMMMMMMMMMMMMy`                ``..                    
                 oh  oMMMMMMMMMMMMMMMMMMMMMMMNNh++//::///+oosshddmNd.                   
                 :m` /MMMMMMMMMMMMMMMMNdho//:://++sdNMMMMMMMMMMMMNs-                    
                 `N- -mMMMMMMMMMMMMMNNdysssyyhmmNMMMMMMMMMMMMMNd+-                      
                 `N- .dMMMMNNmddMNh+/mNs::/-..::sdMMMMMMMMMMNh/`                        
                ./Nhsyhys/:--:ohm:  +M+`oysy-   -ymMMMMMMNdo-                           
            :oy+-.``    `:yNMMs   ds /d` -h` :h:.sMMNy+-`                               
         .`.+yo.      `-/sdMMMMN.  `m. h/  `d..d-  /m:.                                 
         .odo-..-:/oshdMMMMMMMMd.  `h` m.  `d-s+   yo           
      `-oNMMNNNNMMMMMMMMMMMMMMN+-   `  y:   y:h.  :m.           
    .+dMMMMMMMMMMMMMMMMdyNMMMMNo.      /s :s/`-y+.d+            
 `/yNMMMMMMMMMMMMMMMMMd``-dMMMMdo-``   `h.oNo -mNNs`            
hNMMMMMMMMMMMMMMMMMMMM+:m+.dMMMMMds+    .``-` :shdyoss++-`      
/+oooo+oo+++/:oNMMMMMN`oys+`yMMMMy-                 ``.:+yy+.   
             -omMMMMMh +.+h``mNdNMm/      `.:/:.          .om+  
             -:/MMMMMd   smhhMy:oMMN-   `syo++o+            sN. 
             -smMMMMMMs  `.-mhhy hMMmy. ds        `.----:/ohs-  
             -yNMMMMMMMNs//mM-:y -hNMMMhNMdhyshmmhmMMMh+/:. 
             :mmhMMMMMMMMMMMMy sy` .ohNMMMMMMMMMMNmNNMs-    
             -:.yNMMMMMMMMMMMN+ /hh/` ``.-.-/:--`   .m
              sh-`hyMMMMMMMMMMNs` -dmho/::/:/+oooyhso+
              `   /m+NNMMMMMMMMM:` `oNMMsh+-.:Ny-my   
                 `d: `:NddMMMMMMNm/- .sN//y   /yyy+   
                  `   `Ns-:sMNMMMMMN+``.` h:          
                      .M:  `yyMmdmMmNmmyosh.          
                      +m`    sm.``s`/h/-..`           
                     `ds    -Nh-.-/:..                
                 ./ooyd.    yd/oydNdmNddy:.           
             `/sdNMMMMo`    hs   `:mhMMMMNds+`    
         `-:/hMMMMMMMMMh.   yo     +mMMMMMm.+h:   
       :ydhyss+omMMMMMMMd`  ::     `NMMMMMM+ :d/` 
     `ym+.`     .sMMMMMMMh`         yMMMMMMh  /Ndo
    `hd-          oNNMMMMM+         :MMMMMMh   oy+
```

## Development

```sh
docker build -t durl . && docker run --rm durl
```
