## Vuetable - Methods

### # normalizeFields
- params: _none_
- description

  Parse `fields` definition to field objects usable by Vuetable. This method is called automatically "once" during 
  the `created` life cycle hook. 

  If you dynamically change the `fields` prop, you will need to manually call `normalizeFields` method to properly 
  parse the `fields` definition as Vuetable will not be able to pickup the change and will not work as expected.

### # setData
- params: 
  - data: _Array_
- description

  You can use this method to manually set the data that Vuetable will be used for table rendering instead of requesting 
  data from the server.

  > __Note__
  > The method will automatically set `api-mode` to `false`.

### # transform
- params: 
  - data: _Array_
- must return: _Array_
- description

  aa

### # gotoPreviousPage
- params: _none_
- description

  aa

### # gotoNextPage
- params: _none_
- description

  aa

### # gotoPage
- params: 
  - page: _Number_
- description

  aa

### # changePage
- params:
  - page: _String_, _Number_

### # isVisibleDetailRow
- params: 
  - rowId: _Number_
- description

  aa

### # showDetailRow
- params: 
  - rowId: _Number_
- description

  aa

### # hideDetailRow
- params: 
  - rowId: _Number_
- description

  aa

### # toggleDetailRow
- params: 
  - rowId: _Number_
- description

  aa

### # showField
- params: 
  - index: _Number_
- description

  aa

### # hideField
- params: 
  - index: _Number_
- description

  aa

### # toggleField
- params: 
  - index: _Number_
- description

  aa

### # reload
- params: _none_
- description

  aa

### # refresh
- params: _none_
- description

  aa

