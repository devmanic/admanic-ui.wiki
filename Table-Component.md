Component that used for data table.

### Import

```
import * as admUI from 'admanic-ui';
...

@NgModule({
    declarations: [],
    imports: [
       admUI.TableModule,
       ...
    ],
    exports: [],
    providers: [ ]
})
export class AppModule {
}
```

## Basic Usage

```
<table adm-table
  [listData]="listData"
  [columns]="columnsOptions"
  [all_check]="null">
  <tr *ngFor="let item of listData;">
    <td admColumn="column_name_1">{{item.key_1}}</td>
    <td admColumn="column_name_2">{{item.key_2}}</td>
    <td admColumn="column_name_3">{{item.key_3}}</td>
  </tr>
</table>
```

Every `<td>` tag should have `admColumn` attribute. Value of this attribute should match with id of some element from `columns` input. Depend on this it will be sorted & hidden.


### Inputs

* `columns:{name:string, id:string, sortable?:boolean}[]` - adds headers (`thead`) to the table. if sortable is true - when user clicks on this column will be emitted `onSortBy` event.

    <img src="https://content.screencast.com/users/MaksZhitlov/folders/Jing/media/b2bcd9ef-d3a5-45c2-8eca-5a8b40b79c58/00000040.png" width="500">

* `listData:any[]` -  data array, that will be iterated in table body

* `activeSortByField:string` - id of item from `columns`, by which is now data sorted

* `activeSortOrder:number<1|0>` - specifies the sort order

* `all_check:boolean` - if set true, all items in the `listData` array will receive `checked:true` param. used 2 way-data binding

### Outputs

* `onSortBy:EventEmitter<string>` - will be emitted on click by sortable header

* `onCheckedAllItem: EventEmitter<any>` - emitted when every item in the array will receive `checked:true` property 

* `all_checkChange:EventEmitter<boolean>` - will be emitted when value of `all_check` variable changed (true or false)