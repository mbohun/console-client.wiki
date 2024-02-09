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
![20240210_06h32m59s_grim_s](https://github.com/mbohun/console-client/assets/1772897/b626bb14-5e2e-4c1f-b84e-75c719a6694f)
![20240210_06h42m56s_grim](https://github.com/mbohun/console-client/assets/1772897/902043a0-c624-4a70-a5f7-29436d2feedb)

BUILD INSTRUCTIONS / NOTES:

This step is distro/env specific, if the `fuse` kernel module is not loaded on startup add it there; my PinePhonePro runs postmarketOS (Alpine linux based distro), so i just need to add `fuse` to `/etc/modules`:   
```
/home/user # echo "fuse" >> /etc/modules
/home/user # cat /etc/modules
af_packet
ipv6
fuse
```

After that you are ready to use `pcloudcc`:
```
pinephonepro-phosh:~$ date
Sat Feb 10 07:15:30 AEDT 2024
pinephonepro-phosh:~$ uname -a
Linux pinephonepro-phosh 6.6.0 #2 SMP PREEMPT Wed Feb  7 00:08:14 UTC 2024 aarch64 Linux
pinephonepro-phosh:~$ 
pinephonepro-phosh:~$ pcloudcc --help
pCloud console client v.2.0.1
Allowed options:
  -h [ --help ]             produce help message
  -u [ --username ] arg     pCloud account name
  -p [ --password ]         Ask pCloud account password
  -c [ --crypto ]           Ask crypto password
  -y [ --passascrypto ] arg Use user password as crypto password also.
  -d [ --daemonize ]        Daemonize the process.
  -o [ --commands  ]        Parent stays alive and processes commands. 
  -m [ --mountpoint ] arg   Mount point where drive to be mounted.
  -k [ --commands_only ]    Daemon already started pass only commands
  -n [ --newuser ]          Switch if this is a new user to be registered.
  -s [ --savepassword ]     Save password in database.

pinephonepro-phosh:~$
```

SCREENSHOTS:

![20240210_06h47m24s_grim](https://github.com/mbohun/console-client/assets/1772897/b260b703-128e-4be5-a7a9-cb49db90a35a)
![20240210_06h49m54s_grim](https://github.com/mbohun/console-client/assets/1772897/ebc223ed-3b3b-40cd-ace6-02d7cac774ab)
![20240210_06h52m22s_grim](https://github.com/mbohun/console-client/assets/1772897/2bed8bbe-4dc9-4f24-8317-bca4965c12f1)
![20240210_06h54m13s_grim](https://github.com/mbohun/console-client/assets/1772897/36c27747-3fe5-4938-9bcf-d601723f44db)
![20240210_06h55m59s_grim](https://github.com/mbohun/console-client/assets/1772897/ede40adc-7430-448a-98ff-81eb2c2f9c9f)
![20240210_07h00m04s_grim](https://github.com/mbohun/console-client/assets/1772897/82e3a4c0-11fd-4aff-8722-2ecca23fd392)

## PinePhone1.2b
- DONE, upload screenshots

## PineTab2
## PineTab-V
## HiFive Unmatched
## Nezha D1
