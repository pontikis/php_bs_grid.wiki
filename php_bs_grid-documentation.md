# What is php_bs_grid

php datagrid with jquery, jquery-ui and bootstrap frontend

Simple, secure, easy to use.

## php_bs_grid features

Displays database data in table format.

* Responsive design
* Customizable columns
* Pagination
* Simple column sorting
* Advanced sorting
* Filters (text, lookup, date)
* Export (Excel .xlsx)
* Multi-language
* Databases supported: MySQL (or MariaDB), PostgreSQL
* Prepared statements supported


## php_bs_grid files

1. ``php_bs_grid.class.php`` (php class)
2. ``jquery.php_bs_grid.js`` (jquery plugin) 
3. ``constants.php`` (php constants to include)
4. ``template.php`` main template
5. ``template_criteria_example.php`` criteria template
6. ``example.js`` page js file
7. ``php_bs_grid.css`` main css file

## php_bs_grid dependencies

### back-end
* tested with php v5.6
* dacapo (database abstraction - MySQL, PostGreSQL) - https://github.com/pontikis/dacapo
* PHPExcel is required for export https://github.com/PHPOffice/PHPExcel

### front-end
* jquery https://jquery.com/ (tested with v3.1.1)
* jquery-ui (only datepicker) http://jqueryui.com/ (tested with v1.12.1)
* bootstrap http://getbootstrap.com/ (tested with v3.3.7)


## How to use php_bs_grid

