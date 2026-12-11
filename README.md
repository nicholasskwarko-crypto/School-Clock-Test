<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>School Clock</title>
<style>
  :root { --fg: #ffffff; --bg: #12324a; }
  html, body { margin: 0; padding: 0; height: 100%; }
  body {
    background: var(--bg);
    color: var(--fg);
    font-family: Arial, Helvetica, sans-serif;
    overflow: hidden;
  }
  #sc-wrap {
    box-sizing: border-box;
    height: 100%;
    padding: 2vh 3vw;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    overflow-wrap: anywhere;
  }
  #sc-date   { font-size: min(4.2vw, 5.5vh); }
  #sc-now    { font-size: min(9vw, 11vh); font-weight: bold; font-variant-numeric: tabular-nums; margin: 0.5vh 0; }
  #sc-range  { font-size: min(4vw, 5vh); min-height: 1.2em; }
  #sc-name   { font-size: min(6vw, 8vh); font-weight: bold; margin: 1.5vh 0 0; }
  #sc-count  { font-size: min(14vw, 17vh); font-weight: bold; font-family: "Courier New", Courier, monospace; font-variant-numeric: tabular-nums; line-height: 1.1; }
  #sc-next   { font-size: min(4vw, 5vh); }

  #sc-gear {
    position: fixed; right: 6px; bottom: 6px;
    background: none; border: 1px solid currentColor; color: var(--fg);
    border-radius: 4px; padding: 3px 8px; font: 12px Arial, Helvetica, sans-serif;
    opacity: 0.55; cursor: pointer;
  }
  #sc-gear:hover, #sc-gear:focus { opacity: 1; }
  #sc-colors {
    display: none; position: fixed; right: 6px; bottom: 34px;
    padding: 8px 10px; border: 1px solid currentColor; border-radius: 4px;
    background: var(--bg); color: var(--fg); font: 13px Arial, Helvetica, sans-serif;
  }
  #sc-colors.open { display: block; }
  #sc-colors label { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin: 4px 0; }
  #sc-colors input[type=color] { width: 40px; height: 24px; padding: 0; border: 1px solid currentColor; background: none; }
</style>
</head>
<body>

<div id="sc-wrap">
  <div id="sc-date"></div>
  <div id="sc-now"></div>
  <div id="sc-range"></div>
  <div id="sc-name"></div>
  <div id="sc-count"></div>
  <div id="sc-next"></div>
</div>

<div id="sc-colors">
  <label>Text color <input type="color" id="sc-fg-pick" value="#ffffff"></label>
  <label>Background color <input type="color" id="sc-bg-pick" value="#12324a"></label>
</div>
<button id="sc-gear" type="button" aria-label="Change colors">Colors</button>

