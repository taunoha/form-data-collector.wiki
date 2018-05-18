## Javascript
```javascript
/**
* fdc.ajax.post([formID | jQuery object | Javascript object], [options])
*
* Sends a POST request to WordPress.
*
* @param  {string|object}  Selector, jQuery HTML Form object or Javascript object
* @param  {object}         The options passed to jQuery.ajax.
* @return {$.promise}      A jQuery promise that represents the request, decorated with an abort() method.
*/
fdc.ajax.post('#form', {
   error: function(data) {
      console.log(data);
   }
   success: function(data) {
      console.log(data);
   }
});
```
## PHP

### fdc_insert_entry( $data = array() );

```php
$entry_id = fdc_insert_entry();
```
Function expects some kind of data. Is it provided as an input or is it provided via HTTP POST method ($_POST variable). If no data is provided function won't do anything.

### fdc_get_entries( $args = array() );

```php
$entries = fdc_get_entries(array(
   'ID' => '*',
   'entry__in' => array(),
   'blog_id' => get_current_blog_id(),
   'entry_deleted' => '',
   'entries_per_page' => -1,
   'offset' => 0,
   'meta_query' => array(),
   'date_query' => array(),
   's' => ''
));
```
### fdc_delete_entry( (int) $entry_id, $force = false );

```php
$entry_id = fdc_delete_entry(1);
```

### fdc_add_entry_meta( (int) $entry_id, (string) $meta_key, (mixed) $meta_value );
```php
$meta_id = fdc_add_entry_meta( 1, 'some_data', array('a' => 1) );
```
This function won't check for an existing meta_key. It will just add an another meta key with provided value.

### fdc_update_entry_meta( (int) $entry_id, (string) $meta_key, (mixed) $meta_value );
```php
$meta_id = fdc_update_entry_meta( 1, 'some_data', 'Hello!' );
```
This function updates the value of an existing meta key. If it does not exists, it will add it as new a meta key.