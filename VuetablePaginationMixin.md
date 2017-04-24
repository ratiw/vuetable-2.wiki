## VuetablePaginationMixin

### Properties

#### # css
- type: _Object_
- default: 
  ```javascript
  {
    wrapperClass: 'ui right floated pagination menu',
    activeClass: 'active large',
    disabledClass: 'disabled',
    pageClass: 'item',
    linkClass: 'icon item',
    paginationClass: 'ui bottom attached segment grid',
    paginationInfoClass: 'left floated left aligned six wide column',
    dropdownClass: 'ui search dropdown',
    icons: {
      first: 'angle double left icon',
      prev: 'left chevron icon',
      next: 'right chevron icon',
      last: 'angle double right icon',
    }
  }
  ```

descripton

#### # on-each-side
- type: _Number_
- default: `2`

descripton

### Computed

#### # totalPage
- return: _Number_

description

#### # isOnFirstPage
- return: _Boolean_

description

#### # isOnLastPage
- return: _Boolean_

description

#### # notEnoughPages
- return: _Boolean_

description

#### # windowSize
- return: _Number_

description

#### # windowStart
- return: _Number_

description


### Data
#### # tablePagination
- type: _Object_
- default: `null`


### Methods

#### # isCurrentPage
- params:
  - page: _Number_
  
  description
  
#### # setPaginationData
- params:
  - tablePagination: _Object_
  
  description

#### # resetData
- params: _none_
- description

  This method will set `tablePagination` to null.

### Events

#### # vuetable-pagination:change-page
- payload:
  - page: _Number_, _String_
  
  description:
  
