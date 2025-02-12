The TickTock 'constructor' is a function (see importing and using). It's called without the `new` keyword. 

The constructor encapsulates a small number of *static methods*.

☑️ `daysInMonth(month:Number)` <ins>method</ins>
<br>retrieves the number of days in `month`, a number from 1 (january) to 12 (december).
<br><ins>returns</ins> `Number (28 - 31)`

☑️ `from(...numbers:Number[])` <ins>method</ins>
<br>tries creating an instance from `...numbers`. E.g. `$D.from(2000, 0, 4, 22)`. When the resulting
Date is invalid, will return `[TickTock constructor].now`
<br><ins>returns</ins>  new TickTock instance

☑️ `keys` <ins>getter</ins>
<br>retrieves a sorted list of all keys (getter/method names) of a TickTock instance, sorted alphabetically.
<br><ins>returns</ins> `String[]`

☑️ `localeInformation` <ins>getter</ins>
<br>retrieves the users' default locale/timeZone information
<br><ins>returns</ins> `Object<String, String> {locale, timeZone, calendar, numberingSystem, year, month, day}`

☑️ `localMonthNames(locale:String)` <ins>method</ins>
<br>retrieves the month names (long and short) for the given `locale` (e.g. `"fr-FR"`, `"zh"`)
<br><ins>returns</ins> `Object<String, Array<String>> {long, short}`

☑️ `localWeekdayNames(locale:String)` <ins>method</ins>
<br>retrieves the weekday names (long and short) for the given `locale` (e.g. `"fr-FR"`, `"zh"`)
<br><ins>returns</ins> `Object<String, Array<String>> {long, short}`

☑️ `now` <ins>getter</ins>
<br>converts the current Date to a TickTock instance, within the user locale/timeZone.
<br><ins>returns</ins> new TickTock instance

☑️ `monthCalendar({year:Number, monthNr:Number, locale:String})` <ins>method</ins>
<br>creates an Array containing TickTock instances for all Dates in `month` for `year`.
If a valid `locale` is given (e.g. `nl-BE`, `pl`) calendar Date instances encapsulate that locale, 
otherwise the default (user) locale.
<br>**Note**: `month` is zero based, so january = 0, december = 11.
<br><ins>returns</ins> `Array<String>`

☑️ `timeAcrossZones({timeZoneDate:Date|String, timeZoneID:String, userTimeZoneID:String})` <ins>method</ins>
<br>calculates what date and time it is for `timeZoneDate` in `timeZoneId` in the `userTimeZoneID` time zone. When
`userTimeZoneID` is not provided, the local computer time zone is used.
<br>In other words: this function answers the question "*what is the Date (and time) in `userTimeZoneID` for a
specific Date and time in `timeZoneID`*"?
<br>**Note**: `timeZoneDate` can *NOT* be a TickTock instance.
<br><ins>returns</ins> `Object<String, String|Object<String, String>>`

*Examples* `timeAcrossZones`
```javascript
import $D from "[location of the library]";
$D.timeAcrossZones( {
  timeZoneDate: new Date("2025/01/15 15:00:00"),
  timeZoneID: "Pacific/Auckland" } );
/* ↳ result (developer timeZone is Europe/Amsterdam) 
{
  remoteTimezone: "Pacific/Auckland",
  userTimezone: "Europe/Amsterdam",
  timeDifference: "-12 hours: Europe/Amsterdam is 12 hours behind Pacific/Auckland",
  result: {
    Pacific_Auckland: "2025/01/15 15:00:00",
    Europe_Amsterdam: "2025/01/15 03:00:00"
}
*/

$D.timeAcrossZones( {
  timeZoneDate: "2025/01/15 15:00:00",
  timeZoneID: "Pacific/Auckland",
  userTimeZoneID: "America/Los_Angeles" } )
/* ↳ result
{
  remoteTimezone: "Pacific/Auckland",
  userTimezone: "America/Los_Angeles",
  timeDifference: "-21 hours: America/Los_Angeles is 21 hours behind Pacific/Auckland",
  result: {
    Pacific_Auckland: "2025/01/15 15:00:00",
    America_Los_Angeles: "2025/01/14 18:00:00"
  }
}
*/
```

☑️ `yearCalendar({year:Number, locale:String})` <ins>method</ins>
<br>creates an Object containing for every month of the `year` an array of TickTock instances for all Dates in that month.
If `locale` is given (e.g. `de-DE`, `fr`) and valid the calendar Date instances encapsulates that locale, 
otherwise the default (user) locale.
<br><ins>returns</ins> `Object<String, Number|Object<String, Array<TickTock instance>>>`

