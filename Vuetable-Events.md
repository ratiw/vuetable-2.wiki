## Vuetable - Events

### # vuetable:row-changed
- payload:
  - `{_Object_} dataItem` -- the current data item
- description

  This event will be fired when Vuetable loops through the data during table row rendering. This will be useful if you want to do some processing with the data, e.g. summing up the values.

  > __Important!__  
  >  Please note that you MUST NOT change the pass-in data item or try to update any instance data during this event, or it will cause "indefinite update loop". The only way to work inside this event is to use the variable define outside of Vue.js instance


### # vuetable:row-clicked
- payload:
  - `{_Object_} dataItem` -- the current data item
  - `{_Event_} event` -- the MouseObject event
- description

  This event will be fired when the user clicked on any column in the row. You can use the pass-in event object to target the DOM element that you want to manipulate. The pass-in data item argument is the actual data that Vuetable received from the server and it is reactived. Which means if you changed its value, the data displayed in the table will also be changed.

  > Changing the pass-in data in this event will not cause "indefinite update loop" However, the change only affects the current displaying data. It does not change anything on the server side.

### # vuetable:row-dblclicked
- payload:
  - `{_Object_} dataItem` -- the current data item
  - `{_Event_} event` -- the MouseObject event
- description

  This event will be fired when the user "double-clicked" on any column in the row. You can use the pass-in event object to target the DOM element that you want to manipulate. The pass-in data item argument is the actual data that Vuetable received from the server and it is reactived. Which means if you changed its value, the data displayed in the table will also be changed.

  > Changing the pass-in data in this event will not cause "indefinite update loop" However, the change only affects the current displaying data. It does not change anything on the server side.

### # vuetable:cell-clicked
- payload:
  - `{_Object_} dataItem` -- the current data item
  - `{_Object_} field` -- the field object that causes this event
  - `{_Event_} event` -- the MouseObject event
- description

  This event will be fired when a cell in the tabel body has been clicked.



### # vuetable:cell-dblclicked
- payload:
  - `{_Object_} dataItem` -- the current data item
  - `{_Object_} field` -- the field object that causes this event
  - `{_Event_} event` -- the MouseObject event
- description

  This event will be fired when a cell in the table body has been double-clicked.

### # vuetable:detail-row-clicked
- payload:
  - `{_Object_} dataItem` -- the current data item
  - `{_Event_} event` -- the MouseObject event
- description

  This event will be fired when an area of detail row has been clicked.

### # vuetable:loading
- payload: _none_
- description

  This event will be fired before Vuetable starts to request the data from the server. This is useful for triggering the display of loading image.

### # vuetable:load-success
- payload:
  - `{_Object_} response` -- the response returned from the server
- description

  This event will be fired when the data was successfully loaded from the server.

### # vuetable:load-error
- payload:
  - `{_Object_} response` -- the response returned from the server
- description

  This event will be fired when up the data cannot be retrieved from the server or the server responses with an error.

### # vuetable:loaded
- payload: _none_
- description

  This event will be fired after Vuetable got response back from the server. This event does not indicate whether the request was successful or failed. It just indicates that the request is finished and it got the response back.

  This is useful for ending/hiding the loading image.

### # vuetable:pagination-data
- payload:
  - `{_Object_} tablePagination` -- pagination information
- description

  This event will be fired when the data has sucessfully been retrieved from the server and there is pagination information available.

### # vuetable:initialized
- payload:
  - `{_Array_} tableFields` -- the normalized fields definition
- description

  This event will be fired after the fields definition have been normalized during the `created` lifecycle hook.

### # vuetable:checkbox-toggled
- payload:
  - `{_Boolean_} isChecked` -- the state of the checkbox
  - `{_Object_} dataItem` -- the current data item
- description

  This event will be fired whenever the checkbox has been toggled.

### # vuetable:checkbox-toggled-all
- payload:
  - `{_Boolean_} isChecked` -- the state of the checkbox
- description

  This event will be fired when the select-all checkbox has been toggled.

