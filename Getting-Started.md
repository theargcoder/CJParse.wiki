# Core classes:
## `cjparse`
> ### Details
>  - This is the main constructor of the library, when created it requires the JSON file/string as input to be mapped into memory for use.
>  - Internally (on construction) it calls class `cjparse_json_parser` to properly parse the JSON file/string into memory
> The parsed JSON is stored in a structure called `cjparse_json_value` more on that on their respective docs.
> The stored JSON is publicly accessible on `cjparse::JSON` for the use that the user wants to give it.
>### API
>> The `cjparse` class provides 6 API member functions as of **`31st 2024`**
>>  - `return_the_value`
>>  - `return_the_value_in_tree`
>>- `return_the_value_inside_object`
>>  - `check_if_type`
>>  - `check_if_type_in_tree`
>>  - `check_if_type_inside_object`
> ### More info can be found on the `cjparse` page of the wiki
## `cjparse_json_generator` 
>### Details
>- This is the class used to generate a json standard obliging string form type `json_value` or structure `cjparse_json_value`
>- Reads the contents of the inputed type and properly generates the json string
>- Stores the JSON generated string in `cjparse_json_generator::JSON_string`
>### More info can be found on the `cjparse_json_generator` page of the wiki
## `cjparse_json_parser` 
>### Details - not for end user use
>- This is an internal class that the end user shouldn't need to interact with
>- Parses the inputed string/filestream into memory on the `cjparse` class
>- has a robust algorithm to handle all the possible json types and nesting.
>### More info can be found on the `cjparse_json_parser` page of the wiki