```php
<?php
/**
 * Example file for php_bs_grid v0.9.0
 */
require_once '/path/to/dacapo.class.php';
require_once '/path/to/php_bs_grid.class.php';
require_once '/path/to/php_bs_grid/constants.php';
require_once '/path/to/PHPExcel.php';

$ds = new dacapo($db_settings);
$objPHPExcel = new PHPExcel();

/*
 * php_bs_grid parameters ******************************************************
 */
$a_columns = array(...);
$a_strings = array(...);

/*
 * INITIALIZE php_bs_grid ******************************************************
 */
$a_dg_params = array(
	'dg_columns' => $a_columns,
	'dg_select_count_column' => 'c.id',
	'dg_select_from_sql' => 'FROM contacts c ' .
		'INNER JOIN  demographics d ON c.demographics_id = d.id',
	'dg_show_columns_switcher' => true,
	'dg_show_addnew_record' => true,
	'dg_rows_per_page_options' => array(10, 20, 30, 50, 100),
	'dg_columns_to_display_options' => array(C_PHP_BS_GRID_COLUMNS_DEFAULT, C_PHP_BS_GRID_COLUMNS_MORE),
	'dg_columns_default_icon' => 'glyphicon glyphicon-resize-full',
	'dg_columns_more_icon' => 'glyphicon glyphicon-resize-small',
	'dg_col_sortable_class' => 'col-sortable',
	'dg_sort_asc_indicator' => '<span class="glyphicon glyphicon-chevron-up" aria-hidden="true"></span> ',
	'dg_sort_desc_indicator' => '<span class="glyphicon glyphicon-chevron-down" aria-hidden="true"></span> ',
	'dg_advanced_sorting_options' => $a_advanced_sorting_options,
	'dg_allow_export_excel' => true,
	'dg_export_excel_options' => array(C_PHP_BS_GRID_EXPORT_EXCEL_NO, C_PHP_BS_GRID_EXPORT_EXCEL_YES),
	'dg_export_excel_basename' => 'contacts',
	'dg_main_template_path' => '/path/to/php_bs_grid/template.php',
	'dg_criteria_template_path' => '/path/to/php_bs_grid/template_criteria.php',
	'dg_form_action' => urlencode('/form/action.php'),
	'dg_strings' => $a_strings
);
$dg = new php_bs_grid($ds, $objPHPExcel, $a_dg_params);

/**
 * Define Criteria *************************************************************
 */
// define operators

/**
 * get POST vars for CRITERIA ...
 */

// criteria html params
$a_criteria_params_html_lastname = array(...);

// criteria
$a_criteria = array(...);

/**
 * Set criteria
 */
$dg->setCriteria($a_criteria);

/*
 * retrieve db data ************************************************************
 * This applies query criteria (WHERE SQL)
 * counts rows returned
 * and retrieves current page data (to display)
 * or all rows returned (for Excel export)
 */
$res = $dg->retrieveDbData();
if($res === false) {
	trigger_error($dg->getError(), E_USER_ERROR);
}
$db_data = $dg->getDbData();

/*
 * custom format retrieve db data (OPTIONAL) ***********************************
 */
$dg->setDbDataFormatted($db_data);

/*
 * Excel export ****************************************************************
 */
if($dg->allowExportExcel()) {
	if($dg->getExportExcel() === C_PHP_BS_GRID_EXPORT_EXCEL_YES) {
		if($dg->exportExcel() === false) {
			trigger_error($dg->getError(), E_USER_ERROR);
		} else {
			exit;
		}
	}
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Page title</title>
    <meta name="description"
          content="description">
    <meta name="author"
          content="author">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <link id="bootstrap_css"
          rel="stylesheet"
          type="text/css"
          href="/lib/front_end/bootstrap_v3.3.7/bootstrap.css">
    <link id="jquery_ui_css"
          rel="stylesheet"
          type="text/css"
          href="/lib/front_end/jquery-ui_v1.12.1/css/smoothness/jquery-ui.min.css">
    <link rel="stylesheet"
          type="text/css"
          href="/lib/front_end/php_bs_grid/php_bs_grid.css">

    <script src="/lib/front_end/jquery_v3.1.1/jquery.min.js"
            type="text/javascript"></script>
    <script src="/lib/front_end/bootstrap_v3.3.7/bootstrap.min.js"
            type="text/javascript"></script>
    <script src="/lib/front_end/jquery-ui_v1.12.1/js/jquery-ui.min.js"
            type="text/javascript"></script>
    <script src="/lib/front_end/jquery-ui-i18n/datepicker/datepicker-en.js"
            type="text/javascript"></script>
    <script src="/lib/front_end/php_bs_grid/jquery.php_bs_grid.js"
            type="text/javascript"></script>
    <script src="/path/to/example.js"
            type="text/javascript"></script>
</head>

<body>

<div class="container">

    <h1>Page title</h1>

	<?php include_once $dg->getMainTemplatePath() ?>

</div>

</body>
</html>
```

## Constants