☑️ `validateLocaleInformation({locale:String, timeZone:String, logError:Boolean})` <ins>method</ins>
<br>validates `locale` and/or `timeZone`. When (one of) `locale`/`timeZone` is not valid, its values
for the user (your) computer are returned, otherwise an Object for the given values.
<br>In other words, when `locale` *and* `timeZone` are defined, the *combination* is validated. 
<br>One can however input *either* a correct `locale` *or* a `timeZone` value.
<br><ins>returns</ins> `Object<String, String>`

*Examples* `validateLocaleInformation`
```javascript
import $D from "[location of the library]";

$D.validateLocaleInformation({locale:`fr-FR`})
 // ↳ {locale: 'fr-FR', timeZone: [user time zone id], ...}

$D.validateLocaleInformation({timeZone: `Pacific/Auland`}) 
// ↳ {locale: '[user locale]', timeZone: 'Pacific/Auland', ...}

$D.validateLocaleInformation({locale:`english` /*invalid!*/, timeZone: `Pacific/Auland`}) 
// ↳ {locale: '[user locale]', timeZone: [user time zone id], ...}
```
### add custom methods and/or getters
☑️ `addCustom({ name, method, enumerable, isGetter })` <ins>method</ins>
<br>the `addCustom` method enables creating custom methods and/or getters for instances.
<br><ins>returns</ins> nothing

The `addCustom` parameters are:
- `name:String`: the method/getter name
- `method:Function(instance, ...arguments)`: the method to use. `instance` should always be given
- `enumerable:Boolean`: default value false. The custom getter/method can be made *enumerable*.  
   &nbsp;&nbsp;In that case its name will show up in the `keys` list
- `isGetter`: false by default. When true, will function as getter.

*Examples* `addCustom`
```javascript
import $D from "[location of the library]";
// getter
$D.addCustom({name: "addEra", method: instance => instance.add("100 years"), isGetter: true});
$D("1970/01/01 12:00").addEra.ISO;
  // ↳ '2070-01-01T11:00:00.000Z'

// method
const qToCustomString = (instance, showDate = true) => ` Resultaten voor kwartaal ${
  instance.quarterNr} ${(showDate ? `(${instance.local})` : "")}`; 
$D.addCustom( {
  name: "kwartaalStr",
  method: qToCustomString, } );
$D("2022/04/01 12:00", {locale: "nl"}).kwartaalStr();
  // ↳ 'Resultaten voor kwartaal 2 (1-4-2022, 12:00:00)'
$D("2022/04/01 12:00", {locale: "nl"}).kwartaalStr(false);
  // ↳ 'Resultaten voor kwartaal 2'
```
## Example
The `[instance].info` getter may explain what this library is about

```javascript
import $Date from "[location of the library]";

// create an instance, within a different timeZone
const inChina = $Date(new Date(`2025/01/23 22:00:00`), {locale: `zh`, timeZone: 'Asia/Shanghai'});

console.log(inChina.info);
/**
   Result (my time zone is Europe/Amsterdam, so the date wraps because of the time difference)
   --------------------------------------------------------------------------------------------    
   {
     note: "'user' are values for your locale/timeZone, 'remote' idem for the instance",
     locales: {
       user: { locale: 'en-US', timeZone: 'Europe/Amsterdam' },
       remote: { locale: 'zh', timeZone: 'Asia/Shanghai' }
     },
     dateTime: {
       user: {
         values4Timezone: 'Europe/Amsterdam',
         year: 2025,
         month: 0,
         date: 23,
         hours: 22,
         minutes: 0,
         seconds: 0,
         milliseconds: 0,
         monthName: 'January',
         weekdayNr: 4,
         weekdayName: 'Thursday',
         dayPeriodTime: '10:00:00 PM',
         hasDST: true,
         DSTActive: false,
         string: 'Thu Jan 23 2025 22:00:00 GMT+0100 (Central European Standard Time)'
       },
       remote: {
         values4Timezone: 'Asia/Shanghai',
         year: 2025,
         month: 0,
         date: 24,
         hours: 5,
         minutes: 0,
         seconds: 0,
         milliseconds: 0,
         monthName: '一月',
         weekdayNr: 5,
         weekdayName: '星期五',
         dayPeriodTime: '05:00:00 AM',
         hasDST: false,
         DSTActive: false,
         string: 'Fri Jan 24 2025 05:00:00 GMT+0800 (China Standard Time)'
       }
     },
     offset: {
       fromUserTime: 'Asia/Shanghai 7 hours ahead of Europe/Amsterdam',
       fromUTC: 'Asia/Shanghai 8 hours ahead of GMT'
     }
   }
*/
```
