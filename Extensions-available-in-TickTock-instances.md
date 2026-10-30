As may be clear by now, a a TickTock instance is actually a wrapped `Date`. Here is a description of all the setters/getters and methods an instance encapsulates.

## Notes
- in the following (alphabetically sorted expandable) list the TickTock constructor is referred to as `$D`.
- getters for date values return a zero based month (like `[date instance]getMonth()`, january = 0).  
  Setters for `month` are also zero based. So `[instance].month = 0` sets the month to january.
- getters for date values (e.g. `[instance].month`) return the value within the *user* timeZone.
  For each of these getters, a getter preceded with `zone` is available to retrieve the value for the *instance* Timezone, 
  for example `[instance.zoneYear]` or `[instance].zoneTimeValues`.
- setters for date values, add/subtract methods and aggregated add/subtract getters 
  (e.g. `[instance].tomorrow`, `[instance].addDays([nDays])`) change (***mutate***) the instance Date value.
- extension methods/getters returning a TickTock instance can be [*chained*](https://dev.to/sundarbadagala081/javascript-chaining-3h6g), 
e.g. `[instance].nextWeek.firstWeekDay().ISO`.

[A](#A) | [B](#B) | [C](#C) | [D](#D) | [F](#F) | [H](#H)
| [I](#I) | [L](#L) | [M](#M) | [N](#N) | [O](#O) | [P](#P)
| [Q](#Q) | [R](#R) | [S](#S) | [T](#T) | [U](#U) | [V](#V)
| [W](#W) | [Y](#Y) | [Z](#Z)

### A
☑️ `add(whatToAdd:string|string[])` <ins>method</ins>
<br>adds `whatToAdd` to the instance Date value.
<br>**Note**: `whatToAdd` can be a single string (e.g. '1 week, 3 hours, -5 minutes'), or 1 or more strings (e.g. '2 years', '1 month')
<br>example `$D("2000/01/01").add("1 year")`
<br><ins>returns</ins> instance with Date value + `whatToAdd`

☑️ `addDays(nDays:number)` <ins>method</ins>
<br>adds `nDays` days to the instance Date value
<br><ins>returns</ins> instance with Date + `nDays` days

☑️ `addMonths(nMonths:number)` <ins>method</ins>
<br>adds `nMonths` months to the instance Date value
<br><ins>returns</ins> instance with Date + `nMonths` months

☑️ `addWeeks(nWeeks:number)` <ins>method</ins>
<br>adds `nWeeks` weeks to the instance Date value
<br><ins>returns</ins> instance with Date + `nWeeks` days

☑️ `addYears(nYears:number)` <ins>method</ins>
<br>adds `nYears` years to the instance Date value
<br><ins>returns</ins> instance with Date + `nYears` years

☑️ `age` <ins>getter</ins>
<br>the age in years from the instance date to now.
<br>**Note**: absolute, future instance Dates will also show a value, e.g. `$D().add('1 year').age` => 1
<br><ins>returns</ins> `number`

☑️ `ageFull` <ins>getter</ins>
<br>the current age for all parts (years, months, days, hours, etc), from the instance Date to now.
<br>**Note**: absolute, future instance Dates will also show a value
<br><ins>returns</ins> `string`

### B
☑️ `between({start, end, include: {start, end}})` <ins>method</ins>
<br>does the instance Date fall between `start` and `end` (both Date or instance)?
<br>Optionally include `include.start` and/or `include.end` (boolean, default false).
<br><ins>returns</ins> `boolean`

### C
☑️ `clone` <ins>getter</ins>
<br>clone the instance, preserving the *instance* locale and timeZone information
<br><ins>returns</ins> new TickTock instance

☑️ `cloneWith(withDate:Date|instance)` <ins>method</ins>
<br>clone the instance and revalue to `withDate`, preserving the *instance* locale and timeZone information.
<br>**Note**: will, in absence of `withDate`, be equivalent to `instance.clone`
<br><ins>returns</ins> new TickTock instance

### D
☑️ `date` <ins>getter/setter</ins>
<br>set or get date values (year, month date).
<br>The getter returns values in the *user* timeZone, use `[instance].zoneDate` for values in *instance* timeZone
<br><ins>returns</ins> `Object<string, number|string> {values4Timezone, year, month, date}`

☑️ `dateNr` <ins>getter/setter</ins>
<br>get or set the date value. The getter return the value in *user* timeZone,
  use `[instance].zoneDateNr` for date in *instance* timeZone.
<br><ins>returns</ins> `number`

☑️ `dateTime` <ins>getter</ins>
<br>date and time values in *user* timeZone, use `[instance].zoneDateTime` for *instance* timeZone.
<br>**Note**: month value is zero based (january = 0)
<br><ins>returns</ins> `Object<string, number> {year, month, date, hours, minutes, seconds, milliSeconds}`

☑️ `dateTimeValues` <ins>getter</ins>
<br>values for *user* timeZone, use `zoneDateTimeValues` for *instance* timeZone.
<br>**Note**: month value is zero based (january = 0)
<br><ins>returns</ins> `number[] [year, month, date, hours, minutes, seconds, milliseconds]`

☑️ `dateValues` <ins>getter</ins>
<br>values for *user* timeZone, use zoneDateValues for *instance* timeZone.
<br>**Note**: month value is zero based (january = 0)
<br><ins>returns</ins> `number[] [year, month, date]`

☑️ `day` <ins>getter</ins>
<br>weekday number (zero based, 0 = sunday) for *user* timeZone, use `zoneDay` for value in *instance* timeZone
<br><ins>returns</ins> `number`

☑️ `dayName` <ins>getter</ins>
<br>the name of the instances' Date weekday. Value for *user* locale, use zoneDayName for locale specific name
<br><ins>returns</ins> `string`

☑️ `daysThisMonth` <ins>getter</ins>
<br>the number of days in the month of the instance Date
<br><ins>returns</ins> `number` (28 - 31)

☑️ `daysUntil(untilDate:Date|instance)` <ins>method</ins>
<br>the number of full days until `untilDate`. May be negative.
<br><ins>returns</ins> `number`

☑️ `differenceTo(differenceToDate:Date|instance)` <ins>method</ins>
<br>the difference of the instance Date with `differenceToDate` in years, months ... etc.
<br>**Note**: timeZone specific for both the instance Date and `differenceToDate`.
<br>In other words, will accurately calculate the difference between two dates in different time zones.
<br><ins>returns</ins> `Object<string, string|number`>

☑️ `differenceUntil(untilDate:Date|TickTock instance)` <ins>method</ins>
<br>the age from the instance Date to `untilDate`, in words ("x years, x months ... etc")
<br><ins>returns</ins> `string`

☑️ `DSTActive` <ins>getter</ins>
<br>is **D**aylight **S**aving **T**ime active for the instance Date in its timeZone (see also `hasDST` getter)
<br><ins>returns</ins> `boolean`

### F
☑️ `firstWeekday(startDay:string|undefined)` <ins>method</ins>
<br>the Date of the first day of the week (monday by default) of the instance Date
<br>When `[startDay]` is falsy  the first week day is inferred from `[instance].localeInfo.weekInfo`
  if available in your browser, otherwise it's Monday.
<br>**Note**: `weekInfo` is *not* available in Firefox.
<br><ins>returns</ins> a new TickTock instance

☑️ `format(template:string, formatOptions:string)` <ins>method</ins>
<br>Formats the date according to the parameters. a default `formatOptions` is encapsulated in the instance,
but can be overridden by providing ones own `formatOptions`. To *add or change* one or more `formatOptions`, 
precede the value with `+`, e.g. `"+l:fr-FR"`.
<br>The method formats the Date value according to the *user (browser/computer) locale and timeZone*.
Use `[instance].zoneFormat` to format according the embedded locale/timeZone.
<br>Based on the [dateformat](https://github.com/KooiInc/dateformat) library, see README.MD up there
<br><ins>returns</ins> `string`

☑️ `fullMonth(forLocale:string)` <ins>method</ins>
<br>creates an Array containing all dates within the month the instance Date
is part of. Optionally for locale `forLocale`, otherwise for the instance locale.
<br><ins>returns</ins> `Array<TickTock instance>`

☑️ `fullWeek(startDay:string|undefined)` <ins>method</ins>
<br>delivers an array of ticktock instances of the week the instance is part of, starting
with `[startDay]` (English weekday name, case insensitive) if provided, 
inferred from `[instance].localeInfo.weekInfo` if available in the browser, or Monday.
<br>**Note**: `weekInfo` is *not* available in Firefox.
<br><ins>returns</ins> `{weekStart: string, inputDate: instance, dates: instance[]}`

### H
☑️ `hasDST` <ins>getter</ins>
<br>is **D**aylight **S**aving **T**ime used in the *instance* timeZone?
<br><ins>returns</ins> `boolean`

☑️ `hours` <ins>getter/setter</ins>
<br>getter returns value for *user* timeZone, use `[instance].zoneHours` for *instance* timeZone value.
<br><ins>returns</ins> `number`

### I
☑️ `info` <ins>getter</ins>
<br>aggregated information about the instance (for user and *instance* locale/timeZone).
<br><ins>returns</ins> `Object` See example above

☑️ `isFuture` <ins>getter</ins>
<br>is the instance Date in the future?
<br><ins>returns</ins> `boolean`

☑️ `isLeapYear` <ins>getter</ins>
<br>is the instance Date in a leap year?
<br><ins>returns</ins> `boolean`

☑️ `ISO` <ins>getter</ins>
<br>shorthand for toISOString()
<br><ins>returns</ins> `string`

☑️ `isPast` <ins>getter</ins>
<br>is the instance Date in the past?
<br><ins>returns</ins> `boolean`

### L
☑️ `local` <ins>getter</ins>
<br>shorthand for `toLocaleString` (using the *instance* locale and timeZone)
<br><ins>returns</ins> `string`

☑️ `localDate` <ins>getter</ins>
<br>shorthand for `toLocaleDateString` (using the *instance* locale and timeZone).
<br><ins>returns</ins> `string`

☑️ `locale` <ins>getter</ins>
<br>what is the instances encapsulated locale?
<br><ins>returns</ins> `string` (e.g. 'en-CA', 'fr')

☑️ `localeInfo` <ins>getter/setter</ins>
<br>the locale/timeZone information encapsulated within the instance.
<br>The setter takes `{locale: string, timeZone: string}` as values, e.g. `[instance].localeInfo = {locale: "en-CA", timeZone: "America/Vancouver"}`.
<br>See the constructor static method [validateLocaleInformation](https://github.com/KooiInc/ticktock.js/wiki/The-TickTock-%27constructor%27-and-its-static-extensions#validateLocaleInformation) for more information.
<br><ins>returns</ins> `Object<string, string> {locale, timeZone, calendar, numberingSystem year, month, day}`

☑️ `localeString` <ins>getter</ins>
<br>shorthand for `toLocaleString` (using the *instance* locale and timeZone). Alias: [instance].local
<br><ins>returns</ins> `string`

☑️ `localTime` <ins>getter</ins>
<br>shorthand for `toLocaleTimeString` (using the *instance* locale and timeZone).
<br><ins>returns</ins> `string`

### M
☑️ `milliseconds` <ins>getter/setter</ins>
<br>The number of milliseconds of the instance Date.
<br><ins>returns</ins> `number`

☑️ `minutes` <ins>getter/setter</ins>
<br>getter returns value for *user* timeZone (use `zoneMinutes` for the *instance* timeZone).
<br><ins>returns</ins> `number`

☑️ `month` <ins>getter/setter</ins>
<br>**Note**: getter returns zero based value for *user* timeZone (use `[instance].zoneMonth` for the value
<br>in the *instance* timeZone),but setter is not zero based (so january is 1)
<br><ins>returns</ins> `number`

☑️ `monthName` <ins>getter</ins>
<br>**Note**: for *user* locale, use zoneMonthName for *instance* locale
<br><ins>returns</ins> `string`

### N
☑️ `names` <ins>getter</ins>
<br>names for months (short/long), weekdays (short/long), month, weekday within the *user* locale/timeZone.
<br>Use `[instance].zoneNames` for the same within the *instance* locale/timeZone.
<br><ins>returns</ins> `Object<string, Array<string>>`

☑️ `next(day:string)` <ins>method</ins>
<br>retrieve new instance for next `day` (the english weekday name, either short or long,
<br>case insensitive, e.g. 'mon' or 'MONDAY')
<br><ins>returns</ins> new TickTock instance derived from the instance for the first day *after* the instance Date

☑️ `nextMonth` <ins>getter</ins>
<br><ins>returns</ins> instance with value Date + one month

☑️ `nextWeek` <ins>getter</ins>
<br><ins>returns</ins> instance with value Date + one week

☑️ `nextYear` <ins>getter</ins>
<br><ins>returns</ins> instance with value Date + one year

### O
☑️ `offsetFrom(fromDate: Date|TickTock instance|undefined)` <ins>method</ins>
<br>**Note**: assumes Date within *user* timeZone with a plain Date or no `fromDate`.
<br><ins>returns</ins> `Object<string, Array<string>> { fromTZ, toTZ, offset }`

### P
☑️ `previous(day:string)` <ins>method</ins>
<br>retrieve new instance for previous `day` (the english weekday name,
<br>either short or long, case insensitive, e.g. 'mon' or 'MONDAY')
<br><ins>returns</ins> new TickTock instance derived from the instance for the first day *before* the instance Date

☑️ `previousMonth` <ins>getter</ins>
<br><ins>returns</ins> instance with value Date - one month

☑️ `previousWeek` <ins>getter</ins>
<br><ins>returns</ins> instance with value instance Date - one week

☑️ `previousYear` <ins>getter</ins>
<br><ins>returns</ins> instance with value Date - one year

### Q
☑️ `quarter` <ins>getter</ins>
<br><ins>returns</ins> `string` (First, ..., Fourth)

☑️ `quarterNr` <ins>getter</ins>
<br><ins>returns</ins> `number` (1 - 4)

### R
☑️ `relocate({locale:string, timeZone:string})` <ins>method</ins>
<br>change the locale/timeZone information of the instance
<br>**Note**: can also be done with the `localeInfo` setter
<br><ins>returns</ins> instance with changed embedded `locale` and/or `timeZone` from parameters

☑️ `removeTime` <ins>getter</ins>
<br><ins>returns</ins> instance with time 00:00:00.000

☑️ `revalue(newValue:Date)` <ins>method</ins>
<br>change the instance Date value
<br><ins>returns</ins> The instance with Date from `newValue`

### S
☑️ `seconds` <ins>getter/setter</ins>
<br>get/set seconds of the instance Date.
<br><ins>returns</ins> `number`

☑️ `set[...]` <ins>method</ins>
<br>The native set[...] methods of a `Date` (e.g. `.setFullYear`) 
for a TickTock instance can be used.
<br>Using native methods *does* change the instance date value.
<br>Invoked set[...] methods may be chained 
(e.g. `[instance].setFullYear(2000).setHours(23)`).
<br><ins>returns</ins> the current TickTock instance

☑️ `setDateValues({year:number, month:number, date:number})` <ins>method</ins>
<br>Set the `year`, `month` (zero based) and/or `date` part of a TickTock instance.
<br>**Note**: because this method returns the instance, the result can be chained.
<br><ins>returns</ins> The TickTock instance

☑️ `setTimeValues({hours:number, minutes:number, seconds:number, milliseconds})` <ins>method</ins>
<br>Set the `hours`, `minutes`, `seconds` and/or `milliseconds` part of a TickTock instance.
<br>**Note**: because this method returns the instance, the result can be chained.
<br><ins>returns</ins> The TickTock instance

☑️ `subtract(whatToSubtract:string|string[])` <ins>method</ins>
<br>subtracts `whatToSubtract` to the instance Date value.
<br>**Note**: `whatToSubtract` Can be a single string
<br>(e.g. '1 week, 3 hours, 5 minutes'), or 1 or more strings (e.g. '2 years', '1 month')
<br><ins>returns</ins> instance derived with Date value according to subtracted values

### T
☑️ `time` <ins>getter/setter</ins>
<br>getter returns values for *user* timeZone, use `[instance].zoneTime` for localized time values.
<br><ins>returns</ins> `Object<string, number} {hours, minutes, seconds, milliseconds}`

☑️ `timeValues` <ins>getter</ins>
<br>Returns values for *user* timeZone, use `[instance].zoneTimeValues` for localized time values
<br><ins>returns</ins> `Array<number> [hours, minutes, seconds, milliseconds]`

☑️ `timeZone` <ins>getter</ins>
<br>retrieve the timeZone value (a string) of the instance
<br><ins>returns</ins> `string`

☑️ `toArray(local:boolean)` <ins>method</ins>
<br>Returns an `Array` of the individual date and time values, either for the embedded timeZone
(`local: false`) or the local environment timeZone (`local: true`). `local` is `false` by default.
<br><ins>returns</ins> `Array<number>`

☑️ `tomorrow` <ins>getter</ins>
<br><ins>returns</ins> instance with value Date + 1 day

☑️ `toString({template:string, formatOptions:string, local:boolean(false)})` <ins>method</ins>
<br>overrides `Date.prototype.toString` with possibility to format the resulting string 
(using `template` and/or `formatOptions`, see `[instance].format`).
<br>The instance Date value will be formatted as `Date.prototype.toString` but 
using the values for the *instance encapsulated timeZone* by default (if applicable). 
<br>So `local` is `false` by default. Providing `true` for `local` will stringify the 
instance Date value within to local environment time zone.  
<br>To retrieve the default `Date.prototype.toString()`, use `[instance].value.toString()`.
<br><ins>returns</ins> `string`

### U
☑️ `unixEpochTimestamp` <ins>getter</ins>
<br>retrieve the instances' Date unix timestamp
<br><ins>returns</ins> `number`

☑️ `userLocaleInfo` <ins>getter</ins>
<br>retrieve the *user* locale information.
<br>**Note**: one can also use a static constructor getter `$D.localeInformation`
<br><ins>returns</ins> `Object`

☑️ `UTC` <ins>getter</ins>
<br><ins>returns</ins> new TickTock instance with encapsulated UTC timeZone.

☑️ `UTCOffset` <ins>getter</ins>
<br><ins>returns</ins> `{fromTZ:string ('UTC'), toTZ:string (embedded timeZone), offset:string (+/-hh:mm)}`

### V
☑️ `value` <ins>getter</ins>
<br><ins>returns</ins> `Date`

☑️ `values(local:boolean)` <ins>method</ins>
<br>Returns an `Object` containing individual date and time values, either for the embedded timeZone
(`local: false`) or the local environment timeZone (`local: true`). `local` is `false` by default. 
<br>For clarity the timeZone is included in the return value.
<br><ins>returns</ins> `Object<string, number|string>`

### W
☑️ `weeknr` <ins>getter</ins>
<br><ins>returns</ins> `number`

☑️ `weeksInYear` <ins>getter</ins>
<br>the number of weeks in the instance Date year
<br><ins>returns</ins> `number`

### Y
☑️ `year` <ins>getter/setter</ins>
<br>**Note**: getter returns year in *user* timeZone, use `[instance].zoneYear` getter
<br>for year in the *instance* timeZone.
<br><ins>returns</ins> `number`

☑️ `yesterday` <ins>getter</ins>
<br><ins>returns</ins> instance with value Date - one day

### Z
☑️ `zoneDate` <ins>getter</ins>
<br>Returns Date values Object for *instance* timeZone
<br><ins>returns</ins> `Object<string, number|string> {values4Timezone, year, month, date}`

☑️ `zoneDateNr` <ins>getter</ins>
<br>Returns instance date value for *instance* timeZone
<br><ins>returns</ins> `number`

☑️ `zoneDateTime` <ins>getter</ins>
<br>Returns values for *instance* timeZone
<br><ins>returns</ins> `Object<string, number> {year, month, date, hours, minutes, seconds, milliseconds}`

☑️ `zoneDateTimeValues` <ins>getter</ins>
<br><ins>returns</ins> `number[] [year, month, date, hours, minutes, seconds, milliseconds]`

☑️ `zoneDateValues` <ins>getter</ins>
<br>Returns Date values for *instance* timeZone
<br><ins>returns</ins> `number[] [year, month, date]`

☑️ `zoneDay` <ins>getter</ins>
<br>Returns (zero based, sunday = 0) weekday value from *instance* timeZone
<br><ins>returns</ins> `number`

☑️ `zoneDayname` <ins>getter</ins>
<br>Returns weekday name from *instance* locale
<br><ins>returns</ins> `string`

☑️ `zoneFormat(formatStr:string[, moreOptions:string])` <ins>method</ins>
<br>Formats the date according to the parameters. a default `formatOptions` is encapsulated in the instance,
but can be overridden by providing ones own `formatOptions`. To *add or change* one or more `formatOptions`,
precede the value with `+`, e.g. `"+l:fr-FR"`.
<br>The method formats the Date value according to the instance *embedded locale and timeZone*. 
Use `[instance].format` to format according the embedded locale/timeZone.
<br>Based on the [dateformat](https://github.com/KooiInc/dateformat) library, see README.MD up there
<br><ins>returns</ins> `string`

☑️ `zoneHours` <ins>getter</ins>
<br>Returns value within the *instance* timeZone
<br><ins>returns</ins> `number`

☑️ `zoneMinutes` <ins>getter</ins>
<br>Returns instance Date minutes value within the *instance* timeZone
<br><ins>returns</ins> `number`

☑️ `zoneMonth` <ins>getter</ins>
<br>Returns (zero based, january = 0) month value within the *instance* timeZone
<br><ins>returns</ins> `number`

☑️ `zoneMonthname` <ins>getter</ins>
<br>Returns month name from the *instance* locale
<br><ins>returns</ins> `string`

☑️ `zoneNames` <ins>getter</ins>
<br><ins>returns</ins> `Object<string, string|Object<string, Array<string>> {locale, timeZone, dayName, montName, dayNames:{long, short}, monthNames:{long, short}}`

☑️ `zoneSeconds` <ins>getter</ins>
<br>Returns instance Date seconds value within the *instance* timeZone
<br><ins>returns</ins> `number`

☑️ `zoneTime` <ins>getter</ins>
<br>Returns instance Date time values within the *instance* timeZone
<br><ins>returns</ins> `Object<string, number> {hours, minutes, seconds, milliseconds}`

☑️ `zoneTimeValues` <ins>getter</ins>
<br>Returns instance Date time values within the *instance* timeZone
<br><ins>returns</ins> `number[] [hours, minutes, seconds, milliseconds]`

☑️ `zoneYear` <ins>getter</ins>
<br>Returns the instance Date year value within the *instance* timeZone
<br><ins>returns</ins> `number`
