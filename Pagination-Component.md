### Import
`import { PaginationModule } from 'admanic-ui';`

## Basic usage

```
<adm-pagination [current]="1" [total]="220" [itemsPerPage]="10"></adm-pagination>
```

<img src="https://content.screencast.com/users/MaksZhitlov/folders/Jing/media/1d2831a3-dd7e-487a-9656-523df141ecc0/00000034.png" width="400">

## Inputs

* `total:number` - total count of rows

* `itemsPerPage:number` - count of items shown on the one page

* `current:number` - index of current page. used 2-way data bindings.

* `showDropdown: boolean = true` - if set false, dropdown with list of page numbers will be hidden


## Outputs

* `onPageChanged: EventEmitter<number>` - emitted when new page was selected from UI