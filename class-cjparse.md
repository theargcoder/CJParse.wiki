# `cjparse`
 - Is the main constructor of the cjparse library
 - Declares structure `cjparse_json_value` for construction and storage of the JSON data
 - Defines the [JSON datatypes](https://www.rfc-editor.org/rfc/rfc7159#section-6)
 - Internally calls `cjparse_json_parser` which is used to parse a `std::string` containing the JSON formatted data into a public container of type `cjparse_json_value`.

  ### `public` member functions
   > - `return_the_value`
   > - `return_the_value_in_tree`
   > - `return_the_value_inside_object`
   > - `check_if_type`
   > - `check_if_type_in_tree`
   > - `check_if_type_inside_object`
  ### `private` member functions
   > - `return_the_value_internal`
   > - `return_the_value_in_tree_internal`
   > - `return_the_value_inside_object_internal`
   > - `check_if_type_internal`
   > - `check_if_type_in_tree_internal`
   > - `check_if_type_inside_object_internal`
   > - `return_the_value_in_tree_helper`
   > - `check_if_type_in_tree_helper`