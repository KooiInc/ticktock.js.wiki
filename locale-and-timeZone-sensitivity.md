### locale and timeZone sensitivity
A 'ticktock date' can be instantiated with locale and time zone information. That information will be embedded within 
the instance (retrievable by the instance property `localeInfo`) and used for (among other things) display or formatting the date (e.g. 
`[instance].local` or `[instance].localeString`). For example, when a ticktock date is instantiated with locale `pl-PL`,
one can retrieve the user (local) week day name using `[instance].names.dayNames.long`, but *also* for the polish week 
day names using `[instance].zoneNames.dayNames.long`, the latter resulting in an array (starting with *sunday*) with values
 *'niedziela', 'poniedziałek', 'wtorek', 'środa', 'czwartek', 'piątek', 'sobota'*. When an instance
 was instantiated with locale: 'zh' and timeZone "Asia/Chongqing", [instance].local will display the date and time *in
 that time zone* vis a vis the user timeZone (so `$D("2000/01/01", {locale: "zh", timeZone: "Asia/Chongqing"}).local`, 
will display (within the developer timeZone "Europe/Amsterdam"): `"2000/1/1 07:00:00"`).

In summary, a TickTock instance is basically just a JS `Date` as one knows it. 
<br>Retrieving its values (with getters like `.dateTime`, `dayName` or `monthName`) will return values for the computer/browser/environment 
locale and timeZone. 
<br>A TickTock instance can however *also* deliver such values for its embedded locale an timeZone using specific 
getters like `.zoneDateTime`, `zoneDayname` or `zoneMonthname`.

#### Example (locale and timeZone sensitivity)

```javascript
import $D from "[location of library]";
const inChongqinInPolish = $D(`2025/01/22 22:00`, {locale: "pl", timeZone: `Asia/Chongqing`});
// note: developer (browser) locale = "en-US" and - timeZone = "Europe/Amsterdam"
console.log(inChongqinInPolish.dayName);
// ↳ result Wednesday
console.log(inChongqinInPolish.monthName);
// ↳ result January
console.log(nowInChongqinInPolish.zoneDayname);
// ↳ result czwartek
console.log(inChongqinInPolish.zoneMonthname);
// ↳ result styczeń 
console.log(inChongqinInPolish.dateTime);
/* ↳ result {
  values4Timezone: 'Europe/Amsterdam',
  year: 2025,
  month: 0,
  date: 22, <= NOTE
  hours: 22,
  minutes: 0,
  month: 0,
  seconds: 0,
  milliseconds: 0 }
 */
console.log(inChongqinInPolish.zoneDateTime);
/* ↳ result {
  values4Timezone: 'Asia/Shanghai',
  year: 2025,
  month: 0,
  date: 23, <= NOTE
  hours: 5,
  minutes: 0,
  month: 0,
  seconds: 0,
  milliseconds: 0 }
 */
```