# Shirley Board · 廣東話溝通板

[Open Shirley Board](https://bluabaleno.github.io/shirley-board/) · [Download the offline board](https://github.com/bluabaleno/shirley-board/releases/latest/download/shirley-board.html)

指住圖片，或者輕觸聽廣東話。每張卡都有繁體中文、英文同粵拼。請給對方時間回應，再確認意思。按「幫我」只會播放聲音，唔會通知其他人。

Point to a picture or tap it to hear Cantonese. The board includes 162 entries with Traditional Chinese, English and Jyutping. Give the person time to respond and check that you understood. **Help plays a phrase only. It cannot call for assistance.** Use this as a communication aid. It cannot assess a condition or contact emergency services. Language and pronunciation vary. Check the words with the person who will use them.

## Practise together · 一齊練習

[King Gai · 傾吓偈](https://king-gai-together.wenwei-xu-whales.chatgpt.site/) uses matching illustrations for Cantonese listening games, conversations and picture practice. Use one screen or pair a guide’s phone with a second screen. The apps are separate. Opening King Gai shares no selections from this board. [King Gai source](https://github.com/bluabaleno/king-gai).

## Use the board

- Start with **Essentials**. Tap **I need…** for food, water, bathroom, repositioning, pain and help. Tap **Back to board** to resume.
- Open **Settings → Two stacked cards** for a top and bottom choice. Choose **Settings → Choose two pictures** to pick the two cards to show first. Try [Eat and Sleep](https://bluabaleno.github.io/shirley-board/?layout=stacked&pair=eat,sleep#actions).
- Choose one to four columns. Use **Browse → Scroll all** for a continuous list or **Pages** for 2, 4, 6 or 12 cards at a time. With two stacked cards, an odd last card has the preceding picture for comparison. **Pictures only** hides captions. Tap a card and choose **Large text** to replay the words.
- **Quiz** plays a prompt and shows two pictures. With one column they appear at the top and bottom. With more columns they appear side by side. **Choose pictures** sets a specific pair. After a tap, choose **Switch places** or **Switch sides** to repeat the prompt in the opposite position. **Next** continues in mixed order. You can retry, skip or stop. After six prompts, compare first taps across positions. Leaving the quiz clears the results.
- In [Time & place](https://bluabaleno.github.io/shirley-board/#time-place), tap the question to hear it in Cantonese. Choose **Places**, [Days](https://bluabaleno.github.io/shirley-board/#weekdays) or [Months](https://bluabaleno.github.io/shirley-board/#months). Use **Show today** to reveal the device's local date. The board does not determine your location.
- Use **Settings → Print vocabulary** for a paper copy. To use the board offline, download the HTML and open it in a browser. Cards and speech are embedded. Some file viewers disable scripts. Check the copy in airplane mode before relying on it.

「設定」內可揀上下兩張圖片，亦可以按「Choose two pictures」自己揀兩張。想睇晒同一類嘅卡，可以揀「Scroll all」。去「時間地點」輕觸問題就可以聽廣東話。揀「星期」或「月份」之後，按「Show today」就可以睇今日嘅日期。

## Mirror and practice recordings

Use the HTTPS site in Safari or Chrome for the camera and microphone. The optional mirror shows a live preview and requests video only. **Record practice** is a separate control. Get permission from everyone involved before recording. Choose **Audio** for the microphone or **Video** for the front camera and microphone. Use **Stop recording** to review the clip, then **Save**, **Share** where supported, or **Discard**. Recording stops when you open Quiz, open I need… or hide the page.

The board keeps a single clip in the current tab's memory. Save a copy before reloading or leaving. Discard removes the in-page clip. It leaves copies you already saved or shared alone. The board does not upload recordings, save selections, run analytics or require an account. GitHub may log visits to the hosted site.

開鏡頭照鏡唔會自動錄影。錄音或錄影前請先徵得同意。按「Record practice」，揀「Audio」錄音或「Video」錄影。停止後可以重播。離開或重新載入前請儲存需要嘅片段。溝通板唔會上載錄音或影片。

## Make your own version

Download index.html and edit a copy in a UTF-8 text editor. Open the saved file in a browser to test. No build or dependencies are required. Keep personal material on your device. Public forks, commits and Pages sites can expose even deleted content.

1. Find `const essentials=` and change the six English keys to match existing `en` fields exactly. For example replace `'Stop'` with `'Water'`. The order sets the positions. Edit `bedsideCards` for the I need panel.
2. Find `const data=[`. Each line is a card. Edit `zh`, `jy` and `en` together, updating any matching shortcut keys. Use unique English keys. To move a card between topics, change its `cat` to another existing category. Keep the row in place. For Time & place, set the topic to one of places, days or months. The questions use the matching keys in the topics, promptJyutping and promptAudio objects.
3. Each card matches the same row number in `const cantoneseAudio=[`. To add a card, append an object and a corresponding quoted MP3 data URL to the respective arrays, separating entries with commas. Example card using a simple symbolic illustration

   ```json
   {"cat":"Everyday objects","en":"Tea","zh":"茶","jy":"caa4","svg":"<svg viewBox='0 0 120 108'><text x='25' y='75' font-size='60'>🍵</text></svg>"}
   ```

   Convert your own rights-cleared MP3 to a quoted line with Python 3

   ```sh
   python3 -c 'import base64,json; print(json.dumps("data:audio/mpeg;base64,"+base64.b64encode(open("tea.mp3","rb").read()).decode()))'
   ```

   SVG is inserted as HTML. Only use trusted static markup. Optional `art` takes a WebP data URL. Removing it reveals the SVG fallback.
4. Check every changed card, including audio, print, shortcuts, phone and tablet views. For a public copy, update the GitHub and download links, then enable GitHub Pages from the root of your own main branch.

Corrections and accessible design improvements are welcome. Include the card, proposed wording, Jyutping and any audio change needed. Leave personal information out of issues and examples. No institutional endorsement is implied.

## License and audio credits

The software is available under the [MIT license](LICENSE). Include its notice when redistributing a copy.

The Cantonese syllable recordings in **Time & place**, including the three questions, **聽** and **聽我講** are by [粵音資料集叢](https://github.com/jyutnet/jyutnet-cantonese-syllables/tree/63cfcef984350adf691b4bef0a0c067f755d3993) (KT, sound/kt), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). These human recordings were trimmed, cleaned, adjusted for pace and volume, combined for practice, and converted to MP3. Keep this credit, source, license link and change information when reusing them.