```php
/**
 * PHP_BS_GRID constants
 */

// pagination
define('C_PHP_BS_GRID_DEFAULT_PAGE_NUM', 1);
define('C_PHP_BS_GRID_DEFAULT_ROWS_PER_PAGE', 10);

// show more or less (default) columns
define('C_PHP_BS_GRID_COLUMNS_DEFAULT', 1);
define('C_PHP_BS_GRID_COLUMNS_MORE', 2);

// advanced sorting
define('C_PHP_BS_GRID_SHORT_ADVANCED_IGNORE', 1);
define('C_PHP_BS_GRID_SHORT_ADVANCED_DEFAULT', 2);

// export CSV
define('C_PHP_BS_GRID_EXPORT_EXCEL_NO', 1);
define('C_PHP_BS_GRID_EXPORT_EXCEL_YES', 2);

// text criteria operators
define('C_PHP_BS_GRID_CRITERIA_TEXT_IGNORE', 1);
define('C_PHP_BS_GRID_CRITERIA_TEXT_EQUAL', 2);
define('C_PHP_BS_GRID_CRITERIA_TEXT_STARTS_WITH', 3);
define('C_PHP_BS_GRID_CRITERIA_TEXT_CONTAINS', 4);
define('C_PHP_BS_GRID_CRITERIA_TEXT_IS_NULL', 5);

// lookup criteria operators
define('C_PHP_BS_GRID_CRITERIA_LOOKUP_IGNORE', 1);
define('C_PHP_BS_GRID_CRITERIA_LOOKUP_EQUAL', 2);
define('C_PHP_BS_GRID_CRITERIA_LOOKUP_IS_NULL', 3);

// number criteria operators - TODO not yet implemented
define('C_PHP_BS_GRID_CRITERIA_NUMBER_IGNORE', 1);
define('C_PHP_BS_GRID_CRITERIA_NUMBER_EQUAL', 2);
define('C_PHP_BS_GRID_CRITERIA_NUMBER_IN', 3);
define('C_PHP_BS_GRID_CRITERIA_NUMBER_LESS_THAN_OR_EQUAL_TO', 4);
define('C_PHP_BS_GRID_CRITERIA_NUMBER_GREATER_THAN_OR_EQUAL_TO', 5);
define('C_PHP_BS_GRID_CRITERIA_NUMBER_IS_NULL', 6);

// date criteria operators
define('C_PHP_BS_GRID_CRITERIA_DATE_IGNORE', 1);
define('C_PHP_BS_GRID_CRITERIA_DATE_EQUAL', 2);
define('C_PHP_BS_GRID_CRITERIA_DATE_LESS_THAN_OR_EQUAL_TO', 3);
define('C_PHP_BS_GRID_CRITERIA_DATE_GREATER_THAN_OR_EQUAL_TO', 4);
define('C_PHP_BS_GRID_CRITERIA_DATE_IS_NULL', 5);
```

## Parameters

```php
$a_dg_params = array(
	'dg_columns' => $a_columns,
	'dg_select_count_column' => 'id',
	'dg_select_from_sql' => 'FROM my-table',

         // optional
	'dg_fixed_where' => $a_fixed_where,
	'dg_fixed_bind_params' => $a_fixed_bind_params,

	'dg_show_columns_switcher' => true,
	'dg_show_addnew_record' => true,
	'dg_rows_per_page_options' => array(10, 20, 30, 50, 100),
	'dg_columns_to_display_options' => array(C_PHP_BS_GRID_COLUMNS_DEFAULT, 
                                                 C_PHP_BS_GRID_COLUMNS_MORE),
	'dg_columns_default_icon' => 'glyphicon glyphicon-resize-full',
	'dg_columns_more_icon' => 'glyphicon glyphicon-resize-small',
	'dg_col_sortable_class' => 'col-sortable',
	'dg_sort_asc_indicator' => '<span class="glyphicon glyphicon-chevron-up" aria-hidden="true"></span> ',
	'dg_sort_desc_indicator' => '<span class="glyphicon glyphicon-chevron-down" aria-hidden="true"></span> ',
	'dg_advanced_sorting_options' => $a_advanced_sorting_options,
	'dg_allow_export_excel' => true,
	'dg_export_excel_options' => array(C_PHP_BS_GRID_EXPORT_EXCEL_NO, 
                                           C_PHP_BS_GRID_EXPORT_EXCEL_YES),
	'dg_export_excel_basename' => 'my-export',
	'dg_main_template_path' => C_CLASS_PHP_BS_GRID_TEMPLATE_PATH,
	'dg_criteria_template_path' => '/path/to/criteria.php',
	'dg_form_action' => $url,
	'dg_strings' => $a_strings
);
```


## Columns - parameters ($a_columns)

```php
$a_columns = array(
	'column1' => array(
		'header' => 'Column Header',
		'display' => C_PHP_BS_GRID_COLUMNS_DEFAULT,
		'th_class' => 'text-nowrap my-class',
		'td_class' => 'my-class',
		'select_sql' => 'columns1',
		'sort_simple' => true,
		// optional 
		'sort_simple_default' => true,
		'sort_simple_default_order' => 'ASC',
	),
);
```




