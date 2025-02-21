The library exports the TickTock constructor (see [[The TickTock 'constructor'|The TickTock 'constructor' and its static extensions]]) by default, ready for use (creating TickTock instances). 

## Example

```javascript
import $D from "[location of library]";
const now = $D(`2025/01/22 22:00`, {timeZone: `Etc/UTC`});
console.log(now.clone.relocate({timeZone: `Pacific/Auckland`}).differenceTo(now));
/* ↳ result
{
  timeZoneStart: "Pacific/Auckland",
  timeZoneEnd: "UTC",
  fromUTC: "2025-01-23T09:00:00.000Z",
  toUTC: "2025-01-22T20:00:00.000Z",
  sign: "+",
  years: 0,
  months: 0,
  days: 0,
  hours: 13,
  minutes: 0,
  seconds: 0,
  milliseconds: 0,
  diffInDay": 0,
  full: "0 years, 0 months, 0 days, 13 hours, 0 minutes and 0 seconds",
  timeZonesOffsetDifference: "Pacific/Auckland is 13 hours ahead of UTC"
  clean: "13 hours",
  jsPeriod: "+PT13H",
  ISOPeriod: "PT13H"
}
Note: for js-/ISOPeriod see  
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal/Duration
*/
```
**Note**: the library is also available as npm-module @ [https://www.npmjs.com/package/ticktock-es](https://www.npmjs.com/package/ticktock-es).