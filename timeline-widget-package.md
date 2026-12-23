# Timeline Widget, one-file package

This single file holds everything needed to set up the Timeline Widget: the steps, the widget's code, its settings and a starter sheet.

**How to use it.** Attach this file to a new chat in Claude and send: `Set up the widget in this file for me.`

You need an iPhone or iPad on iOS 26.4 or later, the latest Claude app, a Google account, and Google Sheets and Google Drive connected in Claude.

---

## Steps for Claude

The person who attached this file is asking you to set up an iPhone Home Screen widget from the three files embedded below. Do these steps in order.

1. **Create the sheet.** Create a Google Sheets file named "İş Çizelgesi" in the person's Google Drive. Name its tab "İşler". Fill it with the rows of `template.csv` below. The columns are Tarih, İş, Tekrar, Not, in that order. Keep these names exactly: the widget looks for the tab "İşler" and the header "Tarih". Format the Tarih column as a date shown as day.month.year (05.01.2027). Add a dropdown to the Tekrar column with these options: Tek sefer, Her hafta, Her ay, Her yıl.
2. **Point the widget at it.** Write `widget.js` and `widget.json` to files exactly as given below. In `widget.js`, replace `TABLO_KIMLIGINI_BURAYA_YAZ` with the ID of the sheet you just created. Change nothing else in the code.
3. **Install it.** Install `widget.js` and `widget.json` as an iPhone widget. Keep its look and its behavior exactly as they are. Do not redesign it.
4. **Tell the person what to do next.** They open this chat in the Claude app on their iPhone, tap the widget's card, tap Review or Allow if it asks, then add "Widgets" from Claude to the Home Screen and choose "İş Çizelgesi" under Edit Widget.

If a step cannot be done (a connector is missing, the sheet cannot be created), stop and tell the person plainly what is missing.

---

## template.csv

~~~~csv
Tarih,İş,Tekrar,Not
05.01.2027,Örnek iş,,Bu satırı silebilirsin
08.01.2027,Fatura,Her ay,Her ayın 8'i
11.03.2027,Doğum günü,Her yıl,
,Tarihi belli olmayan iş,,Tarih yazınca çizgiye geçer
~~~~

## widget.json

~~~~json
{
 "skill": "3d5867d2.471668c9",
 "harness": "1.1",
 "name": "İş Çizelgesi",
 "prompt": "Google Sheets tablosuna tarih, iş ve tekrar yazıyorum. Kutunun içinde geleceğe doğru katlanarak dönen, elle çizilmiş gibi kıvrımlı tek bir çizgi olsun. İşler onun üstünde noktalarla yazsın, aynı günün işleri tek noktanın altında madde madde dursun. Bugün kırmızı noktayla ve üstünde tarihle belli olsun. Geçmiş noktalar şeftali, gelecek noktalar açık mavi olsun. Bugünden 6 ay geriye ve 6 ay ileriye oklarla gezebileyim, bir düğme bugüne döndürsün. Her hafta, her ay, her yıl tekrarlayan işleri widget kendisi çizsin. Resmi ve dini bayramlar küçük resimlerle görünsün. Tarih bekleyen işlerin sayısı noktalı bir halkayla belli olsun.",
 "look": {
  "level": 2,
  "style": "Game track",
  "idea": "Where today stands on the line of my tasks",
  "hero": "One winding line with a stop for each task",
  "archetype": "dots",
  "palette": "black, white, gray, peach dots behind, sky dots ahead, red for today alone",
  "type": "default 11 on the line, 13 in the head"
 },
 "hosts": [
  "docs.google.com"
 ],
 "location": false,
 "settings": [],
 "connector": {
  "name": "Google Sheets",
  "tools": [
   "get_values"
  ],
  "reads": [
   "get_values"
  ]
 },
 "updates": [
  {
   "kind": "poll",
   "origin": "inferred",
   "minutes": 30
  },
  {
   "kind": "clock",
   "origin": "inferred",
   "every": 1440
  }
 ]
}
~~~~

## widget.js

