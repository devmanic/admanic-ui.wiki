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

* `admTypeahead: (text: Observable<string>) => Observable<string[]>` 
   a function that takes an Observable string, and should return a Observable array. Inside can sort the array depending on the term or sending a request to the server. Will be called when the user enters characters in the input.

* `debounceTime: number = 100` - the delay before calling the function specified in the input `admTypeahead`

### Outputs

* `selectItem = new EventEmitter<{result:string}>()` - emitted when user select some item from list