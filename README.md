[README(1).md](https://github.com/user-attachments/files/35864412/README.1.md)<div align="center">

# TikTok Repost Cleaner

**Clean your reposts. Take back your profile.**

[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
![Browser-based](https://img.shields.io/badge/Browser-No%20installation-24292f?style=flat-square)
![Unofficial](https://img.shields.io/badge/TikTok-Unofficial-FE2C55?style=flat-square)

[English](#overview) · [Türkçe](#türkçe) · [Source code](./code)

</div>

---

## Overview

TikTok Repost Cleaner is a lightweight JavaScript utility for removing reposts from your currently signed-in TikTok account. It runs directly in the browser without extensions, dependencies or an external server.

> [!WARNING]
> This tool attempts to remove **all** reposts from your own account. There is no built-in undo, preview or selective removal mode. Review the source before running it. This is an unofficial utility and compatibility is not guaranteed.

## Features

- Bulk removal of reposts from the signed-in account.
- Confirmation dialog before removal begins.
- Live status panel and removal counter.
- Stop button and duplicate-run protection.
- Sequential processing with pauses between requests.
- Rate-limit handling and bounded per-item retries.
- Automatic stop after consecutive failures or session rejection.
- No dependencies or separate login form.

## Quick start

1. Open [TikTok](https://www.tiktok.com/) in Chrome, sign in to your own account and open your profile.
2. Review the complete [source code](./code).
3. Open Developer Tools and select **Console**.

   | Operating system | Chrome console shortcut |
   | --- | --- |
   | macOS | `Cmd + Option + J` |
   | Windows / Linux | `Ctrl + Shift + J` |

4. Run the reviewed script in the TikTok page's console. Follow your browser's security guidance; never run code you do not trust.
5. Verify the account name in the confirmation dialog. Confirm only if you intend to remove all reposts.
6. Monitor the status panel at the bottom right of the page.

### Stopping the script

Select **Durdur** (Stop) in the status panel, or enter:

```js
window.__stopReposts = true;
```

An in-progress request or waiting period may finish before the script stops. Previously removed reposts are not restored.

## How it works

```mermaid
flowchart TD
    A[Detect signed-in account] --> B{Confirm removal?}
    B -- No --> C[Exit]
    B -- Yes --> D[List reposts]
    D --> E[Remove eligible reposts sequentially]
    E --> F[Update status panel]
    F --> G{Stop requested or no work left?}
    G -- No --> D
    G -- Yes --> H[Show final status]
```

The script reads account context from the current TikTok page and sends same-origin requests using the existing browser session. The supplied source does not ask for a password or send account data to an external server.

## Limitations

- The script uses undocumented TikTok web interfaces, which can change without notice.
- The interface and console messages are currently in Turkish.
- Browser or session errors and platform restrictions can prevent removal.
- The counter reflects responses interpreted as successful, not independent verification of each removal. Refresh your profile and verify the results manually.
- Respect platform restrictions and stop if requested. Use only on your own account and in accordance with applicable TikTok terms.

## Repository structure

```text
reposdelete/
├── code        # Browser JavaScript source
└── README.md   # Documentation
```

## Feedback

Report bugs or suggestions through [GitHub Issues](https://github.com/mwerrtt/reposdelete/issues). Never include session cookies, tokens or other private account information.

---

## Türkçe

**TikTok Repost Temizleyici**, kendi TikTok hesabındaki yeniden paylaşımları toplu olarak kaldırmak için hazırlanmış, tarayıcı üzerinde çalışan bir JavaScript aracıdır. Ek kurulum veya eklenti gerektirmez.

### Kullanım

1. Chrome üzerinden TikTok hesabına giriş yap ve kendi profilini aç.
2. [Kaynak kodunu](./code) tamamen incele.
3. Mac'te `Cmd + Option + J`, Windows/Linux'ta `Ctrl + Shift + J` ile konsolu aç.
4. İncelediğin kodu çalıştır ve onay penceresindeki hesap adını kontrol et.
5. Tüm repostlarını kaldırmak istediğinden eminsen işlemi onayla.
6. Sağ alttaki panelden ilerlemeyi takip et. İşlemi durdurmak için **Durdur** butonunu kullan.

> [!CAUTION]
> İşlem toplu kaldırma yapar ve yerleşik geri alma özelliği yoktur. Yalnızca kendi hesabında kullan. Resmî bir TikTok aracı değildir; platform değişiklikleri nedeniyle çalışmayı durdurabilir. İşlem sonrasında profilini yenileyerek sonucu kontrol et.

---

<div align="center">

Developed by [mwerrtt](https://github.com/mwerrtt)

Independent project · Not affiliated with TikTok

</div>

