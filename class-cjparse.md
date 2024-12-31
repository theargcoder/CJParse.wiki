# `cjparse`

---

The `cjparse` class serves as the core constructor for the **CJParse Library**, designed to facilitate the parsing and storage of JSON data. Below is a detailed breakdown of its components and functionality.

---

### Overview

- Declares the `cjparse_json_value` structure, which is used for constructing and storing JSON data.
- Defines [JSON datatypes](https://www.rfc-editor.org/rfc/rfc7159#section-6), ensuring compliance with the JSON standard.
- Internally utilizes the `cjparse_json_parser` class to transform a `std::string` containing JSON-formatted data into a container of type `cjparse_json_value`.

---
### `typedefs` 
These typedefs simplify usage and improve code readability, providing intuitive aliases for handling JSON data types.
```cpp 
  public:
    using json_null = std::any;
    using json_string = std::string;
    using json_number = std::variant<int, long int, long long int, double, long double>;

    using json_object = std::unordered_map<std::string, cjparse_json_value>;
    using json_array = std::vector<cjparse_json_value>;

    using json_value = std::variant<json_object, json_array, json_null, json_string, json_number, bool>;

```
--- 
  ### `cjparse_json_value`
   - is a `protected` member of `cjparse`
   - not designed for end user to use
   - exists for convenience, used to construct all JSON types.
   - defined as:
```cpp
protected:
    struct cjparse_json_value
    {
        json_value value;

        cjparse_json_value () : value () {}
        cjparse_json_value (bool a) : value (a) {}
        cjparse_json_value (json_object job) : value (job) {}
        cjparse_json_value (json_array jarr) : value (jarr) {}
        cjparse_json_value (json_null jnull) : value (jnull) {}
        cjparse_json_value (json_string jstr) : value (jstr) {}
        cjparse_json_value (json_number jnum) : value (jnum) {}
    };

```
---
internal class declarators
---
### `public` 
```cpp
public:
    json_value return_the_value (std::string &name_to_return_value);
   
    json_value return_the_value_in_tree (std::string &name_to_return_value);
    
    json_value return_the_value_inside_object (std::string &name_of_object_container, std::string &name_to_check_if_type);
  
    template <class T> bool check_if_type (std::string &name_to_check_if_type);
   
    template <class T> bool check_if_type_in_tree (std::string &name_to_check_if_type);
   
    template <class T> bool check_if_type_inside_object (std::string &name_of_object_container,
                                      std::string &name_to_check_if_type);
```
---### ## # 
  ### `private`
```cpp
private:
    std::optional<json_value> return_the_value_internal (std::string &name_to_return_value);

    std::optional<json_value> return_the_value_in_tree_internal (std::string &name_to_return_value);

    std::optional<json_value> return_the_value_inside_object_internal (std::string &name_of_object_container, std::string &name_to_return_value);

    template <class T> std::optional<bool> check_if_type_internal (std::string &name_to_check_if_type);

    template <class T> std::optional<bool> check_if_type_in_tree_internal (std::string &name_to_check_if_type);

    template <class T> std::optional<bool> check_if_type_inside_object_internal (std::string &name_of_object_container, std::string &name_to_check_if_type);

    void return_the_value_in_tree_helper (std::optional<json_value> &value_to_alter, std::string &name, json_value &value);
    
    template <class T> void check_if_type_in_tree_helper (std::optional<bool> &bool_to_alter, std::string &name, json_value &value);
```
---
