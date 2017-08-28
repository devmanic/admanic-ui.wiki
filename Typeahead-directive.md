Provides autocomplete preview on search inputs.

### Input

`import {TypeaheadModule} from 'admanic-ui`;

### Basic Usage

template:

```
<input type="text" [admTypeahead]="searchTypeahead">
```

component:

```
searchArray: string[] = ['example 1', 'example 2'];

searchTypeahead = (text$: Observable<string>) => {
  return text$
    .debounceTime(200)
    .distinctUntilChanged()
    .switchMap((term) => {
      return Observable.of(term.length > 1 ? this.searchArray.filter(str => str.includes(term)) : []);
    });
}
```

### Inputs

* `admTypeahead: (text: Observable<string>) => Observable<any[]>` 
   
