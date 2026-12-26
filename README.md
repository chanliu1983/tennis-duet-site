# Tennis Duet — Support, Privacy & Marketing

Doubles on court. A duet off it. A 2v2 campus tennis game for iPhone and iPad with club bonds, a branching story, elemental racket specials, and ten four-lane piano duet stages. A **Tactic Master** production.

**The `store/` folder is the public web presence.** It is designed to be published at the root of a standalone public repository, `chanliu1983/tennis-duet-site`, so App Store reviewers and players get a public support page and a public issue tracker without access to the private game repository. All page links, icons, images, and `site.webmanifest` paths are relative, so the same files also work from a subfolder Pages URL.

---

## Pages

| | |
|---|---|
| **Marketing / support page** | <https://chanliu1983.github.io/tennis-duet-site/> |
| **Privacy policy** | <https://chanliu1983.github.io/tennis-duet-site/privacy.html> |
| **Issue tracker** | <https://github.com/chanliu1983/tennis-duet-site/issues> |

Both HTML pages are self-contained static files. No cookies, no trackers, no analytics, no external fonts, no third-party requests. Both include an English / 中文 toggle (saved only in the browser's `localStorage`).

---

## Publishing as `tennis-duet-site` (one-time setup)

`footboot` is a private repository, so its Pages URL and issue tracker are not public to testers. Use a separate public repo exactly like `spacefight-site`:

```bash
# from the game repository root, after capturing fresh screenshots (see below)
mkdir -p /tmp/tennis-duet-site-publish
rsync -a --delete --exclude 'app_store.md' --exclude 'testflight.md' store/ /tmp/tennis-duet-site-publish/
cd /tmp/tennis-duet-site-publish
git init -b main
git add .
git commit -m "Publish Tennis Duet release site"
git remote add origin https://github.com/chanliu1983/tennis-duet-site.git
# create the public repo once: gh repo create chanliu1983/tennis-duet-site --public
git push -u origin main
```

Then on GitHub → `chanliu1983/tennis-duet-site` → **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`. Once `https://chanliu1983.github.io/tennis-duet-site/` and `/privacy.html` load in a private browser window, paste them into App Store Connect as **Support / Marketing URL** and **Privacy Policy URL**.

For ongoing updates, copy the changed files from `store/` into the `tennis-duet-site` checkout and push them (keep `app_store.md` and `testflight.md` out of the public repo if you prefer — they are release notes for the developer).

---

## Reporting a problem / 反馈问题

**Open an issue:** <https://github.com/chanliu1983/tennis-duet-site/issues/new>

You may write in **English or 中文**. Please include:

1. **Device** — iPhone or iPad model and iOS/iPadOS version.
2. **Game version** — version and build number (see TestFlight or the App Store page).
3. **Where you were** — exhibition tennis, story chapter, campus, duet, Game Center, or LAN.
4. **What you did, and what happened instead.**
5. **A screenshot or short recording**, if it is a visual or layout issue.

---

## Screenshots & artwork

App Store captures come straight from the current game through `tools/capture_store_shots.sh` in the game repository — never hand-edited UI mockups:

| Set | Folder | Pixel size | Notes |
|---|---|---|---|
| iPhone (large Dynamic Island) | `screenshots/` (`01-menu.png` … `06-duet.png`) | 2868×1320 | Landscape RGB PNG, safe-area margins applied |
| iPad (13-inch) | `screenshots/ipad/` | 2752×2064 | Landscape 4:3 RGB PNG |
| Contact sheet | `screenshots/CONTACT_SHEET.png` | overview grid | All six shots at a glance |

The six shots are: main menu with the live cast, the Chapter 1 teddy-bear story scene, campus bond talk with the heart meter, tactical arc aiming, a Blaze Drive special banner, and a four-lane duet stage.

Web JPEG re-encodes of those shots live under `assets/gallery/` so the page loads fast. Site icons (`favicon.ico`, `favicon-32.png`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`) are derived from `assets/ios/icon_1024.png`. `assets/og-cover.jpg` is the 1200×630 social preview card. The Game Center art (2 leaderboards and 12 achievements, 1024×1024 PNG) lives in `game_center/`, and `marketing/` holds release-promotion material including the TestFlight beta-tester post draft (`testflight-beta-post.md`).

---

## The game in one paragraph

Tennis Duet (中文名：校园网球恋曲) is a landscape 2v2 doubles tennis, university club, and rhythm game for iPhone and iPad. You never move athletes directly: one drag places the shot's arc and landing point, and one tap on the timing bar sets its quality, while four members of a university club run themselves across the court. Between matches you walk the 3D campus as club captain, train Lily, Nikaido, Shinomiya and Nanami, equip elemental rackets (fire, wind, ice) with kanji specials and attribute counters, give gifts and build bonds that reach the court, play a prologue plus multi-chapter branching story with branching romance endings that carry back into campus life, and play four-lane piano duets across ten songs on ten modelled stages. A seven-round league season with rollover, offline AI play, LAN doubles, and optional Game Center leaderboards, twelve achievements and 1v1 matchmaking/invitations round it out — with no ads, no in-app purchases, no tracking, and both English and Chinese interfaces.

---

<div lang="zh-Hans">

# 校园网球恋曲（Tennis Duet）—— 支持、隐私与官网

场上双打弧线，场下钢琴二重奏。一款为 iPhone 和 iPad 横屏设计的 2v2 大学网球游戏：社团羁绊、分支剧情、元素球拍必杀，以及十首四轨钢琴合奏。由 **Tactic Master** 出品。

`store/` 目录就是完整的公开门面，可原样发布到独立公开仓库 `chanliu1983/tennis-duet-site`（方法见上文英文部分），这样 App Store 审核员和玩家无需访问私有游戏仓库，就能打开支持页面、隐私政策并提交公开 issue。

## 页面

- **官网：** <https://chanliu1983.github.io/tennis-duet-site/>
- **隐私政策：** <https://chanliu1983.github.io/tennis-duet-site/privacy.html>
- **问题反馈：** <https://github.com/chanliu1983/tennis-duet-site/issues>

页面为纯静态文件，无 Cookie、无统计、无外部字体。中英文切换按钮保存在浏览器本地 `localStorage`。反馈问题时中英文皆可，请注明设备型号、iOS 版本、游戏版本号与复现步骤。

</div>

© 2026 Lei Liu. All rights reserved.
