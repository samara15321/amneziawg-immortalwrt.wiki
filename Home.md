* Для установки amneziawg на врт **23.05-24.10** сначала нужно выполнить **opkg update** 
* (в мен. пакетов нажать "обновить")

* пакет Luci ставиться последним. _kmod-amneziawg_ **->** _amneziawg-tools_ **->** _luci-app_

* После нужно перезапустить роутер или службу network (на 24.10.2+ нужно роутер)

* Какой файл подходит под ваш роутер можно узнать командой в терминале  **opkg print-architecture**

* плюс на главной врт указана вторая половина напротив  "целевая платформа" - Target Platform

* Файлы подходит под конкретный билд врт и не более. на сторонние сборки с большой вероятностью, нет.

 -----------------------------------------------
* SNAPSHOT
* тестовая, регулярно обновляемая сборка. старые сборки после выхода новых не сохраняются.

* поэтому в названии файла указан kernel_vermagic , в вашей системе его можно узнать командой **opkg info kernel**

* что-бы проверить что файлы из релиза актуальны последней сборке snapshot:

* перейти https://downloads.immortalwrt.org/snapshots/targets/  

* дойти до выбора прошивки для вашего роутера и внизу, в "папке" **packages/** будет файл с названием kernel + vermagic

 ----------
* В большинстве случаев он идет без вэб интерфейса luci . нужно подкл. роутер к инету и выполнить:

 ```
 apk add luci
 ```

* сторонние пакеты на системе с apk , более нельзя устанавливать через вэб интерфейс.
* нужно закинуть файлы в папку /tmp/
* и установить командами
 ```
apk --allow-untrusted add /tmp/kmod-amneziawg_.apk
 apk --allow-untrusted add /tmp/amneziawg-tools_.apk
apk --allow-untrusted add /tmp/luci-app-amneziawg_.apk
```
* после /tmp/ ввести правильное название файла !

--------------------------------------
* через wget с гитхаба качает кривовато из-за перенаправлений. можно через пакет curl
* **curl -L --remote-name** гитхаб-ссылка

-----------------------------------------------


* All parameters must be the same between Client and Server, except for Jc, Jmin, and Jmax - these may vary.

* Jc — 1 ≤ Jc ≤ 128; recommended range is from 4 to 12 inclusive
* Jmin — Jmax > Jmin < 1280*; recommended value is 8
* Jmax — Jmin < Jmax ≤ 1280*; recommended value is 80
* S1 — S1 ≤ 1132* (1280* - 148 = 1132); S1 + 56 ≠ S2; recommended range is from 15 to 150 inclusive
* S2 — S2 ≤ 1188* (1280* - 92 = 1188); recommended range is from 15 to 150 inclusive
* H1/H2/H3/H4 — must be unique among each other; recommended range is from 5 to 2147483647 inclusive

* Assuming a basic internet connection with an MTU value of 1280.

* To connect to "Proton" server use the values: 7-22-80-0-0-1-2-3-4  (WARP= 120-23-911-0-0-1-2-3-4)