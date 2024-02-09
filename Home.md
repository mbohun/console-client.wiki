# BUILD & TEST pCloud client
- PineBookPro
- ROCKPro64
- PinePhonePro
- PinePhone1.2b
- PineTab2
- PineTab-V
- HiFive Unmatched
- Nezha D1

## PineBookPro
![2023-11-17_mbohun_PineBookPro_pCloud-01](https://github.com/mbohun/console-client/assets/1772897/af7f333e-be41-46a3-b300-2f76cebda639)

## ROCKPro64
- DONE, upload screenshots

## PinePhonePro
![20240210_06h32m59s_grim](https://github.com/mbohun/console-client/assets/1772897/3977e340-34b6-40a3-92b8-d632cc00c171)

BUILD INSTRUCTIONS:

This step is distro specific, if the `fuse` kernel module is not loaded on startup add it there; my PinePhonePro runs postmarketOS (Alpine linux based distro, so i just need to add `fuse` to `/etc/modules`:   
```
/home/user # echo "fuse" >> /etc/modules
/home/user # cat /etc/modules
af_packet
ipv6
fuse
```

## PinePhone1.2b
- DONE, upload screenshots

## PineTab2
## PineTab-V
## HiFive Unmatched
## Nezha D1
