# EFI IdeaPad 3 15ALC6 (Ryzen 5 5500U) - Opencore 

[🇺🇸 English Guide](#-english-guide) | [🇧🇷 Guia em Português](#-guia-em-português)

## 🇺🇸 English Guide

Hackintosh EFI for Lenovo IdeaPad 3 15ALC6 using OpenCore bootloader. (Tested mainly on macOS Sequoia 15.7.3. The original EFI supports Tahoe, so it's worth a shot, though I recommend Sequoia for better stability)

![Hackintosh Screenshot](images/print1.png)

## macOS Details

| Category                                               | Version                |
| :----------------------------------------------------- | :--------------------- |
| [OpenCore](https://github.com/acidanthera/OpenCorePkg) | 1.0.6                  |
| macOS support                                          | macOS 10.5 to macOS 26 |

## Hardware Specifications

| Category         | Part                               | Status |
| :--------------- | :--------------------------------- | :----: |
| Model            | Lenovo IdeaPad 3 15ALC6 82MFS00100 |   ✅   |
| CPU              | Ryzen 5 5500U                      |   ✅   |
| GPU              | AMD Radeon Graphics                |   ✅   |
| RAM              | 8GB (4GB soldered + 4GB SODIMM)    |   ✅   |
| Drive            | 256GB SSD M.2 2242 PCIe NVMe       |   ✅   |
| Audio            | Realtek ALC257                     |   ✅   |
| WiFi + Bluetooth | Qualcomm Atheros QCA6174           |   ❌   |
| Touchpad         | MSFT0001:00 06CB:CE2D              |   ✅   |

## Notes

- It is prefered to use macOS versions 15 and below for stability.
- Update your kexts if newer versions are available.
- Add `alcid=101` to `boot-args` for functional audio input and output.
- Use `MacBookPro16,3` (macOS 15 and below) or `MacBookPro16,2` (macOS 26 and below) [SMBIOS](https://github.com/corpnewt/GenSMBIOS).
- Speakers and headphone jack are broken on macOS 26, only HDMI audio is working.
- This EFI comes with `HoRNDIS.kext` to support USB Tethering.
- The built-in networking card is unsupported by MacOS.
- You may want to change your networking card or buy a USB WiFi adapter supported by [chris1111's driver](https://github.com/chris1111/Wireless-USB-OC-Big-Sur-Adapter).
- Set graphics memory to `2GB` through BIOS to avoid stutters.

## Credits

Base EFI by [@marcoxmediran](https://github.com/marcoxmediran/ideapad-3-15alc6-opencore)

**@clari** for teaching me the Hackintosh essentials ❤️

## 🇧🇷 Guia em Português


EFI Hackintosh para o Lenovo IdeaPad 3 15ALC6 usando o OpenCore (Pra ser sincero, só testei o macOS Sequoia 15.7.3. O cara que fez a EFI original falou que suporta Tahoe, então acho que dá pra arriscar, apesar de eu não ver muito motivo KKKKKKKKKKKK)

![Hackintosh Screenshot](images/print1.png)

## Detalhes do MacOS

| Categoria                                              | Versão                 |
| :----------------------------------------------------- | :--------------------- |
| [OpenCore](https://github.com/acidanthera/OpenCorePkg) | 1.0.6                  |
| Versão Suportada                                       | macOS 10.5 to macOS 26 |

## Especificações de Hardware

| Category         | Part                               | Status |
| :--------------- | :--------------------------------- | :----: |
| Modelo           | Lenovo IdeaPad 3 15ALC6 82MFS00100 |   ✅   |
| CPU              | Ryzen 5 5500U                      |   ✅   |
| GPU              | AMD Radeon Graphics                |   ✅   |
| RAM              | 8GB (4GB soldados + 4GB SODIMM)    |   ✅   |
| SSD              | 256GB SSD M.2 2242 PCIe NVMe       |   ✅   |
| Audio            | Realtek ALC257                     |   ✅   |
| WiFi + Bluetooth | Qualcomm Atheros QCA6174           |   ❌   |
| Touchpad         | MSFT0001:00 06CB:CE2D              |   ✅   |

## Notas

- É ALTAMENTE RECOMENDADO UTILIZAR VERSÕES DO MAC OS 15 PRA BAIXO PARA MELHOR ESTABILIDADE (Sequoia pra baixo).
- Atualize todos os kexts que tiverem versões novas.
- Adicione `alcid=101` no `boot-args` para saída e entrada de áudio funcionais.
- Use `MacBookPro16,3` (macOS 15 Sequoia pra baixo) ou `MacBookPro16,2` (macOS 26 Tahoe pra cima) [SMBIOS](https://github.com/corpnewt/GenSMBIOS).
- Tanto os alto-falantes como os fones de ouvido não tão saindo som no MacOS Tahoe, só o áudio por HDMI funciona.
- Essa EFI acompanha o `HoRNDIS.kext` para Ancoragem USB (basicamente usar o celular como um roteador com fio de internet, funciona que é uma beleza).
- A placa de rede nativa não é suportada pelo MacOS (acabei comprando um daqueles USB Hub Tipo C no Mercado Livre de uma marca chamado FlySea e tá funcionando perfeitamente).
- Defina a VRAM do Notebook (UMA Frame Buffer Size) para `2GB` na BIOS pra evitar problemas.

## Créditos

EFI Base por [@marcoxmediran](https://github.com/marcoxmediran/ideapad-3-15alc6-opencore)

**@clari** por me ensinar o básico de Hackintosh ❤️
