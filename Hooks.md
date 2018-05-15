## Filters

```php
$allowed_fields = apply_filters('fdc_allowed_entry_fields', null, $data);
```
```php
$data = apply_filters('fdc_pre_save_entry_data', $data, $errors);
```
Parameter `$errors` is a plain [WP_Error](https://codex.wordpress.org/Class_Reference/WP_Error) instance.
```php
$wp_list_table_columns = apply_filters('fdc_manage_entries_columns', $columns);
```
```php
wp_send_json_error( apply_filters('fdc_entry_after_save_error_response', $entry_id) );
```
```php
wp_send_json_success( apply_filters('fdc_entry_after_save_success_response', $entry_id) );
```
```php
wp_send_json_error( apply_filters('fdc_entry_after_delete_error_response', $entry_id) );
```
```php
wp_send_json_success( apply_filters('fdc_entry_after_delete_success_response', $entry_id) );
```
```php
$override_file_upload_handler = apply_filters('fdc_override_upload_handler', false);
```
```php
$upload_folder_name = apply_filters('fdc_upload_folder_name', 'fdc-{suffix}');
```
```php
/* Removed in v2.2.0 */
$sql = apply_filters('fdc_entries_search_sql', $sql);
```
```php
$sql = apply_filters('fdc_entries_request_sql', $sql);
```

## Actions
```php
do_action('fdc_pre_get_entries', $query);
```
```php
do_action('fdc_after_entry_inserted', $entry_id);
```
```php
do_action('fdc_after_entry_deleted', $entry_id, $entry, $force);
```
```php
do_action('fdc_thickbox_iframe_content', $entry_id, $entry);
```
```php
do_action('fdc_restrict_manage_entries');
```
```php
do_action('fdc_manage_entries_custom_column', $entry, $column_name);
```
```php
do_action('fdc_before_upload_file_handler', $entry_id, $_FILES);
```