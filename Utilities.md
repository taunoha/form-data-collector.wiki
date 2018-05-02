## fdc_insert_entry( $data = array() );

```php
$entry_id = fdc_insert_entry();
```
Function expects some kind of data. Is it provided as an input or is it provided via HTTP POST method ($_POST variable). If no data is provided function won't do anything.

## fdc_get_entries( $args = array() );

```php
$entries = fdc_get_entries(array(
  'ID' => '*',
  'entry__in' => array(),
  'blog_id' => get_current_blog_id(),
  'entry_date_after' => '*',
  'entry_deleted' => '',
  'entries_per_page' => '',
  's' => ''
));
```
## fdc_delete_entry( (int) $entry_id );

```php
$entry_id = fdc_delete_entry(1);
```

## fdc_add_entry_meta( (int) $entry_id, (string) $meta_key, (mixed) $meta_value );
```php
$meta_id = fdc_add_entry_meta( 1, 'some_data', array('a' => 1) );
```
This function won't check for an existing meta_key. It will just add an another meta key with provided value.

## fdc_update_entry_meta( (int) $entry_id, (string) $meta_key, (mixed) $meta_value );
```php
$meta_id = fdc_update_entry_meta( 1, 'some_data', 'Hello!' );
```
this function updates the value of an existing meta key. If it does not exists, it will add it as new meta key.