The TickTock 'constructor' is a simple *function* (see [[Importing and using the module]]). It's called without the `new` keyword.

**Note**: a TickTock instance is actually a [`Proxy`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
for a [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) instance.
<br>When one creates a TickTock instance, it can be used like a regular JS `Date` (e.g. `[TickTock instance].setDate(...)`). 
In other words: beside a number of custom methods/setters/getters a TickTock instance encapsulates, all native methods for a `Date` 
can be used.

## Constructor static methods and getters

The constructor encapsulates a small number of *static getters/methods*, described hereafter.

☑️ `daysInMonth(month:number, leapYear:boolean)` <ins>method</ins>
<br>retrieves the number of days in `month`, a number from 1 (january) to 12 (december). `leapYear` 
Is false by default, use true to return the days for february (month 2) in a leap year. 
<br><ins>returns</ins> `number (28 - 31)`

☑️ `DSTActive({date:date|TickTock instance|undefined, timeZone:string|undefined})` <ins>method</ins>
<br>determines if Daylight Saving Time (DST) for `date` (or when undefined, now) within `timeZone` (or environment time zone)
is active. Also returns false when DST is not used in the given time zone.
<br><ins>returns</ins> `boolean`

☑️ `dtFromString(dateString:string, format:string)` <ins>method</ins>
<br>tries to create a TickTock instance from [dateString], using the formatting from [format].
<br>format is a string with 3 characters for year, month and date (e.g. "ymd", "mdy" etc. Default "ymd")
<br>invalid input results in a TickTock instance for now (and a warning in the console).
<br><ins>returns</ins> new TickTock instance

☑️ `format({date:Date, template:string[, timeZone:string, locale:string]}})` <ins>method</ins>
<br>Formats a `date` to a string using a `template`, optionally for `locale` and `timeZone` 
(see the [dateformat](https://github.com/KooiInc/dateformat) library). Default values are:
<br>- `date`: current date,
<br>- `template`: "yyyy/mm/dd hh:mmi:ss dp"
<br>- `timeZone`: browser/local time zone
<br>- `locale`: browser/locale locale
<br><ins>returns</ins> `string`

☑️ `from(...numbers:number[])` <ins>method</ins>
<br>tries creating an instance from `...numbers`. E.g. `$D.from(2000, 0, 4, 22)`. When the resulting
Date is invalid, will return `[TickTock constructor].now`
<br><ins>returns</ins>  new TickTock instance

☑️ `fromUxTS(epochTimestamp:number|undefined[,{ locale:string|undefined, timeZone:string|undefined }])` <ins>method</ins>
<br>tries creating an instance from `epochTimestamp` with `localeInformation` if provided. 
E.g. `$D.fromUxTS(946681200, {tz: "Asia/Chongqin"})` (2000/01/01 in the Chongqin timeZone). 
When the `epochTimestamp` can not be converted to `number` or is not provided, the resulting 
instance Date value will be `[TickTock constructor].now`
<br><ins>returns</ins>  new TickTock instance

☑️ `hasDST({date:date|TickTock instance|undefined, timeZone:string|undefined})` <ins>method</ins>
<br>retrieves if `date` (or when undefined, now) within `timeZone` (or environment time zone) uses Daylight Saving Time.
<br><ins>returns</ins> `boolean`

☑️ `keys` <ins>getter</ins>
<br>retrieves a sorted list of all (enumerable) keys (getter/method names) of a TickTock instance, sorted alphabetically.
<br>**Note**: custom methods created with the enumerable flag set to true will also be listed.
<br><ins>returns</ins> `string[]`

☑️ `localeInformation` <ins>getter</ins>
<br>retrieves the users' default locale/timeZone information
<br><ins>returns</ins> `Object<string, string> {locale, timeZone, calendar, numberingSystem, year, month, day}`

☑️ `localMonthNames(locale:string)` <ins>method</ins>
<br>retrieves the month names (long and short) for the given `locale` (e.g. `"fr-FR"`, `"zh"`)
<br><ins>returns</ins> `Object<string, Array<string>> {long, short}`

☑️ `localWeekdayNames(locale:string)` <ins>method</ins>
<br>retrieves the weekday names (long and short) for the given `locale` (e.g. `"fr-FR"`, `"zh"`)
<br><ins>returns</ins> `Object<string, Array<string>> {long, short}`

☑️ `monthCalendar({year:number, monthNr:number, locale:string})` <ins>method</ins>
<br>creates an Array containing TickTock instances for all Dates in `month` for `year`.
If a valid `locale` is given (e.g. `nl-BE`, `pl`) calendar Date instances encapsulate that locale, 
otherwise the default (user) locale.
<br>**Note**: `month` is zero based, so january = 0, december = 11.
<br><ins>returns</ins> `Array<string>`

☑️ `now` <ins>getter</ins>
<br>converts the current Date to a TickTock instance, within the user locale/timeZone.
<br><ins>returns</ins> new TickTock instance

☑️ `timeAcrossZones({timeZoneDate:Date|string, timeZoneID:string, userTimeZoneID:string})` <ins>method</ins>
<br>calculates what date and time it is for `timeZoneDate` in `timeZoneId` in the `userTimeZoneID` time zone. When
`userTimeZoneID` is not provided, the local computer time zone is used.
<br>In other words: this function answers the question "*what is the Date (and time) in `userTimeZoneID` for a
specific Date and time in `timeZoneID`*"?
<br>**Note**: `timeZoneDate` can *NOT* be a TickTock instance.
<br><ins>returns</ins> `Object<string, string|Object<string, string>>`

*Examples* `timeAcrossZones`
```javascript
// Note: developer timeZone is Europe/Amsterdam

import $D from "[location of the library]";
$D.timeAcrossZones( {
  timeZoneDate: new Date("2025/01/15 15:00:00"),
  timeZoneID: "Pacific/Auckland" } );
/* ↳ result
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
<a name="validateLocaleInformation"></a>

☑️ `validateLocaleInformation({locale:string, timeZone:string, logError:Boolean})` <ins>method</ins>
<br>validates `locale` and/or `timeZone`. When (one of) `locale`/`timeZone` is not valid, its values
for the user (your) computer are returned, otherwise an Object for the given values.
<br>One can input a correct `locale`, a `timeZone` value or both. If one of those 
does not match a console message will display the problem and the value will be replaced 
by the environment value.
<br><ins>returns</ins> `Object<string, string>`

*Examples* `validateLocaleInformation`
```javascript
import $D from "[location of the library]";

$D.validateLocaleInformation({locale:`fr-FR`})
 // ↳ {locale: 'fr-FR', timeZone: [user time zone id], ...}

$D.validateLocaleInformation({timeZone: `Pacific/Auckland`}) 
// ↳ {locale: '[user locale]', timeZone: 'Pacific/Auckland', ...}

$D.validateLocaleInformation({locale:`en_invalid` /*invalid!*/, timeZone: `Pacific/Auckland`}) 
// ↳ {locale: '[environment locale]', timeZone: "Pacific/Auckland", ...}
```

☑️ `weeksInYear(year:number)` <ins>method</ins>
<br> Determine number of weeks in `year`
<br><ins>returns</ins> `number`

☑️ `yearCalendar({year:number, locale:string})` <ins>method</ins>
<br>creates an Object containing for every month of the `year` an array of TickTock instances for all Dates in that month.
If `locale` is given (e.g. `de-DE`, `fr`) and valid the calendar Date instances encapsulates that locale, 
otherwise the default (user) locale.
<br><ins>returns</ins> `Object<string, number|Object<string, Array<TickTock instance>>>`

☑️ `values({date:Date, timeZone:string})` <ins>method</ins>
<br>Determines the values of `date` within `timeZone`. If `date` is not given, the current date is used,
if `timeZone` is absent, the browser/local timeZone is used.
<br><ins>returns</ins> `Array<number>` [yyyy, m, d, h, m, s, ms]

<a id="customExtensions"></a>

## $\textcolor{red}{{Add}~{custom} ~{methods} ~{and}{/}{or} ~{getters}}$

Using the static `addCustom` method one can add one's own methods and/or getters to be used in instances.

☑️ `addCustom({ name, method, enumerable, isGetter })` <ins>method</ins>
<br>the `addCustom` method enables creating custom methods and/or getters for instances.
<br><ins>returns</ins> nothing

The `addCustom` parameters are:
- `name:string`: the method/getter name
- `method:Function(instance, ...arguments)`: the method to use. `instance` should always be given
- `enumerable:Boolean`: default value false. The custom getter/method can be made *enumerable*.  
   &nbsp;&nbsp;In that case its name will show up in the `keys` list
- `isGetter`: false by default. When true, will function as getter.

*Examples* `addCustom`
```javascript
import $D from "[location of the library]";
// getter
$D.addCustom({name: "addCentury", method: instance => instance.add("100 years"), isGetter: true});
$D("1970/01/01 12:00").addCentury.ISO;
  // ↳ '2070-01-01T11:00:00.000Z'

// method
const qToCustomstring = (instance, showDate = true) => 
  ` Results for the ${instance.quarter.toLowerCase()} quarter ${
      (showDate ? `(${instance.local})` : "")}`;
$D.addCustom( {
  name: "quarterString",
  method: qToCustomString, } );
$D("2022/04/01 12:00", {locale: "en-CA"}).quarterString();
  // ↳ 'Results for the second quarter (2022-04-01, 12:00:00 p.m.)'
$D("2022/08/01 12:00").quarterString(false);
  // ↳ 'Results for the third quarter'
```