<script>
(function () {
  // ---------- EDIT THIS SECTION ----------
  // Times are 24-hour "HH:MM", read against the viewer's device clock.
  // "default" applies to any weekday without its own entry.
  // To override a day, add its number: 1 = Mon, 2 = Tue, 3 = Wed, 4 = Thu, 5 = Fri.
  // Days with no schedule (Sat/Sun) are skipped automatically.
  // Last line is the end-of-day marker (start and end are the same time).
  var SCHEDULE = {
    default: [
      { name: "Homeroom",   start: "07:20", end: "07:48" },
      { name: "Period 1/5", start: "07:50", end: "09:12" },
      { name: "Period 2/6", start: "09:16", end: "10:38" },
      { name: "Lunch A",    start: "10:38", end: "11:20" },
      { name: "Lunch B",    start: "11:20", end: "11:52" },
      { name: "Period 3/7", start: "11:56", end: "13:18" },
      { name: "Period 4/8", start: "13:22", end: "14:44" },
      { name: "End of Day", start: "14:45", end: "14:45" }
    ]
    // Example override:
    // , 3: [ { name: "Period 1", start: "09:00", end: "09:40" }, { name: "End of Day", start: "09:40", end: "09:40" } ]
  };
  var WEEKDAYS = [1, 2, 3, 4, 5];
  var DEFAULT_TEXT_COLOR = "#ffffff";
  var DEFAULT_BG_COLOR = "#12324a";
  // ---------- END EDIT SECTION ----------

  var $ = function (id) { return document.getElementById(id); };
  var el = { date: $("sc-date"), now: $("sc-now"), range: $("sc-range"), name: $("sc-name"), count: $("sc-count"), next: $("sc-next") };

  function classesFor(d) {
    if (SCHEDULE[d]) return SCHEDULE[d];
    if (WEEKDAYS.indexOf(d) !== -1) return SCHEDULE["default"];
    return [];
  }
  function at(base, hhmm, off) {
    var p = hhmm.split(":");
    return new Date(base.getFullYear(), base.getMonth(), base.getDate() + off, parseInt(p[0], 10), parseInt(p[1], 10), 0, 0);
  }
  function pad(n) { return (n < 10 ? "0" : "") + n; }
  function fmtDuration(ms) {
    var s = Math.max(0, Math.floor(ms / 1000));
    var d = Math.floor(s / 86400); s -= d * 86400;
    var h = Math.floor(s / 3600); s -= h * 3600;
    var m = Math.floor(s / 60); s -= m * 60;
    if (d > 0) return d + "d " + pad(h) + ":" + pad(m) + ":" + pad(s);
    if (h > 0) return h + ":" + pad(m) + ":" + pad(s);
    return pad(m) + ":" + pad(s);
  }
  function fmtClock(date, withSeconds) {
    var h = date.getHours(), ap = h >= 12 ? "PM" : "AM";
    h = h % 12; if (h === 0) h = 12;
    return h + ":" + pad(date.getMinutes()) + (withSeconds ? ":" + pad(date.getSeconds()) : "") + " " + ap;
  }
  var DAYS = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];

  function tick() {
    var now = new Date();
    el.date.textContent = now.toLocaleDateString("en-US", { weekday: "long", year: "numeric", month: "long", day: "numeric" });
    el.now.textContent = fmtClock(now, true);

    var today = classesFor(now.getDay()), i;
    var current = null, lastEnd = null, prevEnd = null;
    for (i = 0; i < today.length; i++) {
      var s = at(now, today[i].start, 0), e = at(now, today[i].end, 0);
      if (!lastEnd || e > lastEnd) lastEnd = e;
      if (e <= now && (!prevEnd || e > prevEnd)) prevEnd = e;
      if (e > s && now >= s && now < e) current = { c: today[i], start: s, end: e };
    }

    var next = null, off, list, st;
    for (off = 0; off <= 7 && !next; off++) {
      list = classesFor((now.getDay() + off) % 7);
      for (i = 0; i < list.length; i++) {
        st = at(now, list[i].start, off);
        if (st > now) { next = { c: list[i], start: st, off: off }; break; }
      }
    }

    var target = null, follow = "";
    if (next) {
      follow = next.c.name + (next.off > 0 ? " (" + DAYS[next.start.getDay()] + ")" : "");
    }

    if (current) {
      el.name.textContent = current.c.name;
      el.range.textContent = fmtClock(current.start) + " \u2013 " + fmtClock(current.end);
      target = current.end;
      if (next && next.off === 0) {
        follow = next.start > current.end ? "Class Change" : next.c.name;
      } else if (!next || next.off > 0) {
        follow = "End of School";
      }
    } else if (today.length && now < at(now, today[0].start, 0)) {
      el.name.textContent = "Before School";
      el.range.textContent = "";
      target = next ? next.start : null;
    } else if (today.length && lastEnd && now < lastEnd) {
      el.name.textContent = "Class Change";
      el.range.textContent = next ? fmtClock(prevEnd || now) + " \u2013 " + fmtClock(next.start) : "";
      target = next ? next.start : null;
    } else if (today.length) {
      el.name.textContent = "School Is Over";
      el.range.textContent = "";
      target = next ? next.start : null;
    } else {
      el.name.textContent = "No School Today";
      el.range.textContent = "";
      target = next ? next.start : null;
    }

    if (target) {
      el.count.textContent = fmtDuration(target - now);
      el.next.textContent = "Countdown to " + follow;
    } else {
      el.count.textContent = "";
      el.next.textContent = "";
    }
  }

  // Colors
  var root = document.documentElement;
  var fgPick = $("sc-fg-pick"), bgPick = $("sc-bg-pick");
  function applyColors(fg, bg) {
    root.style.setProperty("--fg", fg);
    root.style.setProperty("--bg", bg);
    fgPick.value = fg; bgPick.value = bg;
  }
  var fg = DEFAULT_TEXT_COLOR, bg = DEFAULT_BG_COLOR;
  try {
    fg = localStorage.getItem("sc-fg") || fg;
    bg = localStorage.getItem("sc-bg") || bg;
  } catch (e) {}
  applyColors(fg, bg);
  function saveColors() {
    applyColors(fgPick.value, bgPick.value);
    try { localStorage.setItem("sc-fg", fgPick.value); localStorage.setItem("sc-bg", bgPick.value); } catch (e) {}
  }
  fgPick.addEventListener("input", saveColors);
  bgPick.addEventListener("input", saveColors);
  $("sc-gear").addEventListener("click", function () { $("sc-colors").classList.toggle("open"); });

  tick();
  setInterval(tick, 500);
})();
</script>
</body>
</html>
