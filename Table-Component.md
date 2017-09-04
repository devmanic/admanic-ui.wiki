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

### Basic Usage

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

## Inputs

`columns:{name:string, id:string, sortable?:boolean}[]` - adds headers (`thead`) to the table. if sortable is true - when user clicks on this column will be emitted `onSortBy` event.