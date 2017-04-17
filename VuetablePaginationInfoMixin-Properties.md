## VuetablePaginationInfoMixin

### Properties

#### # css
- type: _Object_
- default: 
  ```
  {
    infoClass: 'left floated left aligned six wide column'
  }
  ```
- description:

  aa
  
#### # info-template
- type: _String_
- default: `Displaying {from} to {to} of {total} items`
- description:

  aa
  
#### # no-data-template
- type: _Object_
- default: `No relevant data`
- description:

  aa

### Data

#### # tablePagination
- type: _Object_
- default: `null`


### Computed

#### # paginationInfo
- params: _none_
- return: _String_

  aa

### Methods

#### # setPaginationData
- params:
  - tablePagination: _Object_
- description

  This method will set pagination data using the given parameter.  

#### # resetData
- params: _none_
- description

  This method will set `tablePagination` to null.


### Events

_None_
