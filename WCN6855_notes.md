# QCNFA765/WCN6855 regulatory domain

## The problem

`/etc/conf.d/wireless-regdom` is set to `VN`, and Linux applies it, but the
card's firmware rejects it and keeps US rules:

```
$ iw reg get
global
country VN: ...
phy#0 (self-managed)
country US: ...

$ journalctl -b -k | grep ath11k
ath11k_pci 0000:01:00.0: Failed to set the requested Country regulatory setting
```

Don't set Linux to `US` to make the two match. Recheck after updating
`linux`, `linux-firmware-atheros`, `wireless-regdb` or the BIOS; the issue is
fixed when `phy#0` shows `country VN`.

Client mode is fine: the router picks the channel. It only matters when the
laptop is the access point (hotspot).

## Hotspot channels

Pick a fixed channel in the connection's Wi-Fi tab in Plasma's network settings
(band and channel). Never leave the channel on automatic, because the firmware
may pick a channel that is only legal in the US.

| Channels | Use for hotspot? | Why |
|---|---|---|
| 2.4 GHz: 1, 6, 11 | Yes | Legal under both VN and US rules |
| 5 GHz: 36–48 | Yes, indoors | No radar detection; indoor-only, 23 dBm in VN |
| 5 GHz: 52–64, 100–144 | No | Need radar detection (DFS), not trustworthy with the wrong country |
| 5 GHz: 149–165 | Yes | No radar detection, no indoor-only restriction, 30 dBm in VN |
| 6 GHz | No | See below |

Use 20 MHz width if possible.

## 6 GHz (Wi-Fi 6E/7)

Vietnam opened 5925–6425 MHz in May 2025 (Circular 01/2025/TT-BKHCN): indoor
only, max 200 mW (23 dBm) EIRP and 10 dBm/MHz. 6425–7125 MHz is still not
allowed. Equipment standard QCVN 136:2025/BKHCN applies from 1 Jan 2027.

Using 6 GHz as a client with a router certified for Vietnam is fine. Don't use
6 GHz for the laptop's hotspot:

* The US firmware rules offer channels up to 7125 MHz, which is illegal in
  Vietnam.
* Linux's transmit-power limit can't enforce the 10 dBm/MHz power-density limit.
* Android only joins 6 GHz networks that use WPA3 only, not WPA2/WPA3 mixed.

## Sources

Secondary summaries; the official texts were not checked.

* [Vietnam spectrum plan](https://thuvienphapluat.vn/van-ban/Cong-nghe-thong-tin/Quyet-dinh-37-2025-QD-TTg-Quy-hoach-pho-tan-so-vo-tuyen-dien-quoc-gia-675645.aspx)
* [5 GHz limits, Circular 08/2021 Annex 10](https://luatminhkhue.vn/mang-noi-bo-khong-day-duoc-mien-giay-phep-su-dung-tan-so-vo-tuyen-dien-phai-dap-ung-dieu-kien-ky-thuat-va-khai-thac-gi.aspx)
* [6 GHz, Circular 01/2025](https://www.tuvsud.com/en/knowledge-hub/technical-updates/consumer-products-and-retail-essentials/vietnam-circular-no-012025tt-bkhcn-updates-regulations)
* [QCVN 136:2025/BKHCN](https://extendmax.vn/qcvn-136-2025-bkhcn-quy-chuan-ve-phat-xa-cho-wifi-6ghz)