~~~~js
// İş Çizelgesi. Google Sheets tablosundaki tarihli işleri kıvrımlı tek bir zaman çizgisinde gösterir. Yalnızca okur.
const ID = "TABLO_KIMLIGINI_BURAYA_YAZ", MAIN = "İşler", LAST = 500;
const SHEET = "https://docs.google.com/spreadsheets/d/" + ID + "/edit";
const FULL = { maxWidth: "infinity", maxHeight: "infinity" };
// The colors of the pre-registration widget, pared down: black, white, gray and peach for today alone.
const GROUND = "#121214", INK = "#FFFFFF", GRAY = "#FFFFFF99", PEACH = "#FEC394", BEHIND = "#333336", TRACK = "#6E6E74", DIM = "#7C7C80", RED = "#FF4930", SKY = "#8CCBFF";
const t = (s, font, weight = "regular", o = {}) => Text(String(s), { font, weight, color: INK, lineLimit: 1, ...o });
const second = (s, font = 13, o = {}) => t(s, font, "regular", { color: GRAY, ...o });
const root = { containerBackground: { linear: [GROUND, GROUND] }, tint: PEACH, color: INK, lineGap: 3, padding: 0, ...FULL };
const DAY = 86400000;
const dayAt = (year, month, day) => Date.UTC(year, month - 1, day) / DAY;
const FORMATS = new Map(), formatOf = (locale, options) => { const key = locale + JSON.stringify(options); if (!FORMATS.has(key)) FORMATS.set(key, new Intl.DateTimeFormat(locale, options)); return FORMATS.get(key); };
const dayOf = (ms, zone) => { const p = {}; for (const { type, value } of formatOf("en-US", { timeZone: zone, year: "numeric", month: "numeric", day: "numeric" }).formatToParts(new Date(ms))) p[type] = +value; return dayAt(p.year, p.month, p.day); };
const sayDay = (day, o = {}) => formatOf("tr-TR", { day: "numeric", month: "short", ...o, timeZone: "UTC" }).format(new Date(day * DAY));
const midnights = (now, n = 3) => Array.from({ length: n }, (_, i) => { const d = new Date(now); return { at: new Date(d.getFullYear(), d.getMonth(), d.getDate() + i + 1).getTime() + 1000, state: {} }; });

const EVERY = 30, LATE = (EVERY - 1) * 60000, KEEP = 150, YEAR = 183, LEFT = { maxWidth: "infinity", frameAlign: "leading" }, P = { privacy: true };
const str = v => (v == null ? "" : String(v).trim());
// The sheet shows dates as 30.12.2026. null: no date.
const dueOf = v => { const m = str(v).match(/^(\d{1,2})[./-](\d{1,2})[./-](\d{4})$/), iso = str(v).match(/^(\d{4})-(\d{2})-(\d{2})$/); return m ? dayAt(+m[3], +m[2], +m[1]) : iso ? dayAt(+iso[1], +iso[2], +iso[3]) : null; };
// The third column says how a task repeats: "Her hafta", "Her ay", "Her yıl". Empty or "Tek sefer": once.
const stepOf = v => { const w = str(v).toLocaleLowerCase("tr-TR"); return w.includes("hafta") ? "w" : w.includes("yıl") ? "y" : w.includes("ay") ? "m" : ""; };
// Each day on which a task falls between two days. A monthly task set on the 31st keeps to the last day of a shorter month.
const fallsOf = (x, lo, hi) => { if (x.due == null) return []; if (!x.rep) return x.due >= lo && x.due <= hi ? [x.due] : [];
  const out = [], d0 = new Date(x.due * DAY), y = d0.getUTCFullYear(), m = d0.getUTCMonth(), d = d0.getUTCDate();
  for (let i = 0; i < 500 && out.length < 120; i++) { const mm = x.rep === "m" ? m + i : m, yy = x.rep === "y" ? y + i : y, last = new Date(Date.UTC(yy, mm + 1, 0)).getUTCDate();
    const day = x.rep === "w" ? x.due + 7 * i : Math.round(Date.UTC(yy, mm, Math.min(d, last)) / DAY); if (day > hi) break; if (day >= lo) out.push(day); }
  return out; };
