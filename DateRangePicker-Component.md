Component for selecting date range.
Implements <a href="https://angular.io/api/forms/ControlValueAccessor" target="_blank">ControlValueAccessor</a>.

## Import

```
import { NgModule } from '@angular/core';
import * as admUI from 'admanic-ui';

@NgModule({
  declarations: [],
  imports: [
    admUI.DateRangePickerModule,
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {
}
```


***

### Basic usage
```
<adm-date-range-picker></adm-date-range-picker>
```
![](https://media.giphy.com/media/l1J9HCWJwB4eiLCVO/giphy.gif)

## Inputs

* `placeholder?:string = 'Select Date'` - Text, that will be shown until date range not selected by user or programmatically.
* `format?:string = 'DD/MM/YYYY'` - The format in which the selected date will be displayed. Support formats that availible in [moment.js](https://momentjs.com/docs/#/displaying/format/) 
* `enableResetBtn:?boolean` - add button, which will clear selected daterange.
* `datePeriods?: {label:string, start:Date, end:Date}[]` - a list of prepared ranges that will be displayed above the calendar.

## Outputs

* `change:EventEmitter<{start:Date, end:Date}>` - will be emitted when range selected by user or programmatically.