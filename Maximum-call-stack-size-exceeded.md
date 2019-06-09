```
jQuery('.et_pb_toggle').click(function(e, param){
  if (param !== 'force_click') {
    jQuery('.et_pb_toggle_title').trigger('click', ['force_click']);
  }
});
```