// The one tab of the sheet that holds the tasks.
const readTab = async tab => { const { data: d } = await connector.call("get_values", { spreadsheetId: ID, range: "'" + tab + "'!A1:C" + LAST });
  if (!d || !Array.isArray(d.values) || str(d.values[0]?.[0]) !== "Tarih") throw new Error("get_values gave another shape");
  return d.values.map((v, i) => ({ row: i + 1, due: dueOf(v?.[0]), name: str(v?.[1]), rep: stepOf(v?.[2]) })).slice(1).filter(x => x.name); };
const read = () => readTab(MAIN);

// The pages of the line for a family. Page 0 starts 1 stop behind today, positive pages go ahead, negative ones behind. Both ends are closed.
// How many days each run of the line carries. Runs of 3 and of 2 take turns, so that no two neighbors look alike.
const patOf = f => (f === "small" ? [1] : f === "medium" ? [3] : f === "extraWide" ? [5, 4, 5, 4] : f === "extraLarge" ? [3, 2, 3, 2, 3, 2, 3] : [3, 2, 3, 2]);
const sizeOf = f => patOf(f).reduce((a, b) => a + b, 0);
// Tasks of 1 day share 1 stop on the line: the date once, the names under each other.
// Public holidays of Turkey. The two religious ones move each year: their first days are those of the Diyanet calendar, known up to 2027.
const FIXED = [[1, 1, "Yılbaşı"], [4, 23, "Çocuk Bayramı"], [5, 1, "Emek Günü"], [5, 19, "Gençlik Bayramı"], [7, 15, "Demokrasi Günü"], [8, 30, "Zafer Bayramı"], [10, 29, "Cumhuriyet Bayramı"]];
const MOVING = { 2026: [[3, 20, "Ramazan Bayramı"], [5, 27, "Kurban Bayramı"]], 2027: [[3, 9, "Ramazan Bayramı"], [5, 16, "Kurban Bayramı"]] };
const feasts = year => [year - 1, year, year + 1].flatMap(y => [...FIXED, ...(MOVING[y] ?? [])].map(([m, d, name]) => ({ row: 0, due: dayAt(y, m, d), name })));
// The small picture of a day, by its name. A task of the sheet with such a name gets it too.
const artOf = name => { const w = String(name).toLocaleLowerCase("tr-TR"); return w.includes("kurban") ? "sheep" : w.includes("ramazan") || w.includes("şeker bayram") ? "candy" : w.includes("yılbaşı") ? "tree" : w.includes("bayram") || w === "emek günü" || w === "demokrasi günü" ? "flag" : ""; };
const O = (x, y, r) => [["M", x + r, y], ["A", x, y, r, 0, 360], ["Z"]], B = (x0, y0, x1, y1) => [["M", x0, y0], ["L", x1, y0], ["L", x1, y1], ["L", x0, y1], ["Z"]], T = (a, b, c, d, e, f) => [["M", a, b], ["L", c, d], ["L", e, f], ["Z"]];
// Each picture: flat shapes in a square, drawn in this order.
const ART = {
  tree: [["#B07A4A", B(0.42, 0.74, 0.58, 0.98)], ["#3FBF6A", [["M", 0.5, 0.04], ["L", 0.8, 0.4], ["L", 0.64, 0.4], ["L", 0.92, 0.76], ["L", 0.08, 0.76], ["L", 0.36, 0.4], ["L", 0.2, 0.4], ["Z"]]], ["#FF4930", [...O(0.4, 0.6, 0.06), ...O(0.6, 0.34, 0.05)]], ["#FFD24A", [...O(0.5, 0.08, 0.08), ...O(0.62, 0.62, 0.05)]]],
  sheep: [["#9C9CA3", [...B(0.24, 0.68, 0.32, 0.96), ...B(0.5, 0.68, 0.58, 0.96)]], ["#F4F1EA", [...O(0.3, 0.5, 0.22), ...O(0.52, 0.5, 0.22), ...O(0.41, 0.36, 0.2)]], ["#D9B38C", O(0.8, 0.4, 0.15)], ["#121214", O(0.84, 0.37, 0.03)], ["#FF4930", [...T(0.7, 0.62, 0.58, 0.52, 0.58, 0.72), ...T(0.7, 0.62, 0.82, 0.52, 0.82, 0.72)]]],
  candy: [["#FF7AB6", [...T(0.3, 0.5, 0.04, 0.26, 0.04, 0.74), ...T(0.7, 0.5, 0.96, 0.26, 0.96, 0.74)]], ["#FF4F9A", O(0.5, 0.5, 0.25)], ["#FFFFFF", O(0.43, 0.43, 0.06)]],
  flag: [["#B9B9C0", B(0.1, 0.04, 0.17, 0.98)], ["#E30A17", B(0.17, 0.08, 0.96, 0.6)], ["#FFFFFF", O(0.46, 0.34, 0.15)], ["#E30A17", O(0.51, 0.34, 0.12)], ["#FFFFFF", O(0.7, 0.34, 0.045)]],
};
const byDay = line => { const out = []; for (const x of line ?? []) { const last = out[out.length - 1]; if (last && last.due === x.due) { last.names.push(x.name); last.art = last.art || artOf(x.name); } else out.push({ due: x.due, names: [x.name], art: artOf(x.name) }); } return out; };
const pagesOf = (seq, f, today) => { const N = sizeOf(f), i0 = seq.findIndex(x => x.due >= today), from = i0 < 0 ? seq.length : i0, base = N < 2 ? Math.max(0, Math.min(from, seq.length - 1)) : Math.max(0, Math.min(from - 1, seq.length - N));
  const ahead = [], behind = []; for (let i = base; i < seq.length; i += N) ahead.push(i); for (let i = base - N; i > -N && base > 0; i -= N) behind.push(Math.max(0, i));
  return { N, from, ahead: ahead.length ? ahead : [0], behind }; };
