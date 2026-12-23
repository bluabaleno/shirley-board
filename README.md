# Shirley Board · 廣東話溝通板

[Open Shirley Board](https://bluabaleno.github.io/shirley-board/) · [Download the offline board](https://github.com/bluabaleno/shirley-board/releases/latest/download/shirley-board.html)

指住圖片，或者輕觸聽廣東話。每張卡都有繁體中文、英文同粵拼。請給對方時間回應，再確認意思。按「幫我」只會播放聲音，唔會通知其他人。

Point to a picture or tap it to hear Cantonese. The board includes 137 entries with Traditional Chinese, English and Jyutping. Give the person time to respond and check that you understood. **Help plays a phrase only. It cannot call for assistance.** This is a communication aid, not a clinical assessment or emergency service. Language and pronunciation vary. Check the words with the person who will use them.

## Use the board

- Start with Essentials. Use **I need…** for food, water, bathroom, repositioning, pain and help. Tap **Back to board** to resume.
- Settings offers 2, 4, 6 or 12 cards per page, column choices, shuffle and print. Try two choices for a less crowded screen. Pictures only hides captions during practice. Select a card and choose Large text to replay it in a larger view.
- For offline use, download the HTML file and open it in a browser. Everything including audio is embedded. Some mobile file viewers disable scripts. Test in airplane mode before relying on it, or print a paper copy using Settings. Camera access may require HTTPS.
- The mirror requests video only when enabled. It stops when the page is hidden. The board does not record, upload or persist selections, use analytics or require an account. GitHub may log visits to the hosted page. Use the downloaded file for local use.

## Make your own version

Download index.html and edit a copy in a UTF-8 text editor. Open the saved file in a browser to test. No build or dependencies are required. Keep personal material on your device. Public forks, commits and Pages sites can expose even deleted content.

1. Find `const essentials=` and change the six English keys to match existing `en` fields exactly. For example replace `'Stop'` with `'Water'`. The order sets the positions. Edit `bedsideCards` for the I need panel.
2. Find `const data=[`. Each line is a card. Edit `zh`, `jy` and `en` together, updating any matching shortcut keys. Use unique English keys. To move a card between topics, change its `cat` to another existing category. Keep the row in place.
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

The MIT license permits adaptation and redistribution. Include the license notice with copies.