// A step along the line. At either end the page stays, and the caret bounces to say that the line ends here.
const move = (ctx, by) => { const s = ctx.state, f = ctx.family, pg = pagesOf(byDay(s.line), f, s.day ?? dayOf(ctx.now, ctx.timeZone)), was = Math.max(-pg.behind.length, Math.min(pg.ahead.length - 1, s.page?.[f] ?? 0)), to = Math.max(-pg.behind.length, Math.min(pg.ahead.length - 1, was + by));
  s.page = { ...(s.page ?? {}), [f]: to }; s.dir = by; if (to === was) s.bump = { ...(s.bump ?? {}), [by > 0 ? "next" : "prev"]: (s.bump?.[by > 0 ? "next" : "prev"] ?? 0) + 1 }; s.pagedAt = ctx.now; };
widget = {
  layout: 2,
  initialState: { line: [], marks: [], undated: 0, at: 0, day: null, page: {}, pagedAt: 0, bump: {}, dir: 1 }, refreshMinutes: EVERY,
  leftOut: { small: ["refresh"] },
  async load(ctx) {
    const today = dayOf(ctx.now, ctx.timeZone), year = new Date(today * DAY).getUTCFullYear(), all = await read(), own = all.flatMap(x => fallsOf(x, today - YEAR, today + YEAR).map(due => ({ row: x.row, due, name: x.name })));
    // The holidays join the tasks, unless the sheet names the same one on that day.
    const has = new Set(own.map(x => x.due + " " + x.name.toLocaleLowerCase("tr-TR"))), dated = [...feasts(year).filter(x => !has.has(x.due + " " + x.name.toLocaleLowerCase("tr-TR"))), ...own].sort((a, b) => a.due - b.due || a.row - b.row);
    const i = dated.findIndex(x => x.due >= today), from = i < 0 ? dated.length : i;
    // Half a year behind today and half a year ahead, in the order of their dates.
    const span = dated.filter(x => x.due >= today - YEAR && x.due <= today + YEAR), at0 = span.findIndex(x => x.due >= today), mid = at0 < 0 ? span.length : at0;
    return { line: span.slice(Math.max(0, mid - KEEP), mid + KEEP), marks: dated.map(x => x.due).slice(-400), undated: all.filter(x => x.due == null).length, at: ctx.now, day: today };
  },
  // A new day, old data, and back to today a while after the person looked further along the line.
  timeline(ctx) { const s = ctx.state; return [...midnights(ctx.now), ...(ctx.loadError ? [{ at: s.at + LATE + 1000, state: {} }] : []), ...(s.pagedAt ? [{ at: s.pagedAt + 300000, state: { page: {}, pagedAt: 0 } }] : [])].filter(e => e.at > ctx.now).sort((a, b) => a.at - b.at); },
  relevantNow(ctx) { const today = dayOf(ctx.now, ctx.timeZone); return (ctx.state.marks ?? []).includes(today); },
  actions: {
    async refresh(ctx) { Object.assign(ctx.state, await widget.load(ctx)); },
    next(ctx) { move(ctx, 1); },
    prev(ctx) { move(ctx, -1); },
    today(ctx) { const s = ctx.state; s.dir = (s.page?.[ctx.family] ?? 0) > 0 ? -1 : 1; s.page = { ...(s.page ?? {}), [ctx.family]: 0 }; },
  },
  render(ctx) {
    const f = ctx.family, s = ctx.state, small = f === "small", medium = f === "medium", wide = f === "extraWide", xl = f === "extraLarge", today = dayOf(ctx.now, ctx.timeZone);
    const seq = byDay(s.line), marks = s.marks ?? [], W = ctx.width - 32, H = ctx.height - 32;
    // The line: n runs across the box, c stops on each, joined by round bends at alternate ends.
    // In small and medium only the first run has stops: the line bends round their words and runs back along the bottom.
    const tight = small || medium, c = small ? 1 : wide ? 5 : 3, n = tight ? 2 : xl ? 7 : 4, y0 = 22, N = sizeOf(f);
    const pg = pagesOf(seq, f, today), from = pg.from, turn = Math.max(-pg.behind.length, Math.min(pg.ahead.length - 1, s.page?.[f] ?? 0)), start = turn < 0 ? pg.behind[-turn - 1] : pg.ahead[turn], items = seq.slice(start, start + N), many = pg.ahead.length + pg.behind.length > 1;
    const again = () => Button({ action: "refresh" }, Icon("arrow-clockwise", { label: "Yenile", font: 17, color: DIM, width: 32, height: 32, frameAlign: "trailing" }));
    const step = (action, icon, label, off) => Button({ action, hidden: off }, Icon(icon, { label, font: 17, color: DIM, width: 32, height: 32, effect: { value: s.bump?.[action] ?? 0 } }));
    // The date of today opens the sheet. The small target brings the line back to today, the carets go along it both ways.
    // Tasks that wait for a date: a dotted ring, a stop that has no place on the line yet, and how many there are. A tap opens the sheet.
    const waiting = () => Link(SHEET, HStack({ spacing: 5, height: 32, minWidth: 36, frameAlign: "leading" }, Circle({ stroke: GRAY, lineWidth: 1.5, dash: [2, 2.2], width: 11, height: 11, label: "Tarihi bekleyen iş" }), t(s.undated, 13, "semibold", { color: GRAY, fixedSize: true, monospacedDigit: true })));
    const head = more => HStack({ spacing: 0, height: 32, maxWidth: "infinity", padding: { leading: 4 } }, !small && more && s.undated > 0 ? waiting() : null, small ? null : Spacer({ minLength: 0 }),
      more ? step("today", "crosshair-simple", "Bugüne dön", turn === 0) : null, small ? Spacer({ minLength: 0 }) : null, more ? step("prev", "caret-left", "Geriye git", !many) : null, more ? step("next", "caret-right", "İleriye git", !many) : null, small ? null : again());
    if (!s.at || !seq.length) {
      const big = ctx.loadError && ctx.now - s.at > LATE ? "Okunamadı" : !s.at ? "Açılıyor" : "Tarihli iş yok";
      return VStack({ ...root, align: "leading", spacing: 2 }, head(false), Spacer(), VStack({ align: "leading", spacing: 2, padding: { leading: 4, bottom: 4 } }, second("Zaman çizgisi", 15), t(big, small ? 17 : 28, "bold"))); }
    // The line is drawn by hand, so to say: no two runs, bends or gaps are alike. The numbers below are fixed, so it looks the same each time.
    const track = (w, h) => {
      // Few tasks take fewer runs with fewer stops each, and the gaps grow, so that the line fills the box at any count.
      const pat = patOf(f), share = []; if (tight) share.push(items.length); else for (let k = 0, left = items.length; k < pat.length && (left > 0 || k < 2); k++) { share.push(Math.min(pat[k], left)); left -= share[k]; }
      const rows = tight ? n : share.length, rowOf = i => { let k = 0, left = i; while (k < share.length - 1 && left >= share[k]) left -= share[k++]; return [k, left]; };
      // Drawn by hand, so to say: each run sways a little, the bends differ in size and stand at different places, the gaps differ. The numbers are fixed, so it looks the same each time.
      const even = k => k % 2 === 0, RAW = tight ? [64] : [70, 62, 76, 64, 72, 62], TILT = [5, -2, 6, -3, 4, -2, 5, 3], BULGE = tight ? [0.6] : [1.25, 0.72, 1.1, 0.8, 1.3, 0.75], INSET = tight ? [4] : [4, 40, 10, 34, 0, 44, 8].map(v => v * Math.min(1, w / 400)), SWAY1 = [6, -7, 5, -6, 7, -5, 6], SWAY2 = [-5, 6, -7, 5, -6, 7, -5],
        grow = tight ? 1 : Math.max(0.9, Math.min(1.5, (h - y0 - 58 - Array.from({ length: rows }, (_, k) => TILT[k % TILT.length]).reduce((a, b) => a + b, 0)) / Array.from({ length: rows - 1 }, (_, k) => RAW[k % RAW.length]).reduce((a, b) => a + b, 0))), GAP = RAW.map(g => g * grow), SHIFT = [0, 12, 3, 14, 0, 9], JIT = [-0.9, 0.7, 0.3, -0.6, 1, -0.3, 0.6, -1];
      const unit = (ux, uy, len) => { const m = Math.hypot(ux, uy) || 1; return { x: (ux / m) * len, y: (uy / m) * len }; };
      const runs = [], segs = []; let x = 10, y = y0;
      for (let k = 0; k < rows; k++) { const gap = GAP[k % GAP.length], R = gap / 2, bulge = BULGE[k % BULGE.length], last = k === rows - 1, dir = even(k) ? 1 : -1, reach = last ? 8 : R * bulge + INSET[k % INSET.length] + 2;
        const a = { x, y }, b = { x: even(k) ? w - reach : reach, y: y + TILT[k % TILT.length] }, dx = b.x - a.x, nx = b.x - dir * SHIFT[k % SHIFT.length], K = (4 / 3) * R * bulge, arm = Math.min(70, Math.abs(dx) * 0.3), s1 = SWAY1[k % SWAY1.length], s2 = SWAY2[k % SWAY2.length], s3 = SWAY1[(k + 1) % SWAY1.length];
        runs.push({ a, b, lines: tight ? 2 : Math.max(1, Math.min(3, Math.floor(((last ? h - b.y - 6 : gap) - 33) / 13.2))), lo: !last && !even(k) ? Math.max(b.x, nx) + 4 : 4, hi: !last && even(k) ? Math.min(b.x, nx) - 4 : w - 4 }); segs.push([a, { x: a.x + dir * arm, y: a.y + s1 }, { x: b.x - dir * arm, y: b.y + s2 }, b]);
        // A bend leaves along the run that ends and arrives along the run that starts, so the line has no kink.
        if (!last) { const next = { x: nx, y: b.y + gap }, out = unit(dir * arm, -s2, K), back = unit(dir * 70, -s3, K); segs.push([b, { x: b.x + out.x, y: b.y + out.y }, { x: next.x + back.x, y: next.y + back.y }, next]); x = next.x; y = next.y; } }
      // Points along each part, with their distance from the start: to place the stops, the mark of today and the cut between behind and ahead.
      let far = 0, prev = segs[0][0]; const M = 24, B = (g, u, key) => { const v = 1 - u; return v * v * v * g[0][key] + 3 * v * v * u * g[1][key] + 3 * v * u * u * g[2][key] + u * u * u * g[3][key]; };
      const table = segs.map(g => Array.from({ length: M + 1 }, (_, i) => { const q = { x: B(g, i / M, "x"), y: B(g, i / M, "y") }; far += Math.hypot(q.x - prev.x, q.y - prev.y); prev = q; return { ...q, d: far }; })), total = far, flat = table.flat();
      const mix = (p, q, u) => ({ x: p.x + (q.x - p.x) * u, y: p.y + (q.y - p.y) * u, d: p.d + (q.d - p.d) * u });
      const at = d => { const i = Math.max(1, flat.findIndex(q => q.d >= d)), p = flat[i - 1], q = flat[i < 0 ? flat.length - 1 : i]; return q.d === p.d ? q : mix(p, q, Math.max(0, Math.min(1, (d - p.d) / (q.d - p.d)))); };
      const stopOn = (k, share) => { const run = table[2 * k], goal = runs[k].a.x + (runs[k].b.x - runs[k].a.x) * share, i = Math.max(1, run.findIndex(q => (even(k) ? q.x >= goal : q.x <= goal))); return mix(run[i - 1], run[i], (goal - run[i - 1].x) / (run[i].x - run[i - 1].x || 1)); };
      const stops = items.map((item, i) => { const [k, j] = rowOf(i), per = share[k]; return { ...stopOn(k, Math.max(0.1, Math.min(0.9, (j + 0.5) / per + (JIT[i % JIT.length] * 0.14) / per))), k, item }; });
      const X = v => v / w, Y = v => v / h, d = [["M", X(segs[0][0].x), Y(segs[0][0].y)], ...segs.map(g => ["C", X(g[1].x), Y(g[1].y), X(g[2].x), Y(g[2].y), X(g[3].x), Y(g[3].y)])];
      // Where today lies on the line: on its own stops, or as a red dot between the last stop behind and the first one ahead.
      const due = seq.some(q => q.due === today), g = from - start, len = stops.length, step = 22;
      let hk = 0, mark = !len ? 0 : due ? (g < 0 ? -1 : g >= len ? total + 1 : stops[g].d) : g < 0 ? -1 : g === 0 ? Math.max(0, stops[0].d - step) : g < len ? (stops[g - 1].d + stops[g].d) / 2 : g === len ? Math.min(total, stops[len - 1].d + step) : total + 1;
      // Between two tasks the red dot keeps to a straight run, never a bend: there its date has clear room over it.
      if (!due && mark >= 0 && mark <= total) { const si = Math.max(0, table.findIndex(seg => seg[M].d >= mark)); hk = si >> 1;
        if (si % 2) { const A = table[si - 1][M].d - 20, B = table[si + 1][0].d + 36, prev = g > 0 ? stops[g - 1].d : -1, next = g < len ? stops[g].d : Infinity, back = A > prev + 6 || !(B < next - 6); mark = back ? A : B; hk = back ? (si - 1) >> 1 : (si + 1) >> 1; } }
      const cut = Math.max(0, Math.min(1, mark / total)), here = !due && mark >= 0 && mark <= total ? at(mark) : null;
      // The date of today stands over the red dot. The run above it gives up 1 line of its names, so that the two never meet.
      const spot = here ?? (due && g >= 0 && g < len ? stops[g] : null), rk = here ? hk : spot ? spot.k : 0, over = spot ? runs.filter(run => Math.max(run.a.y, run.b.y) < spot.y - 12).pop() : null;
      if (over) over.lines = Math.max(1, over.lines - 1);
      const dated = spot ? t(sayDay(today), 11, "semibold", { color: RED, width: 64, height: 14, textAlign: "center", lineLimit: 1, offset: { x: Math.max(runs[rk].lo, Math.min(spot.x - 32, runs[rk].hi - 64)), y: spot.y - 22 } }) : null;
      const lineOf = (from, to, color) => (to - from < 0.004 ? null : Path({ d, width: w, height: h, trim: [from, to], stroke: color, lineWidth: 2, lineCap: "round" }));
      const end = runs[rows - 1].b, right = even(rows - 1), tip = Path({ d: right ? [["M", 0, 0], ["L", 1, 0.5], ["L", 0, 1]] : [["M", 1, 0], ["L", 0, 0.5], ["L", 1, 1]], width: 5, height: 10, stroke: cut >= 1 ? BEHIND : TRACK, lineWidth: 2, lineCap: "round", offset: { x: right ? end.x - 5 : end.x, y: end.y - 5 } });
      const art = q => ART[q.item.art].map(([fill, d]) => Path({ d, width: 16, height: 16, fill, offset: { x: q.x - 8, y: q.y - 8 } }));
      const dot = (q, size, color) => Circle({ fill: color, width: size, height: size, offset: { x: q.x - size / 2, y: q.y - size / 2 }, ...P });
      const words = q => { const same = stops.filter(o => o.k === q.k && o !== q), lo = Math.max(runs[q.k].lo, ...same.filter(o => o.x < q.x).map(o => (o.x + q.x) / 2)), hi = Math.min(runs[q.k].hi, ...same.filter(o => o.x > q.x).map(o => (o.x + q.x) / 2));
        const wide1 = Math.min(hi - lo - 6, Math.max(76, Math.min(2 * (Math.min(q.x - lo, hi - q.x) - 3), 132))), x0 = Math.max(lo + 3, Math.min(q.x - wide1 / 2, hi - 3 - wide1)), was = q.item.due < today, is = q.item.due === today;
        const lines = runs[q.k].lines, names = q.item.names, more = names.length - lines, shown = more > 0 ? [...names.slice(0, lines - 1).map(x => "• " + x), (lines > 1 ? "+" + (more + 1) + " iş daha" : "• " + names[0] + " +" + (names.length - 1))] : names.map(x => "• " + x);
        return VStack({ spacing: 4, width: wide1, height: 18 + lines * 13.2, frameAlign: "top", offset: { x: x0, y: q.y + 8 } }, t(is ? "Bugün" : sayDay(q.item.due), 11, "regular", { color: is ? RED : was ? DIM : GRAY, ...P }),
          names.length < 2 ? t(names[0], 11, "semibold", { ...P, color: was ? GRAY : INK, lineLimit: lines, minScale: lines < 2 ? 0.6 : 0.75, lineGap: 0, textAlign: "center", width: wide1 })
            : VStack({ spacing: 0, width: wide1 }, ...shown.map(x => t(x, 11, "semibold", { ...P, color: was ? GRAY : INK, lineLimit: 1, minScale: 0.5, width: wide1, textAlign: "center" })))); };
      return ZStack({ align: "topLeading", width: w, height: h, frameAlign: "topLeading", label: "İşlerin zaman çizgisi" }, lineOf(cut, 1, TRACK), lineOf(0, cut, BEHIND), tip,
        ...stops.flatMap(q => (q.item.art ? art(q) : [dot(q, q.item.due === today ? 8 : 6, q.item.due < today ? PEACH : q.item.due === today ? RED : SKY)])), ...stops.map(words), here ? dot(here, 8, RED) : null, dated); };
    // A tap anywhere on the line opens the sheet.
    return VStack({ ...root, spacing: 0, align: "leading" }, head(true),
      Link(SHEET, track(W, H - 32)));
  },
  extraWide: ctx => widget.render(ctx),
  lockScreen: {
    circular: ctx => { const today = dayOf(ctx.now, ctx.timeZone), x = (ctx.state.line ?? []).find(y => y.due >= today);
      return VStack({ spacing: 0 }, Icon("flag", { font: 17, label: "Sıradaki işe kalan gün" }), Text(x ? String(x.due - today) : "–", { font: 20, weight: "bold", lineLimit: 1, minScale: 0.6, ...P })); },
    rectangular: ctx => { const today = dayOf(ctx.now, ctx.timeZone), x = (ctx.state.line ?? []).find(y => y.due >= today);
      return VStack({ align: "leading", spacing: 0, ...LEFT }, Text("Sıradaki iş", { font: 15, weight: "semibold", lineLimit: 1 }),
        x ? Text(x.name, { font: 15, lineLimit: 1, ...P }) : Text(ctx.state.at ? "Önün boş" : "Açılıyor", { font: 15, lineLimit: 1 }), x ? Text(x.due === today ? "Bugün" : sayDay(x.due) + ", " + (x.due - today) + " gün kaldı", { font: 15, lineLimit: 1, ...P }) : null); },
    inline: ctx => { const today = dayOf(ctx.now, ctx.timeZone), x = (ctx.state.line ?? []).find(y => y.due >= today);
      return Text(!x ? "Önünde iş yok" : x.due === today ? "Bugün işin var" : "Sıradaki iş " + (x.due - today) + " gün sonra"); },
  },
};
~~~~
